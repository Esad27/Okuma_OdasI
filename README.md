# Okuma Odası

Okuma Odası, kişisel okuma ve dijital arşiv ihtiyaçlarımı karşılamak amacıyla tamamen yapay zekâ (AI) kullanılarak geliştirilmiş, tarayıcı tabanlı bir belge okuma ve kütüphane yönetimi uygulamasıdır.

## Özellikler

- TXT ve PDF dosyalarını içe aktarma
- Klasör, kategori ve favori yönetimi
- Belge başlığında ve içeriğinde arama
- Okuma ilerlemesini otomatik kaydetme
- Özelleştirilebilir renk, tema, yazı tipi ve metin boyutu
- Mobil uyumlu arayüz

## Kullanılan Teknolojiler

- **HTML5, CSS3, Vanilla JavaScript:** Arayüz ve uygulama mantığı
- **IndexedDB:** Belgelerin metin içerikleri, kategorileri ve okuma ilerlemesinin yerel olarak saklanması
- **LocalStorage:** Kullanıcı ve görünüm ayarlarının saklanması
- **PDF.js (3.11.174):** PDF dosyalarından metin çıkarma
- **Google Fonts:** Literata ve Public Sans yazı tipleri

## Kullanım

HTML dosyasını modern bir web tarayıcısında açarak kullanabilirsiniz. Ayrı bir sunucu, backend veya harici veritabanı kurulumu gerektirmez. PDF.js ve Google Fonts CDN üzerinden yüklenir.

Veriler tarayıcıda yerel olarak saklanır. Tarayıcı verilerinin silinmesi kütüphanenin kaybolmasına neden olabilir. Taranmış, metin katmanı bulunmayan PDF dosyaları desteklenmez.

## Geliştirme Amacı

Proje ticari bir amaç taşımadan, tamamen kişisel ihtiyaçlar doğrultusunda ve yapay zekâ kullanılarak geliştirilmiştir.
