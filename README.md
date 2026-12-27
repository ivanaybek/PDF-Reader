# Ayaz Viewer · PDF & Excel for Android

[Google Play](https://play.google.com/store/apps/details?id=com.turkmood.pdfreader) · [Source code](AyazViewer/app/) · [Test report](AyazViewer/TEST_RAPORU.md) · [Türkçe](AyazViewer/README.md)

Read, edit and create documents offline with this Kotlin and Jetpack Compose app. No account or internet permission required.

## Engineering highlights

- **PDF rendering** — [PdfController](AyazViewer/app/src/main/java/com/ayaz/viewer/viewer/pdf/PdfController.kt) renders visible pages on demand, limits bitmap memory with an LRU cache and uses a coroutine mutex to serialize access to Android’s PdfRenderer.
- **Excel support** — A separate [XLSX module](AyazViewer/xlsx/) reads, edits and creates workbooks. The [v1.0.0 test report](AyazViewer/TEST_RAPORU.md) records 42 passing tests for this module.

## Türkçe

<img src="AyazViewer/magaza/simge-512.png" alt="Ayaz Viewer" width="72" align="left">

**Ayaz Viewer** – çevrimdışı çalışan PDF ve Excel görüntüleyici, düzenleyici ve oluşturucu (Android).
WhatsApp ve Telegram ile paylaşım. Reklam, hesap ve internet izni yok.
<br clear="left">

![Ayaz Viewer](AyazViewer/magaza/tanitim-gorseli-1024x500.png)

| Ne arıyorsunuz? | Nereye bakın |
|---|---|
| Android uygulaması | [Google Play’den indir](https://play.google.com/store/apps/details?id=com.turkmood.pdfreader) |
| Uygulama hakkında her şey | [`AyazViewer/README.md`](AyazViewer/README.md) |
| Nasıl kullanılır | [`AyazViewer/KULLANIM.md`](AyazViewer/KULLANIM.md) |
| Google Play'de yayınlama | [`AyazViewer/YAYINLAMA.md`](AyazViewer/YAYINLAMA.md) |
| Play Store metinleri ve görselleri | [`AyazViewer/magaza/`](AyazViewer/magaza/) |
| Gizlilik politikası | [`AyazViewer/GIZLILIK.md`](AyazViewer/GIZLILIK.md) |
| Test sonuçları | [`AyazViewer/TEST_RAPORU.md`](AyazViewer/TEST_RAPORU.md) |
| Kaynak kod | [`AyazViewer/app/`](AyazViewer/app/) |

> 🤖 Bu projede yapay zekayla değişiklik yapacaksanız önce [`CLAUDE.md`](CLAUDE.md) dosyasını okutun.
