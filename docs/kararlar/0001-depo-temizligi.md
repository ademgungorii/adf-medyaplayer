# 0001 – Depo temizliği ve UMAYVIO'ya devir

- **Tarih:** 2026-12-07
- **Durum:** Onaylandı (Adem, 2026-12-07)

## Bağlam

Depo, `adf-medyaplayer` adıyla Eylül 2025'te oluşturulmuş küçük bir Android IPTV/M3U oynatıcısını içeriyordu (Kotlin, ExoPlayer 2.19, 5 dosya, ~150 satır). İnceleme sonucu:

- Derlenmiyordu: kök `build.gradle` eklenti sürümleri olmadan uygulama ayarlarını içeriyor ve kapanmamış; `AndroidManifest.xml` yarıda kesik; Gradle wrapper yok.
- Hiç test, pull request, etiket veya tamamlanmış CI çalışması yok.
- Rastgele M3U/IPTV akışı oynatmak, çocuk güvenliği ilkesine aykırı; ExoPlayer 2 kullanımdan kalkmış durumda (yerini AndroidX Media3 aldı).
- UMAYVIO için yeniden kullanılabilir kod yok.

## Karar

1. Silmeden önce tüm geçmişin tam yedeği alınır: `yedek/adf-medyaplayer-tam-yedek-2026-12-07.bundle` (proje dosyaları; 36 commit, son commit `9586d19`). Geri yüklemek için: `git clone adf-medyaplayer-tam-yedek-2026-12-07.bundle -b main`.
2. `main` dalındaki tüm eski içerik silinir; yerine UMAYVIO README'si, `.gitignore` ve karar kayıtları gelir. Adem'in ikinci onayıyla (2026-12-07) git geçmişi de sıfırlanır; eski geçmiş yalnızca yedekte durur.
3. Depo `umayivo` olarak yeniden adlandırılır (GitHub eski adresten otomatik yönlendirme yapar) ve gizli (private) yapılır.

## Sonuç

Uygulama kodu, teknoloji yığını kararı (ör. Flutter, Kotlin Multiplatform veya yerel) verildikten sonra ayrı bir kayıtla eklenecek.
