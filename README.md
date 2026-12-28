<div align="center">

# Wexe KioskDesk

### Ekranı tavizsiz kilitleyen, web sistemlerini tek amaca odaklayan Windows kiosk başlatıcısı

Maksimum kilit aktifken kullanıcıya bilgisayarı kapatmak dışında çıkış bırakmayan; **`Ctrl+Shift+Q`** şifreli yönetimi, **saniye bazlı çalışma istatistiği** ve **sistem seviyesi kilitleriyle** sahaya hazır bir çözüm.

<p>
  <img src="https://img.shields.io/badge/Platform-Windows-0F172A?style=for-the-badge" alt="Windows">
  <img src="https://img.shields.io/badge/Security-scrypt%20%2B%20Salt-1D4ED8?style=for-the-badge" alt="Security">
  <img src="https://img.shields.io/badge/Mode-Maximum%20Kiosk%20Lock-0F172A?style=for-the-badge" alt="Kiosk Lock">
  <img src="https://img.shields.io/badge/Author-%40EminKY-334155?style=for-the-badge" alt="Author">
</p>

[Vitrin](#ekran-vitrinleri) • [Akış](#çalışma-akışı) • [Kurulum Menüsü](#kurulum-menüsü) • [Sistem Kilitleri](#sistem-kilitleri)

</div>

---

## Neden Wexe KioskDesk?

Standart tarayıcı tam ekranları meraklı bir kullanıcının elinde saniyeler içinde düşer. **Wexe KioskDesk**, ekranı gerçekten **tek görevli bir terminale** çevirir:

- **Gerçek Kilit Disiplini:** Maksimum kilit devredeyken kaçış yok; bilgisayarı kapatmak dışında müdahale alanı kalmaz.
- **Şifreli Müdahale:** `Ctrl+Shift+Q` ile açılan yönetici girişi sayesinde yetkisiz kimse ayarlara dokunamaz.
- **Canlı İstatistik Ekranı:** Doğru şifre sonrası sistemin **kaç saniye çalıştığını** net şekilde görürsünüz.
- **Tek Yerden Yönetim:** Bekleme animasyonu, hedef URL, çubuklar ve tarayıcı izinleri kurulum ekranından ayarlanır.

---

## Ekran Vitrinleri

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/01-kilit-ekrani.png" alt="Kilitli ekran" style="border-radius: 8px;"><br>
      <sub><b>01 · Kilitli Ekran</b> — Açılışta ekranı kilitleyen karşılama görünümü</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/02-login-istatistik.png" alt="Yönetici girişi ve istatistik" style="border-radius: 8px;"><br>
      <sub><b>02 · Giriş & İstatistik</b> — <code>Ctrl+Shift+Q</code> login ve saniye bazlı çalışma ekranı</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/03-kurulum-menusu.png" alt="Kurulum menüsü" style="border-radius: 8px;"><br>
      <sub><b>03 · Kurulum Menüsü</b> — Animasyon, URL, çubuk ve tarayıcı izinleri</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/04-sistem-kilitleri.png" alt="Sistem kilitleri" style="border-radius: 8px;"><br>
      <sub><b>04 · Sistem Kilitleri</b> — Otomatik başlatma, kısayol ve maksimum kilit</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="assets/05-kiosk-calisma.png" alt="Aktif kiosk ekranı" style="max-width: 760px; width: 100%; border-radius: 8px;"><br>
      <sub><b>05 · Canlı Kiosk</b> — Hedef sitenin kilitli modda çalışma anı</sub>
    </td>
  </tr>
</table>

---

## Çalışma Akışı

```text
[Kilitli Ekran] ──(Ctrl+Shift+Q)──▶ [Yönetici Login] ──(Doğru Şifre)──▶ [İstatistik (sn)] ──▶ [Kurulum & Sistem]
