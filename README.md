<div align="center">

<!-- Animasyonlu SVG Hero Banner -->
<svg width="100%" height="190" viewBox="0 0 960 190" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Wexe KioskDesk">
  <defs>
    <linearGradient id="wexeGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#090d16"/>
      <stop offset="55%" stop-color="#0f172a"/>
      <stop offset="100%" stop-color="#1d4ed8"/>
    </linearGradient>
    <filter id="glow" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="8" result="blur"/>
      <feComposite in="SourceGraphic" in2="blur" operator="over"/>
    </filter>
  </defs>
  <rect width="960" height="190" rx="16" fill="url(#wexeGrad)"/>
  <circle cx="150" cy="40" r="80" fill="#3b82f6" opacity="0.14">
    <animate attributeName="r" values="70;98;70" dur="6s" repeatCount="indefinite"/>
  </circle>
  <circle cx="830" cy="155" r="90" fill="#60a5fa" opacity="0.12">
    <animate attributeName="cx" values="830;790;830" dur="7s" repeatCount="indefinite"/>
  </circle>
  <rect x="28" y="28" width="904" height="134" rx="12" fill="none" stroke="#93c5fd" stroke-opacity="0.22" stroke-width="1.2"/>
  <text x="480" y="88" text-anchor="middle" fill="#ffffff" font-family="Segoe UI, Arial, sans-serif" font-size="40" font-weight="800" letter-spacing="1" filter="url(#glow)">
    WEXE KIOSKDESK
  </text>
  <text x="480" y="124" text-anchor="middle" fill="#bfdbfe" font-family="Segoe UI, Arial, sans-serif" font-size="16" font-weight="500">
    Çıkışsız Kiosk Kilidi • Ctrl+Shift+Q Yönetim • Saniye Bazlı İstatistik • Windows Shell
  </text>
  <rect x="330" y="140" width="300" height="3" rx="2" fill="#60a5fa" opacity="0.65">
    <animate attributeName="width" values="120;300;120" dur="4s" repeatCount="indefinite"/>
    <animate attributeName="x" values="420;330;420" dur="4s" repeatCount="indefinite"/>
  </rect>
</svg>

<br>

<p>
  <img src="https://img.shields.io/badge/Lock-Zero%20Escape-0F172A?style=for-the-badge" alt="Zero Escape">
  <img src="https://img.shields.io/badge/Unlock-Ctrl%2BShift%2BQ-1D4ED8?style=for-the-badge" alt="Shortcut">
  <img src="https://img.shields.io/badge/Telemetry-Seconds%20Counter-0F172A?style=for-the-badge" alt="Stats">
  <img src="https://img.shields.io/badge/Crypto-scrypt%20%2B%20Salt-1E3A8A?style=for-the-badge" alt="Crypto">
  <img src="https://img.shields.io/badge/By-%40EminKY-334155?style=for-the-badge" alt="Author">
</p>

<a href="#ekran-vitrinleri"><b>Ekran Vitrini</b></a> •
<a href="#çalışma-akışı"><b>Çalışma Akışı</b></a> •
<a href="#kurulum-menüsü"><b>Kurulum Menüsü</b></a> •
<a href="#sistem-kilitleri"><b>Sistem Kilitleri</b></a> •
<a href="#teknik-mimari"><b>Mimari & Güvenlik</b></a>

</div>

---

## Sahada Fark Yaratan Kilit Felsefesi

**Wexe KioskDesk**, tarayıcıyı tam ekran yapıp "oldu" diyen amatör çözümlerden değildir. Maksimum kilit devredeyken son kullanıcı için **bilgisayarı kapatmak haricinde çıkış yolu bırakmaz**; yönetici dünyasına geçiş ise tamamen şifreli ve kontrollüdür.

| Katman | Ne Sağlar? |
| :--- | :--- |
| **Ekran Kilidi** | Açılışta bekleme/sunum ekranıyla terminali kilitler, yetkisiz kullanımı anında durdurur. |
| **Gizli Giriş (`Ctrl+Shift+Q`)** | Şifre kutusunu açar; doğru şifre sonrası sistemin **kaç saniye çalıştığını** gösteren istatistik ekranına götürür. |
| **Tam Kontrol** | Hedef link, bekleme animasyonu, çubuklar, tarayıcı izinleri ve Windows uyku engeli tek yerden yönetilir. |

---

## Ekran Vitrini

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/01-kilit-ekrani.png" alt="Kilitli ekran" width="100%"><br><br>
      <b>01 · Kilitli Karşılama Ekranı</b><br>
      <sub>Uygulama açılır açılmaz ekranı kilitleyen kurumsal sunum görünümü</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/02-login-istatistik.png" alt="Yönetici girişi ve istatistik ekranı" width="100%"><br><br>
      <b>02 · Ctrl+Shift+Q Giriş & İstatistik</b><br>
      <sub>Doğru şifre sonrası çalışma süresini saniye bazlı gösteren panel</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/03-kurulum-menusu.png" alt="Kurulum menüsü" width="100%"><br><br>
      <b>03 · Kurulum Menüsü</b><br>
      <sub>Bekleme animasyonu, hedef URL, üst/adres çubuğu ve tarayıcı izinleri</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/04-sistem-kilitleri.png" alt="Sistem kilitleri" width="100%"><br><br>
      <b>04 · Sistem & Maksimum Kilit</b><br>
      <sub>Otomatik başlatma, Alt+Tab / Win tuşu engeli ve uyku koruması</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <img src="assets/05-kiosk-calisma.png" alt="Canlı kiosk ekranı" width="100%"><br><br>
      <b>05 · Canlı Kiosk Çalışma Anı</b><br>
      <sub>Hedef sitenin kilitli, izole ve kesintisiz terminal modunda çalışması</sub>
    </td>
  </tr>
</table>

---

## Çalışma Akışı

```mermaid
flowchart LR
    A["Açılış / Kilitli Ekran"] -->|"Ctrl + Shift + Q"| B["Yönetici Login"]
    B -->|"Doğru Şifre"| C["İstatistik Ekranı (sn)"]
    C --> D["Kurulum Menüsü"]
    C --> E["Sistem Kilitleri"]
    D & E -->|"Uygula & Başlat"| F["Kilitli Hedef Site"]
