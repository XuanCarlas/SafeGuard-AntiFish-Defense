<div align="center">

<a href="README.kk.md"><img src="https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%BF_%D2%9A%D0%B0%D0%B7%D0%B0%D2%9B%D1%88%D0%B0-9AA5A0?style=for-the-badge" alt="🇰🇿 Қазақша"></a>
<a href="README.md"><img src="https://img.shields.io/badge/%F0%9F%87%B7%F0%9F%87%BA_%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-9AA5A0?style=for-the-badge" alt="🇷🇺 Русский"></a>
<a href="README.en.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7_English-0FB463?style=for-the-badge" alt="🇬🇧 English"></a>

<img src="docs/banner-en.svg" alt="SafeGuard AntiFish Defense" width="100%">

<br>

[![Version](https://img.shields.io/badge/version-1.0.0-00C853?style=for-the-badge)](https://github.com/XuanCarlas/SafeGuard-AntiFish-Defense/releases)
[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#-installation)
[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](#)
[![Privacy by Design](https://img.shields.io/badge/Privacy-by%20Design-00B8D4?style=for-the-badge&logo=letsencrypt&logoColor=white)](#-privacy)
[![Made in Kazakhstan](https://img.shields.io/badge/Made%20in-Kazakhstan-00AFCA?style=for-the-badge)](#-developer)

<a href="#-how-it-works"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=2800&pause=900&color=3EE06A&center=true&vCenter=true&width=720&lines=Got+a+link+%E2%86%92+check+%E2%86%92+open;%F0%9F%9B%A1+On-device+anti-phishing;%F0%9F%A7%AC+IOC+%C2%B7+YARA+%C2%B7+Heuristics+%C2%B7+Risk+Engine;%F0%9F%87%B0%F0%9F%87%BF+Made+in+Kazakhstan" alt="Got a link → check → open"></a>

<a href="https://github.com/XuanCarlas/SafeGuard-AntiFish-Defense/releases/download/AntiFishing/SafeGuard-AntiFish-Defense-1.0.0.apk">
  <img src="https://img.shields.io/badge/%E2%AC%87_Download_APK-1.0.0-00E676?style=for-the-badge&labelColor=0a3b24" height="48" alt="Download APK">
</a>
&nbsp;
<a href="https://www.youtube.com/watch?v=0CO3lauBwM4">
  <img src="https://img.shields.io/badge/%E2%96%B6_Video_guide-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" height="48" alt="Video guide">
</a>

<br><br>

<a href="#-features"><img src="https://img.shields.io/badge/%E2%9A%A1_Features-0FB463?style=for-the-badge" alt="Features"></a>
<a href="#-how-it-works"><img src="https://img.shields.io/badge/%F0%9F%94%8D_How_it_works-0FB463?style=for-the-badge" alt="How it works"></a>
<a href="#-installation"><img src="https://img.shields.io/badge/%F0%9F%93%B2_Installation-0FB463?style=for-the-badge" alt="Installation"></a>
<a href="#-privacy"><img src="https://img.shields.io/badge/%F0%9F%94%90_Privacy-0FB463?style=for-the-badge" alt="Privacy"></a>
<a href="#-faq"><img src="https://img.shields.io/badge/%E2%9D%93_FAQ-0FB463?style=for-the-badge" alt="FAQ"></a>
<a href="#-developer"><img src="https://img.shields.io/badge/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BB_Contacts-0FB463?style=for-the-badge" alt="Contacts"></a>

<br><br>

<img src="docs/stats-en.svg" alt="13 protection modules · 5 risk levels · 3 languages · on-device analysis" width="100%">

</div>

---

## 🛡️ About

**SafeGuard AntiFish Defense** is an Android app that adds an extra layer of protection to your phone against **phishing**, **scam links**, **suspicious QR codes**, **malicious APKs** and **network threats**.

The core analysis runs **right on the device**. Anything you receive in a messenger, SMS or social network is checked before you open a link or install an app.

<div align="center">
<table>
  <tr>
    <td align="center"><img src="home.png" width="240" alt="Home screen"><br><sub><b>Home screen</b></sub></td>
    <td width="40"></td>
    <td align="center"><img src="home-2.png" width="240" alt="Protection modules"><br><sub><b>Protection modules</b></sub></td>
  </tr>
</table>
</div>

---

## ⚡ Features

<table>
<tr>
<td width="50%" valign="top">

#### 🌐 Web and links
- 🔗 **Link check**: phishing, domain spoofing, scam indicators
- 📷 **QR Scanner**: checks the content before opening
- 🌐 **Secure Browser**: a protected browser that checks pages before loading

#### 📱 Device
- 📦 **APK Scanner**: analyzes an app before installation
- 📞 **Number check**: warnings about suspicious calls
- 🎭 **Deepfake Scanner**: on-device analysis of photos, videos and audio

</td>
<td width="50%" valign="top">

#### 🛰️ Network and privacy
- 🛡️ **Local VPN**: on-device network filtering
- 👁️ **Privacy Shield**: blocks ad and tracking domains
- 🚫 **Network Quarantine**: restricts network access for individual apps

#### 🧠 Threat analytics
- 🧠 **Heuristic Engine**: looks for combinations of indicators
- 🧬 **YARA Scanner**: analysis with YARA rules
- 🗃️ **IOC Database**: indicators of compromise
- 📊 **Security Journal**: log of security events

</td>
</tr>
</table>

---

## 🔍 How it works

### 🔗 Link check

```mermaid
flowchart LR
    A[📩 Link] --> B[URL normalization]
    B --> C[IOC / Threat DB]
    C --> D[Homograph / Punycode]
    D --> E[Heuristics]
    E --> F{Risk Engine}
    F -->|safe| G[✅ ALLOW]
    F -->|suspicious| H[⚠️ WARN]
    F -->|dangerous| I[⛔ BLOCK]
```

SafeGuard analyzes the URL structure, domains and subdomains, Unicode/Punycode, mixed alphabets, homograph attacks, redirects and indicators of compromise.

### 🌐 Secure Browser

```mermaid
flowchart LR
    A[Messenger / SMS / social network] --> B[SafeGuard Security Gate]
    B --> C{Risk Engine}
    C --> D[Secure Browser]
    D --> E[🌍 Website]
```

Before every navigation the browser checks the URL and re-analyzes redirects. It also controls dangerous URI schemes, mixed content, cookies, trackers, downloads, site permissions and TLS errors.

> [!NOTE]
> SafeGuard does not bypass Android security mechanisms and does not intercept links covertly.

### 📦 APK check

```mermaid
flowchart LR
    A[APK] --> B[SHA-256] --> C[Manifest] --> D[Permissions] --> E[Certificate]
    E --> F[IOC] --> G[YARA] --> H[Heuristics] --> I{Risk Engine} --> J[📄 Report]
```

The decision to install always stays with the user and is made through standard Android mechanisms.

### 🛡️ Local VPN and Privacy Shield

```mermaid
flowchart TB
    A[Android apps] --> B[SafeGuard Local VPN]
    B --> C[DNS / domain / IP analysis]
    C --> D[Threat Database]
    D --> E[Privacy Shield]
    E --> F{Policy Engine}
    F --> G[✅ ALLOW]
    F --> H[⛔ BLOCK]
```

The journal shows only real protection events, with no artificial counters.

### 🧠 Risk Engine

```mermaid
flowchart LR
    S1[IOC] & S2[YARA] & S3[URL] & S4[Package] & S5[Network] & S6[Heuristics] --> T[Threat correlation]
    T --> R{Risk Engine}
    R --> L1[🟢 SAFE]
    R --> L2[🟡 LOW]
    R --> L3[🟠 MEDIUM]
    R --> L4[🔴 HIGH]
    R --> L5[🟣 CRITICAL]
```

The risk level is built from several signals: a single weak indicator does not make an object malicious on its own.

<details>
<summary><b>🎭 Deepfake Scanner: details</b></summary>

<br>

The on-device module analyzes supported **photos, videos and audio** for signs of AI manipulation:

```text
MEDIA → Preprocessing → Local Model → Artifact Analysis → Risk Evaluation → Result
```

The result is a risk estimate, not absolute proof of forgery.

</details>

---

## 📲 Installation

1. Download **[SafeGuard-AntiFish-Defense-1.0.0.apk](https://github.com/XuanCarlas/SafeGuard-AntiFish-Defense/releases/download/AntiFishing/SafeGuard-AntiFish-Defense-1.0.0.apk)**.
2. Allow installation from this source when Android asks.
3. Open the app and grant the required permissions. For Local VPN, Android will show a system prompt.
4. Watch the **[video guide](https://www.youtube.com/watch?v=0CO3lauBwM4)** to get to know the modules quickly.

---

## 🔐 Privacy

SafeGuard follows the **Privacy by Design** principle: the main protection features run on the device whenever possible.

| ❌ Not designed to store | ℹ️ Network is used only for |
|---|---|
| Passwords and PIN codes | Threat database updates |
| CVV and card data | Online reputation checks (if enabled) |
| OTP / SMS codes |  |
| Private messages and login form data |  |

---

## 🌍 Languages

| [🇰🇿 Қазақша](README.kk.md) | [🇷🇺 Русский](README.md) | [🇬🇧 English](README.en.md) |
|:---:|:---:|:---:|

---

## ❓ FAQ

<details>
<summary><b>Does SafeGuard replace an antivirus?</b></summary>
<br>
No. SafeGuard is an additional layer of protection that works alongside Android's built-in mechanisms and Google Play Protect.
</details>

<details>
<summary><b>Why does the app ask to enable a VPN?</b></summary>
<br>
Local VPN runs only on the device and is used to filter DNS requests and dangerous domains. Traffic is not sent to a third-party VPN server.
</details>

<details>
<summary><b>Do I need internet access?</b></summary>
<br>
The main checks run locally. Internet is needed for database updates and optional online reputation checks.
</details>

---

> [!WARNING]
> No security solution can guarantee detection of **100% of existing and future threats**. Stay vigilant.

---

<a id="-developer"></a>

## 👨‍💻 Developer

<table>
<tr>
<td>

**Kuanyshgali Ishimbayev**<br>
📍 Uralsk, Kazakhstan<br>
📧 [kuanishgalii@gmail.com](mailto:kuanishgalii@gmail.com)<br>
🐙 [@XuanCarlas](https://github.com/XuanCarlas)

</td>
</tr>
</table>

If you find the project useful, give it a ⭐ so more people can discover it.

<div align="center">

<br>

### 🛡️ Check. Think. Stay safe.

<sub>SafeGuard AntiFish Defense 1.0.0 · © 2026</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0FB463,100:6BEA3C&height=120&section=footer" width="100%" alt="">

</div>
