# 23 — QNB Pay Modülü Güvenlik Denetimi (Acımasız)

> Tarih: 2026-07-04
> Kapsam: `catalog/controller/extension/payment/qnbpay.php`, `system/library/qnbpay.php`,
> `admin/controller/extension/payment/qnbpay.php`, `catalog/model/extension/payment/qnbpay.php`,
> `admin/model/extension/payment/qnbpay.php`, ilgili twig/js.
> Yöntem: statik kod analizi (line-by-line). Test ortamı yok — dinamik doğrulama YAPILMADI.
> Not: Üretim ödeme kodu CLAUDE.md STOP-condition olduğu için **hiçbir kod değiştirilmedi**;
> aşağıda her açık için birebir düzeltme reçetesi var.

Özet skor: **modül canlı satışta ciddi para kaybı ve PCI ihlali riski taşıyor.**
En az 3 kritik, 4 yüksek, birkaç orta seviye bulgu var.

---

## 🔴 KRİTİK

### C1 — Ödeme tutarı istemciden alınıyor (fiyat manipülasyonu / eksik ödeme)
**Dosya:** `catalog/controller/extension/payment/qnbpay.php:504`
```php
$qnbpay->order["total"] = number_format($this->request->post['payment_qnbpay_total'], 2, '.', '');
```
`payment_qnbpay_total` sunucudaki güvenilir sipariş toplamı değil — **istemci tarafındaki gizli
form alanı**:
```twig
// catalog/view/theme/default/template/extension/payment/qnbpay.twig:316
<input type="hidden" name="payment_qnbpay_total" id="payment_qnbpay_total" value="{{ total }}">
```
Bu değer JS ile de yeniden yazılıyor (`qnbpay.js:20,61`) ve tarayıcıda tamamen saldırgan
kontrolünde.

**Zincir:** `order["total"]` → `system/library/qnbpay.php::_generateFormFields()` içinde
(satır 529-546) bankaya gönderilen `total` bu değere **eşitleniyor**; fark varsa negatif
"İndirim" kalemi eklenerek toplam düşürülüyor (satır 532-543). Aynı değerden `hash_key`
üretiliyor (548-557). `generatePaymentLink()` yolu da (668-703) aynı sonucu veriyor.
Yani banka POST'undaki `total` = saldırganın yazdığı sayı, imza dahil tutarlı.

**Sonuç:** 10.000 TL'lik sepeti **1 TL'ye** ödeyip siparişi "ödendi" yaptırma. `validation()`
fonksiyonu ödenen tutarı gerçek sipariş toplamıyla **karşılaştırmıyor** (bkz. C2), sadece
`status_code == 100` (ödeme başarılı) kontrol ediyor → eksik ödeme kabul ediliyor.

**Düzeltme:**
- POST'tan gelen `payment_qnbpay_total` ASLA kullanılmamalı. Tutar **sadece** sunucudaki
  `$order_info['total']` (+ kur çarpanı) üzerinden hesaplanmalı.
- Taksit komisyonu gerekiyorsa komisyon oranı sunucuda bilinmeli; istemciden gelen "toplam"
  yerine `getInstallments` API cevabındaki güvenilir `amount_to_be_paid` sunucuda yeniden
  doğrulanmalı.
- `_generateFormFields()` içindeki "farkı İndirim/Ek Ücret kalemi olarak ekle" mantığı (532-543)
  silinmeli — bu, tutar uyuşmazlığını gizleyen tehlikeli bir yama.

---

### C2 — `validation()` ödenen tutarı doğrulamıyor (defense-in-depth eksik)
**Dosya:** `catalog/controller/extension/payment/qnbpay.php:701-733`
`checkStatus($order_id)` ile QNB'ye tekrar sorup `status_code == 100` bakılıyor ama:
- Ödenen **tutar** (`data->amount`) sipariş toplamıyla karşılaştırılmıyor.
- Ödenen **para birimi** karşılaştırılmıyor.
- Transaction kaydındaki `amount`/`currency` bile istemci POST'undan alınıyor (724-725),
  API cevabından değil.

C1 ile birleşince eksik ödeme tamamen görünmez kalıyor.

**Düzeltme:** `checkStatus` dönen `data->amount`/`currency` alınmalı ve
`abs(paid - order_total) < 0.01 && currency == order_currency` doğrulanmadan
`addOrderHistory(..., order_status_id_success)` çağrılmamalı. Transaction kaydı da API
cevabından beslenmeli.

