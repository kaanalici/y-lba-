# Yılbaşı 2027 — Geri Sayım

2027’ye kalan süreyi **toplam dakika ve saniye** olarak gösteren, telefon ekranına tam oturan tek dosyalık geri sayım sitesi. Harici bağımlılığı yoktur; CSS, JavaScript ve yazı tipleri `index.html` dosyasının içine gömülüdür.

## Özellikler

- 1 Ocak 2027 00:00’a (ziyaretçinin cihazındaki yerel saate göre) canlı geri sayım
- Büyük ve net **DAKİKA / SANİYE** göstergesi; ek olarak kalan gün, saat ve 2026 ilerleme yüzdesi
- Açılış animasyonu: sayfa açılırken ışıltılı bir perde aralanır; başlık, 2027, geri sayım kartı, düğmeler ve alt yazı sırayla yumuşakça belirir, kartın üzerinden bir kez ışık süzülür
- Saniye göstergesi her saniye sessizce değişmez: değişen hane (birler ya da onlar) altın parıltılı kısa bir çevirme animasyonuyla döner
- Geri sayımın hemen altındaki mesaj kutusunda **“KAOSint mutlu yıllar diler”** yazısı: açılıştan sonra daktilo efektiyle adım adım yazılır, yanındaki imleç yanıp söner; JavaScript kapalıyken de metin tam ve okunur kalır
- 280 px’den masaüstüne kadar duyarlı düzen: 280×653, 320×480, 320×568, 360×640, 390×844, 430×932 ve yatay telefonlarda kaydırmadan tek ekrana sığar
- Gece yarısı otomatik kutlama modu: “Mutlu yıllar” mesajı, havai fişek ve konfeti; kutlama sırasında ekrana dokununca yeni fişek patlar
- Paylaş düğmesi: telefonda yerel paylaşım menüsünü açar, desteklemeyen tarayıcılarda bağlantıyı panoya kopyalar
- Alt bölümdeki **“Oyunu oynamak için bas”** düğmesi ziyaretçiyi doğrudan mini oyuna götürür: <https://kaanalici.github.io/spaceplatform/>
- `prefers-reduced-motion` desteği: hareket azaltma tercihinde açılış animasyonu, saniye çevirmesi, mesaj yazma efekti, imleç yanıp sönmesi, yıldız kayması ve süs animasyonları kapanır; mesaj anında tam görünür, klavye odak halkaları ve ekran okuyucu etiketleri korunur
- Yazı tipleri dahil tek dosya: CDN, internet bağlantısı veya derleme adımı gerekmez

## Hızlı önizleme

- `index.html` dosyasına çift tıklayın; ya da bu klasörde `python -m http.server 8765` çalıştırıp `http://localhost:8765` adresini açın.
- Kutlama ekranını önizlemek için adresin sonuna `?preview=2027` ekleyin: `http://localhost:8765/?preview=2027`

## GitHub Pages ile yayınlama

Site tek dosyadır; yalnızca `index.html` yüklemek yeterlidir.

1. GitHub’da yeni bir **public** depo açın, örneğin `yilbasi-2027`.
2. `index.html` dosyasını depoya yükleyin.
   - Web arayüzünden: **Add file → Upload files** → `index.html` dosyasını seçin → **Commit changes**.
   - Terminalden:

     ```bash
     git init
     git add index.html .nojekyll README.md licenses
     git commit -m "Yılbaşı 2027 geri sayım sitesi"
     git branch -M main
     git remote add origin https://github.com/KULLANICI_ADI/yilbasi-2027.git
     git push -u origin main
     ```

3. Depoda **Settings → Pages → Build and deployment** bölümüne gidin.
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` ve `/ (root)` seçip **Save** deyin.
4. 1–2 dakika sonra site şu adreste yayında olur:

   `https://KULLANICI_ADI.github.io/yilbasi-2027/`

   Depo adı `KULLANICI_ADI.github.io` ise adres `https://KULLANICI_ADI.github.io/` olur.

## Özelleştirme

Tüm kod `index.html` içindedir. Düzenlemek için dosyayı bir metin düzenleyicide açın:

- **Hedef tarih ve saat:** `<script>` bölümünün başındaki `TARGET_MS` satırı. Varsayılan, ziyaretçinin cihazındaki yerel saatle 1 Ocak 2027 00:00’dır:

  ```js
  const TARGET_MS = new Date(2027, 0, 1, 0, 0, 0, 0).getTime();
  ```

  Tüm ziyaretçiler için Türkiye saatiyle (UTC+3) sabit 00:00 istiyorsanız:

  ```js
  const TARGET_MS = new Date("2027-01-01T00:00:00+03:00").getTime();
  ```

  İlerleme çubuğunun başlangıcı `YEAR_START_MS` (varsayılan 1 Ocak 2026) satırındadır.

- **Renkler ve yazı boyutları:** `<style>` bölümünün başındaki `:root` değişkenleri.
- **Açılış animasyonu:** `<style>` içindeki “Açılış animasyonu” bölümü (perde, 2027, kart, düğmeler) ve `intro-*` keyframe’leri. Süreyi kısaltmak için `animation` satırlarındaki saniye değerlerini ve gecikmeleri düşürebilirsiniz.
- **Saniye çevirmesi:** `<style>` içindeki `.sec-digit` kuralları ile `sec-in` / `sec-out` keyframe’leri; tetikleme JS’de `renderSeconds()` fonksiyonundadır.
- **Mesaj kutusu ve yazı efekti:** HTML’de `#wish` ve içindeki `#wish-typed`; stiller `.wish`, `wish-type` ve `wish-caret`, davranış JS’deki `wishTyping` bölümündedir. Metin DOM’da her zaman tam durur; animasyon yalnızca görünen genişliği açar. Metni değiştirmek için `#wish-typed` içeriğini, yazma hızını değiştirmek için `.wish.is-typing .wish__typed` kuralındaki `1.6s` (süre) ve `1.9s` (gecikme) değerlerini düzenleyin.
- **Metinler:** HTML’deki başlık, alt yazı ve düğme metinleri; kutlama metinleri `<script>` içindeki `beginCelebration()` fonksiyonunda.
- **Oyun bağlantısı:** HTML’deki `id="play-btn"` bağlantısının `href` değeri. Bağlantıyı değiştirmek için `https://kaanalici.github.io/spaceplatform/` adresini yeni adresle değiştirmeniz yeterlidir.
- **Alt bölüm yazıları:** “Kaan Alıcı tarafından” satırı `.footer__credit`, paylaş düğmesi `#share-btn`, oyun düğmesi `#play-btn`, en alttaki not `.footer__note` içindedir.
- **Kutlama efektleri:** `<script>` içindeki `fx` bölümü (renk paletleri, fişek yoğunluğu, 45 saniyelik gösterim süresi).

## Dosya yapısı

```text
.
├── index.html                 # Sitenin tamamı: HTML + CSS + JS + gömülü yazı tipleri
├── .nojekyll                  # GitHub Pages’in dosyaları olduğu gibi yayınlaması için
├── README.md
└── licenses
    ├── OFL-InstrumentSerif.txt
    └── OFL-Manrope.txt
```

## Yazı tipi lisansları

- **Instrument Serif** — SIL Open Font License 1.1 (`licenses/OFL-InstrumentSerif.txt`)
- **Manrope** — SIL Open Font License 1.1 (`licenses/OFL-Manrope.txt`)

Her iki yazı tipi de ilgili lisansların izin verdiği şekilde CSS içine gömülmüştür.
