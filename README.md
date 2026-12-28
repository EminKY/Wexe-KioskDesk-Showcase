# Wexe KioskDesk

**Wexe KioskDesk**, ekranı kilitli modda çalıştıran ve dışarıdan müdahale edilemeyen bir Windows kiosk başlatıcısıdır. Maksimum kilit aktifken kullanıcı için bilgisayarı kapatmak haricinde çıkış yolu bırakmaz; yönetici erişimi **`Ctrl+Shift+Q`** ile açılan şifre ekranı üzerinden sağlanır.

## Çalışma Akışı

1. **Kilitli Ekran:** Uygulama açıldığında ekranı kilitler ve tanımlı sunum/bekleme ekranını gösterir.
2. **Yönetici Girişi (`Ctrl+Shift+Q`):** Kısayol ile yönetici login penceresi açılır.
3. **İstatistik Ekranı:** Doğru şifre girildikten sonra sistemin **kaç saniye çalıştığı** ve kullanım verilerinin yer aldığı istatistik ekranı gelir.
4. **Yönetim & Kurulum:** Panel üzerinden **Kurulum** ve **Sistem** menülerine geçilerek tüm kilit ve başlatma ayarları düzenlenir.

## Kurulum Menüsü

- **Bekleme Animasyonu:** Animasyon türü ve görünüm tercihleri
- **Hedef Site:** Çalışacağı URL adresi
- **Arayüz Çubukları:** Üst çubuk göster/kapat, adres çubuğu göster/kapat
- **Pencere & Kilit:** Tam ekran, çıkılamaz hale getiren kiosk kilidi
- **Tarayıcı Kısıtları:** Sağ tık menüsü, dosya indirme, `F12` (Geliştirici Araçları) kapatma

## Sistem Menüsü

- **Otomatik Başlat:** Windows açılışında KioskDesk'i otomatik başlatma
- **Otomatik Siteyi Başlat:** Açılışta tanımlı web sitesini doğrudan başlatma
- **Kısayol & Çıkış Kilitleri:** `Alt+Tab` kilidi, Windows tuşu kilidi, **maksimum kilit**
- **Güç Yönetimi:** Windows'un uyku moduna girmesini engelleme

## Tanıtım Sitesi

Bu depo / sayfa **Wexe KioskDesk**'in özelliklerini, akışını ve kilit seçeneklerini sunmak için hazırlanmış tanıtım (showcase) arayüzüdür.

- **Geliştirici:** Muhammed Emin Kaya ([@EminKY](https://github.com/EminKY))