---

### C3 — Debug modu kart verisini (PAN + CVV) çıktıya döküyor — PCI-DSS ihlali
**Dosya:** `system/library/qnbpay.php:272-282` (ve 219-227, 233-240)
```php
if ($this->debug) {
    dump([ ... "data" => $data, ... ]);   // $data = saveCard/paySmart isteği
}
```
`saveCard`/`paySmart2D`/`paySmart3D` istek gövdeleri **açık kart numarası (`cc_no`),
`cvv`, `expiry`** içeriyor (satır 578-584, 950-960). `dump()` (satır 1015-1021) bunu
`var_export` ile **HTTP yanıtına echo** ediyor. Ayrıca `_generateFormFields`/`generatePaymentLink`
içinde `var_dump($items)` ve `qnbpay_execution.twig`'de debug=1 iken tüm form alanları
`type=text` görünür + otomatik submit kapalı.

**Sonuç:** `payment_qnbpay_debug` yanlışlıkla (veya "sorun çözüyorum" diye) açılırsa,
tam kart verisi tarayıcıya/proxy loglarına sızar. Kart verisini işleyen/echo eden herhangi
bir kod PCI-DSS kapsamını patlatır.

**Düzeltme:**
- `dump()` çağrılarından `$data`/kart içeren alanlar tamamen çıkarılmalı; debug loglaması
  sadece maskelenmiş veriyle ve `$this->log->write()` üzerinden yapılmalı, **asla echo değil**.
- `dump()` global fonksiyonları (kütüphane sonu + admin controller satır 3-8) tamamen silinmeli.
- Prod'da `debug` config'i zorla kapalı olmalı.

---

## 🟠 YÜKSEK

### H1 — Admin yetki kontrolü devre dışı (broken access control)
**Dosya:** `admin/controller/extension/payment/qnbpay.php:211-231`
```php
protected function validate()
{
    return true;                     // <-- her şeyi bypass ediyor
    if (!$this->user->hasPermission('modify', 'payment/qnbpay')) { ... }  // ölü kod
}
```
`return true;` sonrası tüm kod erişilemez. `hasPermission('modify', ...)` kontrolü hiç
çalışmıyor. Sonuç: **`modify` yetkisi olmayan herhangi bir admin kullanıcısı** QNB Pay
ayarlarını (app_secret, merchant_key, app_key, environment, webhook token) değiştirebilir /
okuyabilir. Düşük yetkili bir panel hesabı ele geçirilirse ödeme kimlik bilgileri değiştirilir.

**Düzeltme:** `return true;` satırı silinmeli; gerçek `hasPermission` kontrolü aktif edilmeli.

### H2 — Webhook token zayıf ve URL'de taşınıyor
**Dosya:** `admin/controller/extension/payment/qnbpay.php:19-28, 149-158`;
`catalog/controller/extension/payment/qnbpay.php:749`
Webhook kimlik doğrulaması tek bir statik `payment_qnbpay_token` (10 karakter,
`rand()` ile üretiliyor — kriptografik değil) ve GET query string'de gönderiliyor
(`&token=...`). URL'ler loglara, Referer başlığına, proxy'lere düşer.
İyi taraf: webhook `checkStatus` ile QNB'ye tekrar soruyor, bu yüzden sahte "ödendi"
enjeksiyonu tek başına kolay değil. Yine de:
- `do` parametresi `isset` olmadan okunuyor (`webhook()` satır 780) — notice.
- Token HMAC/imza değil; QNB'nin `sale_web_hook_key` / `hash_key` imzası doğrulanmıyor.

**Düzeltme:** Token'ı `random_bytes()` ile üret; mümkünse QNB webhook imzasını (HMAC)
doğrula; `do` değerini whitelist'le (`in_array($do, ['sale','refund','recurring'], true)`).

### H3 — Test ortamında TLS doğrulaması kapalı
**Dosya:** `system/library/qnbpay.php:197-203`
```php
if ($this->env == 'test') {
    curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
    curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);
}
```
Test modunda MITM ile kart verisi ve token yakalanabilir. `env` normalizasyonu gevşek
(`test` dışındaki her şey prod sayılıyor) — yanlış konfigürasyonda üretim verisi test
endpoint'ine gidebilir.

**Düzeltme:** Test'te bile `VERIFYPEER=true` bırak (gerçek CA bundle kullan); sadece
lokal geliştirme için ayrı, açıkça işaretlenmiş bir bayrak olsun.

