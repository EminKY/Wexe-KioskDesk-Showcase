<div align="center">

<!-- Animasyonlu SVG Hero Banner -->
<svg width="100%" height="205" viewBox="0 0 960 205" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Wexe KioskDesk">
  <defs>
    <linearGradient id="wexeHero" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#060913"/>
      <stop offset="52%" stop-color="#0f172a"/>
      <stop offset="100%" stop-color="#1d4ed8"/>
    </linearGradient>
    <filter id="neonGlow" x="-25%" y="-25%" width="150%" height="150%">
      <feGaussianBlur stdDeviation="9" result="blur"/>
      <feComposite in="SourceGraphic" in2="blur" operator="over"/>
    </filter>
  </defs>
  <rect width="960" height="205" rx="18" fill="url(#wexeHero)"/>
  <circle cx="140" cy="48" r="88" fill="#3b82f6" opacity="0.16">
    <animate attributeName="r" values="72;108;72" dur="5.5s" repeatCount="indefinite"/>
  </circle>
  <circle cx="845" cy="162" r="96" fill="#60a5fa" opacity="0.14">
    <animate attributeName="cx" values="845;785;845" dur="6.8s" repeatCount="indefinite"/>
  </circle>
  <rect x="26" y="24" width="908" height="157" rx="14" fill="none" stroke="#93c5fd" stroke-opacity="0.25" stroke-width="1.4"/>
  <text x="480" y="88" text-anchor="middle" fill="#ffffff" font-family="Segoe UI, Arial, sans-serif" font-size="44" font-weight="900" letter-spacing="1.5" filter="url(#neonGlow)">
    WEXE KIOSKDESK
  </text>
  <text x="480" y="124" text-anchor="middle" fill="#dbeafe" font-family="Segoe UI, Arial, sans-serif" font-size="16" font-weight="600">
    Tavizsiz Ekran Kilidi • Ctrl+Shift+Q Kontrol • Saniye Bazlı Telemetri • Çıkışsız Kiosk Zırhı
  </text>
  <text x="480" y="150" text-anchor="middle" fill="#93c5fd" font-family="Segoe UI, Arial, sans-serif" font-size="13">
    Mağaza, kafe, depo ve kurumsal terminaller için geliştirilmiş özel Windows başlatıcı
  </text>
  <rect x="310" y="163" width="340" height="3.5" rx="2" fill="#60a5fa" opacity="0.8">
    <animate attributeName="width" values="110;340;110" dur="3.8s" repeatCount="indefinite"/>
    <animate attributeName="x" values="425;310;425" dur="3.8s" repeatCount="indefinite"/>
  </rect>
</svg>

<br>

<p>
  <img src="https://img.shields.io/badge/Lock-Zero%20Escape-0F172A?style=for-the-badge" alt="Zero Escape">
  <img src="https://img.shields.io/badge/Admin-Ctrl%2BShift%2BQ-1D4ED8?style=for-the-badge" alt="Admin Shortcut">
  <img src="https://img.shields.io/badge/Telemetry-Seconds%20Counter-0F172A?style=for-the-badge" alt="Telemetry">
  <img src="https://img.shields.io/badge/Security-scrypt%20%2B%20Salt-1E3A8A?style=for-the-badge" alt="Security">
  <img src="https://img.shields.io/badge/Developer-%40EminKY-334155?style=for-the-badge" alt="Developer">
</p>

<a href="#ekran-vitrinleri"><b>Ekran Vitrini</b></a> •
<a href="#neden-rakipsiz"><b>Neden Rakipsiz?</b></a> •
<a href="#çalışma-akışı"><b>Çalışma Akışı</b></a> •
<a href="#kurulum-menüsü"><b>Kurulum Menüsü</b></a> •
<a href="#sistem-kilitleri"><b>Sistem Kilitleri</b></a> •
<a href="#karsilastirma"><b>Karşılaştırma</b></a>

</div>

---

## Neden Rakipsiz?

Piyasada "kiosk" diye satılan çoğu çözüm, aslında **F11 basılmış bir tarayıcı sekmesinden** ibarettir. İki kısayol, bir sağ tık, ufak bir merak… ve sistem çöker. **Wexe KioskDesk** ise cihazı gerçekten **tek amaçlı, zırhlı bir terminale** çevirir:

- **Çıkış Yok, Kaçış Yok:** Maksimum kilit aktifken kullanıcı için **bilgisayarı kapatmak haricinde hiçbir çare kalmaz**. Masaüstüne düşme, pencere kaçırma, görev çubuğuna sızma defteri kapanır.
- **Gizli ve Şifreli Yönetim (`Ctrl+Shift+Q`):** Kısayol ile açılan yönetici girişi, yetkisiz elleri sistemden tamamen uzak tutar.
- **Saniye Saniye İstatistik Ekranı:** Doğru şifre girildiğinde sistemin **kaç saniye çalıştığını** net şekilde ortaya koyan istatistik ekranı gelir.
- **Sıfır Dağınıklık, Tam Hakimiyet:** Bekleme animasyonu, çalışacağı link, üst/adres çubuğu, tam ekran kilidi, sağ tık/indirme/`F12` engelleri ve uyku koruması tek çatıda toplanır.

---

## Ekran Vitrini

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/01-kilit-ekrani.png" alt="Kilitli ekran" width="100%"><br><br>
      <b>01 · Kilitli Karşılama Ekranı</b><br>
      <sub>Açılışta ekranı anında kilitleyen, kurumsal kimliğe yakışan karşılama sahnesi</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/02-login-istatistik.png" alt="Yönetici girişi ve istatistik ekranı" width="100%"><br><br>
      <b>02 · Ctrl+Shift+Q Giriş & İstatistik</b><br>
      <sub>Şifre doğrulamasından sonra çalışma süresini saniye bazlı sunan kontrol ekranı</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/03-kurulum-menusu.png" alt="Kurulum menüsü" width="100%"><br><br>
      <b>03 · Kurulum Menüsü</b><br>
      <sub>Bekleme animasyonu, hedef link, üst/adres çubuğu ve tarayıcı izinleri</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/04-sistem-kilitleri.png" alt="Sistem kilitleri" width="100%"><br><br>
      <b>04 · Sistem & Maksimum Kilit</b><br>
      <sub>Otomatik başlatma, Alt+Tab / Win tuşu kilidi ve uyku modu engeli</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <img src="assets/05-kiosk-calisma.png" alt="Canlı kiosk ekranı" width="100%"><br><br>
      <b>05 · Canlı Kiosk Çalışma Anı</b><br>
      <sub>Hedef web sisteminin kilitli, izole ve kesintisiz terminal modunda çalışması</sub>
    </td>
  </tr>
</table>

---

## Çalışma Akışı

```mermaid
flowchart LR
    A["Kilitli Ekran"] -->|"Ctrl + Shift + Q"| B["Yönetici Login"]
    B -->|"Doğru Şifre"| C["İstatistik Ekranı (sn)"]
    C --> D["Kurulum Menüsü"]
    C --> E["Sistem Kilitleri"]
    D & E -->|"Uygula & Kilitle"| F["Çıkışsız Kiosk Oturumu"]
