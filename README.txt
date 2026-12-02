NutriTrack V10 – Sekme, boşluk, iPhone kaydırma ve görsel düzeltmesi

GitHub deposunun main dalındaki /(root) klasörüne bu paketteki TÜM dosyaları yükleyin ve eskilerinin üzerine yazın.

Dosyalar: index.html, manifest.json, sw.js ve dört bg-*.webp görseli.

V10 düzeltmeleri:
- Sekme değişiminde önceki sekmenin içeriği kesin olarak gizlenir; Geçmiş ve Besinlerim ayrı bölümlerdir.
- Her sekme açıldığında sayfa en üst konumuna döner; önceki sekmeden kalan kaydırma konumu/boş alan temizlenir.
- iOS modal kilidinin sayfada negatif top değeri bırakması engellenir.
- Alt sabit menü için tüm bölümlerde yeterli alt kaydırma payı verilir.
- Kilo, geçmiş, besin, öğün, su ve aylık kartların görselleri daha görünür yapılır.
- Service worker önbelleği V10 olarak yenilenir.

Yükleme sonrası GitHub Actions/Pages yeşil tikini bekleyin. iPhone'da siteyi tamamen kapatıp yeniden açın.