### H4 — Misafir kayıtlı kart karışması (IDOR / gizlilik)
**Dosya:** `catalog/controller/extension/payment/qnbpay.php:171,534,576-585`;
`system/library/qnbpay.php:791-854 (getStoredCards)`
Misafir kullanıcıda `customer_id = 0`. `process()` içinde `saveCard` POST'lanırsa kart
`customer_number = 0` altında saklanıyor; `index()` misafir için `getStoredCards(0)` çağırıp
**0 altında saklı tüm kartları** (kart token'ları + maskeli numara) listeliyor. Yani bir
misafir, başka misafirlerin kaydettiği kart token'larını görebilir ve `useCard` ile
kullanmayı deneyebilir.

**Düzeltme:** Misafir için kart saklama/gösterme tamamen kapatılmalı; `customer_id == 0`
iken `storeCard` ve `getStoredCards` çağrılmamalı.

---

## 🟡 ORTA

### M1 — Zayıf kripto: `mt_rand()` IV, authenticated olmayan AES-CBC
**Dosya:** `system/library/qnbpay.php:55-75`
`generateHashKey`'de IV ve salt `mt_rand()` ile üretiliyor (kriptografik güvenli değil,
tohum tahmin edilebilir). AES-256-CBC + bütünlük (HMAC) yok. Bu QNB protokolünün dayattığı
format olabilir; yine de IV/salt üretimi `random_bytes()`'a çevrilmeli.

### M2 — CSRF: catalog ödeme uçlarında token yok
`process()`, `ajax()`, `deletemycard()` OpenCart katalog tarafında CSRF token içermiyor
(OpenCart 3.x standart eksiği). `process()` oturum `order_id`'sine bağlı olduğundan sömürü
zor ama `deletemycard` GET ile kart sildiriyor — CSRF ile kullanıcının kartı sildirilebilir
(yıkıcı değil, ama istenmeyen).

### M3 — Hata/istisna sessiz yutuluyor + zayıf hata mesajı sızıntısı
`recurringCancel` mail `catch (Throwable) {}` ile sessizce yutuluyor; birçok yerde API
hata mesajı doğrudan kullanıcıya gösteriliyor. Bilgi sızıntısı düşük ama loglama yok.

### M4 — `admin/model` `appendi()` bozuk SQL (fonksiyonel bug)
`admin/model/extension/payment/qnbpay.php::appendi()` son satırda kapanış `` `'" ``
eksik — çalışırsa SQL hatası verir. Enjeksiyon değil (escape var) ama kod kalitesi/kırık
kod göstergesi. Kullanılmayan `DB::getInstance()`, `pSQL()`, `Transaction` (PrestaShop
kalıntısı) satırları da ölü/taşınmış kod.

---

## Önceki checklist'e (docs/06) göre durum

| Bolkarco / önceki iddia | Doğrulama |
|---|---|
| SQL Injection | Custom sorgularda **bulunmadı** — `(int)` cast ve `$this->db->escape()` tutarlı kullanılmış. (PrestaShop kalıntısı `pSQL` satırları ölü kod.) |
| CSRF eksik | Doğru (M2). Ek olarak admin yetki kontrolü de kapalı (H1). |
| Input validation yetersiz | Doğru ve **kritik**: tutar istemciden (C1). |
| Webhook güvenliği zayıf | Kısmen — token zayıf/URL'de (H2) ama `checkStatus` re-query koruması var. |
| IDOR (sipariş geçmişi) | `recurringCancel` sahiplik kontrolü **var** (satır 31). Asıl IDOR misafir kart paylaşımında (H4). |

---

## Öncelikli aksiyon sırası (canlı üretim)

1. **C1 + C2** — tutarı sunucudan al, ödenen tutarı doğrula. (Para kaybını durdurur.)
2. **H1** — admin `return true;` sil, yetki kontrolünü aç.
3. **C3** — debug kart dökümünü kaldır, prod'da debug'ı kilitle.
4. **H4** — misafir kart saklamayı kapat.
5. **H2, H3, M1** — webhook/TLS/kripto sertleştirme.

> Her düzeltme önce lokal `~/raven-dental/code/`'da yapılmalı, ödeme akışı test QNB
> ortamında denenmeli, sonra üretime alınmalı (CLAUDE.md güvenli çalışma akışı).
