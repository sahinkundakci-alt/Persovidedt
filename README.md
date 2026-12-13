# Personalist PRO Vid

Basketbol maç videosu için çekim, kesme, tasnif ve edit programı.

- Canlı çekim: tablette kamera ve geri sarma yan yana, kayıt parça parça
- Hassas sarma: kare önbelleği, kare kare ilerleme, Videoleap tarzı zaman cetveli
- Kes, basılı tut, oyuncunun dosyasına gönder; oyuncu ve klasör sayaçları
- Oyuncu etiketi, işaretçi, spot, perde ve yol çizgisi; ◇ noktalarıyla elle yerleştirme
- Edit: 9:16 / 16:9 / 1:1, otomatik başlık (ALPEREN #28 · POST UP), sıralama
- İnternetsiz çalışır; kayıtlar cihazda tutulur

## Android APK

Her `main` güncellemesinde GitHub Actions APK'yı derler ve **Releases** sayfasına koyar
(`.github/workflows/apk.yml`). APK kamera ve mikrofon izni ister (canlı çekim için).
`android-config/vid-debug.keystore` yalnızca bu kişisel uygulamanın sürümlerinin üst üste
kurulabilmesi için sabit tutulan hata ayıklama (debug) imzasıdır; mağaza yayını için kullanılmaz.

İleride eklenecek: FFmpeg motoru (sarma kopyası, parça birleştirme, kayıpsız kesim). Bunun için
LibreCuts'ın (MIT lisansı, tharunbirla/LibreCuts) FFmpegRenderEngine yaklaşımı temel alınacak.
