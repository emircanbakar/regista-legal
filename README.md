# Regista — yasal metinler

Bu depo yalnız Regista uygulamasının **herkese açık yasal sayfalarını** barındırır:

- [Gizlilik Politikası](https://emircanbakar.github.io/regista-legal/gizlilik-politikasi.html)
- [Kullanım Koşulları](https://emircanbakar.github.io/regista-legal/kullanim-kosullari.html)
- [Hesabımı nasıl silerim?](https://emircanbakar.github.io/regista-legal/gizlilik-politikasi.html#6-hesabini-ve-verini-silme)

İletişim: ecbakar.dev@gmail.com

## Bu dosyalar elle düzenlenmez

Kaynak metin uygulamanın kendi deposunda: `app/src/lib/legal.ts`. Sayfalar
oradan üretiliyor (`npm run legal:export`) ve buraya kopyalanıyor
(`scripts/publish-legal.sh`). Böylece uygulama içinde gösterilen metinle
burada yayınlanan metin ayrışamıyor.
