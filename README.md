<div align="center">

# Wexe KioskDesk

**Ekranı tavizsiz kilitleyen, web sistemlerini tek amaca odaklayan kurumsal Windows kiosk başlatıcısı.**

*Maksimum kilit aktifken kullanıcıya bilgisayarı kapatmak haricinde çıkış bırakmayan; şifreli yönetimi, canlı istatistik ekranı ve sistem seviyesi kilitleriyle sahaya hazır bir çözüm.*

[Akış](#çalışma-akışı) • [Ekran Görüntüleri](#ekran-görüntüleri) • [Kurulum Menüsü](#kurulum-menüsü) • [Sistem Kilitleri](#sistem-kilitleri)

</div>

---

## Neden Wexe KioskDesk?

Standart tarayıcı tam ekran modları meraklı bir kullanıcının önünde saniyeler içinde düşer. **Wexe KioskDesk**, sıradan bir pencere açmak yerine terminali gerçekten **tek görevli bir cihaza** dönüştürmek için kurgulandı:

- **Gerçek Kilit Disiplini:** Maksimum kilit devredeyken kaçış yok; bilgisayarı kapatmak dışında müdahale alanı kalmaz.
- **Kontrollü Yönetici Erişimi:** `Ctrl+Shift+Q` ile açılan şifre ekranı sayesinde yetkisiz kişiler ayarlara dokunamaz.
- **Şeffaf Çalışma Takibi:** Doğru şifreden sonra sistemin **kaç saniye çalıştığını** gösteren istatistik ekranı anında karşınıza gelir.
- **Esnek Ama Sıkı:** Hedef URL, bekleme animasyonu, çubuklar ve tarayıcı izinleri tek panelden yönetilir.

---

## Çalışma Akışı

1. **Kilitli Karşılama:** Uygulama açılır açılmaz ekranı kilitler ve tanımlı bekleme/sunum ekranını sunar.
2. **Gizli Yönetici Girişi (`Ctrl+Shift+Q`):** Kısayol ile yönetici login penceresi açılır.
3. **İstatistik Ekranı:** Şifre doğrulandığında çalışma süresi (saniye bazlı) ve oturum istatistikleri görüntülenir.
4. **Kurulum & Sistem Yönetimi:** Panelden **Kurulum** ve **Sistem** menülerine geçilerek tüm davranış anlık güncellenir.

---

## Ekran Görüntüleri

Aşağıdaki 5 alanı kendi görsellerinizle (`assets/` klasörüne ekleyerek) doldurabilirsiniz:

| # | Görsel | Açıklama |
| :---: | :---: | :--- |
| 1 | `<img src="assets/01-kilit-ekrani.png" width="360" alt="Kilitli ekran">` | **Kilitli Ekran:** Açılışta ekranı kilitleyen karşılama görünümü |
| 2 | `<img src="assets/02-login-istatistik.png" width="360" alt="Yönetici girişi ve istatistik">` | **Giriş & İstatistik:** `Ctrl+Shift+Q` login ve saniye bazlı çalışma ekranı |
| 3 | `<img src="assets/03-kurulum-menusu.png" width="360" alt="Kurulum menüsü">` | **Kurulum Menüsü:** Animasyon, URL, çubuk ve tarayıcı izin ayarları |
| 4 | `<img src="assets/04-sistem-kilitleri.png" width="360" alt="Sistem kilitleri">` | **Sistem Menüsü:** Otomatik başlatma, kısayol ve maksimum kilit |
| 5 | `<img src="assets/05-kiosk-calisma.png" width="360" alt="Aktif kiosk ekranı">` | **Canlı Kiosk:** Hedef sitenin kilitli modda çalışma anı |

---

## Kurulum Menüsü

- **Bekleme Animasyonu:** Tercih edilen animasyon ve görünüm seçenekleri
- **Hedef Site:** Kiosk üzerinde çalışacak URL adresi
- **Arayüz Çubukları:** Üst çubuk göster/kapat, adres çubuğu göster/kapat
- **Pencere & Tam Ekran Kilit:** Tam ekran modu ve çıkılamaz hale getiren kiosk kilidi
- **Tarayıcı İzinleri:** Sağ tık menüsü engeli, dosya indirme kontrolü, `F12` kapatma

## Sistem Kilitleri

- **Otomatik Başlat:** Windows açılışında KioskDesk'i otomatik başlatma
- **Otomatik Siteyi Başlat:** Açılışta tanımlı web sitesini doğrudan devreye alma
- **Kısayol & Çıkış Engelleri:** `Alt+Tab` kilidi, Windows tuşu kilidi ve **maksimum kilit**
- **Uyku Koruması:** Windows'un uyku moduna girmesini engelleme

---

## Geliştirici

**Muhammed Emin Kaya** ([@EminKY](https://github.com/EminKY)) — *Wexe KioskDesk Tanıtım & Dokümantasyon*
