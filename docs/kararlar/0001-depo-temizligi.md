# 0001 – Depo temizliği ve UMAYVIO'ya devir

- **Tarih:** 2026-12-07
- **Durum:** Önerildi (Adem'in onayını bekliyor)

## Bağlam

Depo, `adf-medyaplayer` adıyla Eylül 2025'te oluşturulmuş küçük bir Android IPTV/M3U oynatıcısını içeriyordu (Kotlin, ExoPlayer 2.19, 5 dosya, ~150 satır). İnceleme sonucu:

- Derlenmiyordu: kök `build.gradle` eklenti sürümleri olmadan uygulama ayarlarını içeriyor ve kapanmamış; `AndroidManifest.xml` yarıda kesik; Gradle wrapper yok.
- Hiç test, pull request, etiket veya tamamlanmış CI çalışması yok.
- Rastgele M3U/IPTV akışı oynatmak, çocuk güvenliği ilkesine aykırı; ExoPlayer 2 kullanımdan kalkmış durumda (yerini AndroidX Media3 aldı).
- UMAYVIO için yeniden kullanılabilir kod yok.

## Karar

1. Eski kodun tamamı `arsiv/adf-medyaplayer` etiketi ve dalında saklanır; geçmiş silinmez.
2. `main` dalı temizlenir; yerine UMAYVIO README'si ve karar kayıtları gelir.
3. Depo `umayvio` olarak yeniden adlandırılır (GitHub eski adresten otomatik yönlendirme yapar).

## Sonuç

Uygulama kodu, teknoloji yığını kararı (ör. Flutter, Kotlin Multiplatform veya yerel) verildikten sonra ayrı bir kayıtla eklenecek.
