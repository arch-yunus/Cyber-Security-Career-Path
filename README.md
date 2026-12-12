![Cyber Security Career Path Banner](assets/banner.png)

# 🛡️ Cyber Security Career Path & Proficiency Framework

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Cyber Security](https://img.shields.io/badge/Domain-Cyber%20Security-blue.svg)](https://github.com/arch-yunus/Cyber-Security-Career-Path)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)

Bu depo, siber güvenlik dünyasına adım atmak isteyenlerden uzmanlaşmak isteyenlere kadar herkes için kapsamlı bir navigasyon haritası ve yetkinlik çerçevesi sunar. Sektördeki hiyerarşiyi, teknik dikey uzmanlıkları ve küresel standartlardaki basamakları (Tier 1-3) derinlemesine kapsar.

---

## 📌 İçindekiler
1. [🚀 Kariyer Yol Haritası](#-kariyer-yol-haritası)
2. [🛡️ Mavi Takım (Blue Team) - Savunma](#-mavi-takım-blue-team---savunma)
3. [⚔️ Kırmızı Takım (Red Team) - Saldırı](#-kırmızı-takım-red-team---saldırı)
4. [💜 Mor Takım (Purple Team) - Strateji](#-mor-takım-purple-team---strateji)
5. [📚 Giriş Seviyesi Gereksinimler (Temeller)](#-giriş-seviyesi-gereksinimler-temeller)
6. [📜 Sertifikasyon Matrisi](#-sertifikasyon-matrisi)
7. [🛠️ Araç Çantası (Toolbox)](#-araç-çantası-toolbox)
8. [🌐 Kaynaklar ve Platformlar](#-kaynaklar-ve-platformlar)
9. [📁 Dizin Yapısı](#-dizin-yapısı)
10. [🤝 Katkıda Bulunma](#-katkıda-bulunma)

---

## 🚀 Kariyer Yol Haritası

Siber güvenlikte ilerleme lineer değildir, ancak genel kabul görmüş teknik olgunluk seviyeleri şu şekildedir:

```mermaid
graph TD
    A[Başlangıç: Temel IT ve Network] --> B{Yol Ayrımı}
    B --> C[Mavi Takım - Savunma]
    B --> D[Kırmızı Takım - Saldırı]
    
    C --> C1[Tier 1: Security Analyst]
    C1 --> C2[Tier 2: Incident Responder]
    C2 --> C3[Tier 3: Threat Hunter / Expert]
    
    D --> D1[Junior PenTester]
    D1 --> D2[Senior PenTester]
    D2 --> D3[Red Team Operator]
    
    C2 -.-> E[Mor Takım Strategy]
    D2 -.-> E
```

---

## 🛡️ Mavi Takım (Blue Team) - Savunma
Savunma tarafı genellikle SOC (Güvenlik Operasyon Merkezi) üzerinden şekillenir ve organizasyonun dijital varlıklarını korumaya odaklanır.

### **Tier 1: Security Analyst (L1)**
*   **Rol:** İlk müdahale ve triyaj.
*   **Görevler:** 
    *   SIEM (Splunk, QRadar, ELK) alarmlarını 7/24 izlemek.
    *   Phishing analizi ve e-posta güvenliği.
    *   Gerçek saldırılar ile "False Positive" durumlarını ayırt etmek.
*   **Kritik Yetkinlikler:** Log okuma, temel network bilgisi, biletleme sistemleri.

### **Tier 2: Incident Responder (L2)**
*   **Rol:** Olay Müdahale Uzmanı.
*   **Görevler:** 
    *   L1'den gelen onaylı vakaların kök neden analizi (RCA).
    *   Memory Forensics (Volatility) ve Disk Forensics (Autopsy).
    *   Zararlı yazılım analizi (Static/Dynamic Analysis).
*   **Kritik Yetkinlikler:** İşletim sistemi iç yapısı (Internals), ileri seviye adli bilişim.

### **Tier 3: Threat Hunter / Forensic Expert (L3)**
*   **Rol:** Kıdemli Uzman & Avcı.
*   **Görevler:** 
    *   Sistemlerde henüz alarm vermemiş gizli APT gruplarını aramak.
    *   SOC otomasyonu ve Playbook yazımı.
    *   İleri seviye Reverse Engineering (Ghidra, IDA).
*   **Kritik Yetkinlikler:** KQL/SPL scripting, malware geliştirme mantığı, kurumsal mimari bilgisi.

---

## ⚔️ Kırmızı Takım (Red Team) - Saldırı
Ofansif tarafta basamaklar teknik derinlik, yaratıcılık ve savunma sistemlerini atlatma (bypass) yeteneği üzerinden ilerler.

*   **Junior PenTester:** Web ve network zaafiyet taramaları yapar, otomatik araçları (Nmap, Nessus, Burp Suite) kullanır. Temel zafiyetleri (SQLi, XSS) anlar ve raporlar.
*   **Senior PenTester:** Manuel exploitation, yetki yükseltme (Privilege Escalation) ve karmaşık sızma senaryoları kurgular. EDR sistemlerine karşı temel atlatma tekniklerini bilir.
*   **Red Team Operator:** Sadece açık bulmak değil, organizasyonun tespit ve müdahale yeteneklerini test eder. C2 (Command & Control) altyapısı kurar, sosyal mühendislik ve fiziksel güvenlik testlerini kapsar.

---

## 💜 Mor Takım (Purple Team) - Strateji
Savunma (Blue) ve Saldırı (Red) ekiplerinin birlikte çalışarak savunma mekanizmalarını sürekli iyileştirdiği entegre yapıdır.
*   **Amacı:** Saldırı senaryolarını simüle edip (Red), savunma sistemlerinin bu saldırıyı görüp görmediğini (Blue) doğrulamak ve eksikleri gidermek.

---

## 📚 Giriş Seviyesi Gereksinimler (Temeller)
Siber güvenlikte "Uzman" olmadan önce şu temel direklere çelik gibi hakim olunmalıdır:

1.  **Networking (Ağ Bilgisi):** 
    *   OSI Modeli, TCP/IP yığını.
    *   Protokoller: DNS, HTTP/S, SMTP, SMB, FTP, SSH.
    *   Subnetting, Routing, VLAN ve VPN yapıları.
2.  **Sistem Yönetimi:** 
    *   **Linux:** Dosya hiyerarşisi, izinler, Bash scripting, servis yönetimi.
    *   **Windows:** Active Directory (AD), PowerShell, Registry yapısı.
3.  **Güvenlik Temelleri:** 
    *   Kriptografi (Symmetric/Asymmetric encryption, Hashing).
    *   IAM (Identity and Access Management).
    *   Firewall, IDS/IPS ve WAF çalışma mantığı.

---

## 📜 Sertifikasyon Matrisi

| Alan | Başlangıç (L1) | Orta (L2) | İleri (L3) |
| :--- | :--- | :--- | :--- |
| **Genel** | CompTIA Security+ | GIAC GSEC | CISSP |
| **Defensive** | BTL1 / eCDA | CompTIA CySA+ / GCIH | GCFA / GNFA |
| **Offensive** | eJPT | OSCP | OSEP / OSWE / GXPN |
| **Cloud** | AWS Cloud Practitioner | AZ-500 | CCSP |

---

## 🛠️ Araç Çantası (Toolbox)

| Kategori | Araçlar |
| :--- | :--- |
| **Analiz** | Wireshark, TCPDump, CyberChef |
| **Zafiyet Tarama** | Nmap, Nessus, OpenVAS |
| **Web Güvenliği** | Burp Suite, OWASP ZAP, SQLmap |
| **Adli Bilişim** | Autopsy, Volatility, FTK Imager |
| **Saldırı / C2** | Metasploit, Cobalt Strike, Sliver |

---

## 🌐 Kaynaklar ve Platformlar
*   [TryHackMe](https://tryhackme.com): Başlangıç seviyesi için en iyi interaktif platform.
*   [HackTheBox](https://hackthebox.com): Orta ve ileri seviye makineler/challenge'lar.
*   [Blue Team Labs Online](https://blueteamlabs.online): Savunma tarafı için harika senaryolar.
*   [PortSwigger Academy](https://portswigger.net/web-security): Ücretsiz ve derinlemesine web güvenliği eğitimi.
*   [SANS Institute](https://www.sans.org): Dünyanın en saygın (ve pahalı) eğitimleri/blogları.

---

## 📁 Dizin Yapısı

Bu depo, yukarıdaki kariyer yollarını yansıtacak şekilde yapılandırılmıştır:

```bash
.
├── Blue-Team/                # Savunma odaklı içerikler
│   ├── Tier-1-Analyst/
│   ├── Tier-2-Incident/
│   └── Tier-3-Hunter/
├── Red-Team/                 # Saldırı odaklı içerikler
│   ├── Junior/
│   ├── Senior/
│   └── Operator/
├── Purple-Team/              # Strateji ve işbirliği
├── Foundations/              # Temel IT ve Network bilgileri
├── Certifications/           # Sertifika hazırlık notları
├── Resources/                # Faydalı linkler ve Labs
└── assets/                   # Görsel materyaller
```

---

## 🤝 Katkıda Bulunma
Siz de bu yol haritasını geliştirmek isterseniz:
1. Projeyi çatallayın (Fork).
2. Yeni bir dal (Branch) oluşturun.
3. Değişikliklerinizi yapın ve bir Pull Request (PR) gönderin.

---

**"Sektör statik değil, dinamiktir. En büyük aracınız merakınızdır."**

---

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<a href="https://github.com/ARAT-DYNAMICS">
  <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING%20%26%20OPEN%20SOURCE-0B1F3A?style=for-the-badge" alt="Arat Dynamics" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0BER%20G%C3%9CVENL%C4%B0K-163A5F?style=for-the-badge" alt="Project focus: SİBER GÜVENLİK" />
<img src="https://img.shields.io/badge/OPEN%20SOURCE-ARAT%20DYNAMICS-8B6F47?style=for-the-badge" alt="Open source by Arat Dynamics" />

<br/><br/>

<sub><strong>BUILDING WHAT COMES NEXT</strong></sub><br/>
<sub>Designed &amp; engineered by</sub><br/>
<a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a>
&nbsp;&middot;&nbsp;
<strong>Bahattin Yunus ÇETİN</strong>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
