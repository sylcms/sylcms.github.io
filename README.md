<div align="center">

# 🛠️ SYL CMS

### GitHub'ta Yönetilebilir Web Sitesi | Veritabanı Gerektirmez | Tek Tıkla Kur

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Ready-blue?logo=github)](https://sylcms.github.io)
[![Vercel](https://img.shields.io/badge/Vercel-Deploy-black?logo=vercel)](https://vercel.com/new/clone?repository-url=https://github.com/sylcms/sylcms.github.io)
[![Netlify](https://img.shields.io/badge/Netlify-Deploy-00C7B7?logo=netlify)](https://app.netlify.com/start/deploy?repository=https://github.com/sylcms/sylcms.github.io)
[![SYL Ecosystem](https://img.shields.io/badge/Built_with-SYL_Ecosystem-E8192C)](https://github.com/mustafa-soylu-full-stack-developer)

**[🌐 Canlı Site](https://sylcms.github.io)** &nbsp;·&nbsp;
**[⚡ Kurulum](https://sylcms.github.io/install/)** &nbsp;·&nbsp;
**[🎮 Demo](https://sylcms.github.io/demo/)** &nbsp;·&nbsp;
**[📖 API](https://sylcms.github.io/api/)** &nbsp;·&nbsp;
**[🖥️ Admin](https://sylcms.github.io/admin/)**

---

### 🌍 Bu README Diğer Dillerde / This README in Other Languages

| Dil / Language | |
|:---|:---|
| 🇹🇷 Türkçe | [Aşağıda okuyun ↓](#-türkçe) |
| 🇬🇧 English | [Read below ↓](#-english) |
| 🇪🇸 Español | [Leer abajo ↓](#-español) |
| 🇵🇹 Português | [Ler abaixo ↓](#-português) |
| 🇩🇪 Deutsch | [Unten lesen ↓](#-deutsch) |
| 🇫🇷 Français | [Lire ci-dessous ↓](#-français) |
| 🇮🇹 Italiano | [Leggi sotto ↓](#-italiano) |
| 🇸🇦 العربية | [اقرأ أدناه ↓](#-العربية) |
| 🇮🇳 हिन्दी | [नीचे पढ़ें ↓](#-हिन्दी) |
| 🇨🇳 中文 | [向下阅读 ↓](#-中文) |
| 🇷🇺 Русский | [Читать ниже ↓](#-русский) |
| 🇯🇵 日本語 | [下を読む ↓](#-日本語) |

</div>

---

## 🇹🇷 Türkçe

### SYL CMS Nedir?

SYL CMS, **hiçbir veritabanı veya özel sunucu gerektirmeden** GitHub deposunu hem kod deposu hem de içerik yönetim sistemi olarak kullanan açık kaynak bir CMS'dir.

```
GitHub Deposu  =  Veritabanı
GitHub API     =  Backend
GitHub Pages   =  Frontend (ücretsiz hosting)
Tarayıcı       =  Admin Panel
```

### En Büyük Avantaj Nedir?

> Geleneksel CMS sistemlerinde (WordPress, Drupal vb.) MySQL veritabanı, PHP sunucusu, hosting ücreti gerekir.
> **SYL CMS ile bunların hiçbiri gerekmez.**
> GitHub, Vercel veya Netlify'de **tamamen ücretsiz** çalışır.

### Nerede Çalışır?

| Platform | Ücretsiz Plan | Özel Domain | Tek Tıkla |
|:---|:---:|:---:|:---:|
| GitHub Pages | ✅ | ✅ | ✅ |
| Vercel | ✅ | ✅ | ✅ |
| Netlify | ✅ | ✅ | ✅ |
| Cloudflare Pages | ✅ | ✅ | ✅ |

### Özellikler

| Özellik | Durum |
|:---|:---:|
| GitHub Pages deploy | ✅ |
| Vercel / Netlify deploy | ✅ |
| Tarayıcı tabanlı admin panel | ✅ |
| Markdown içerik editörü | ✅ |
| Çoklu dil (TR/EN/AR/DE/FR/ES...) | ✅ |
| Modüler yapı (aktif/pasif modüller) | ✅ |
| API endpoint | ✅ |
| Yapay zeka hazır (AI-ready) | ✅ |
| Sunucu gerektirmez | ✅ |
| Veritabanı gerektirmez | ✅ |
| Tamamen ücretsiz | ✅ |

### Hızlı Kurulum (GitHub Pages)

**Adım 1 — GitHub Token Alın**

1. GitHub'a giriş yapın → [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow)
2. "Note" alanına `SYL CMS Admin` yazın
3. **Tüm `repo` izinlerini** işaretleyin (repo, repo:status, repo_deployment, public_repo, repo:invite, security_events)
4. `workflow` iznini işaretleyin
5. "Generate token" butonuna tıklayın
6. Token'ı kopyalayın ve güvenli bir yere kaydedin (**bir daha göremezsiniz!**)

**Adım 2 — Depoyu Fork Edin**

```bash
# GitHub üzerinden fork:
# https://github.com/sylcms/sylcms.github.io/fork
# Depo adını: KULLANICIADINIZ.github.io yapın

# Veya komut satırından:
gh repo fork sylcms/sylcms.github.io --clone
```

**Adım 3 — GitHub Pages Aktif Edin**

1. Depo → Settings → Pages
2. Source: "Deploy from a branch"
3. Branch: `main` / `(root)`
4. Save

**Adım 4 — Admin Paneli Açın**

```
https://KULLANICIADINIZ.github.io/admin/
```

Token'ı ve depo adını girin → İçerik oluşturmaya başlayın!

### Uygulama Geliştirme

SYL CMS'i temel alarak kendi uygulamalarınızı geliştirebilirsiniz:

```javascript
// Herhangi bir sayfadan içerik çekme
fetch('https://raw.githubusercontent.com/KULLANICIADINIZ/REPO/main/_content/pages/sayfa.md')
  .then(r => r.text())
  .then(markdown => {
    // Markdown'ı işleyin
    document.getElementById('content').innerHTML = parseMarkdown(markdown);
  });
```

---

## 🇬🇧 English

### What is SYL CMS?

SYL CMS is an open-source content management system that uses your **GitHub repository as both code storage and database** — no server or database required.

```
GitHub Repository  =  Database
GitHub API         =  Backend
GitHub Pages       =  Frontend (free hosting)
Browser            =  Admin Panel
```

### Why SYL CMS?

> Traditional CMS systems (WordPress, Drupal, etc.) require a MySQL database, PHP server, and hosting costs.
> **With SYL CMS, none of these are needed.**
> It runs **completely free** on GitHub, Vercel, or Netlify.

### Where Does It Run?

| Platform | Free Plan | Custom Domain | One-Click |
|:---|:---:|:---:|:---:|
| GitHub Pages | ✅ | ✅ | ✅ |
| Vercel | ✅ | ✅ | ✅ |
| Netlify | ✅ | ✅ | ✅ |
| Cloudflare Pages | ✅ | ✅ | ✅ |

### Quick Setup (GitHub Pages)

**Step 1 — Get a GitHub Token**

1. Go to [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow)
2. Enter "Note": `SYL CMS Admin`
3. Check **all `repo` permissions**
4. Check `workflow`
5. Click "Generate token"
6. Copy and save your token (**you won't see it again!**)

**Step 2 — Fork the Repository**

```bash
# On GitHub: https://github.com/sylcms/sylcms.github.io/fork
# Set repo name to: YOURUSERNAME.github.io

# Or via CLI:
gh repo fork sylcms/sylcms.github.io --clone
```

**Step 3 — Enable GitHub Pages**

1. Repository → Settings → Pages
2. Source: "Deploy from a branch"
3. Branch: `main` / `(root)` → Save

**Step 4 — Open Admin Panel**

```
https://YOURUSERNAME.github.io/admin/
```

Enter your token and repository → Start creating content!

### One-Click Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/sylcms/sylcms.github.io)

### One-Click Deploy to Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/sylcms/sylcms.github.io)

---

## 🇪🇸 Español

### ¿Qué es SYL CMS?

SYL CMS es un sistema de gestión de contenido de código abierto que utiliza tu **repositorio de GitHub como base de datos** — sin servidor ni base de datos requerida.

```
Repositorio GitHub  =  Base de datos
GitHub API          =  Backend
GitHub Pages        =  Frontend (hosting gratuito)
Navegador           =  Panel de administración
```

### ¿Por qué SYL CMS?

> Los CMS tradicionales (WordPress, Drupal) requieren MySQL, PHP y costos de hosting.
> **Con SYL CMS, nada de eso es necesario.**
> Funciona **completamente gratis** en GitHub, Vercel o Netlify.

### Instalación Rápida

1. Obtén un token en [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — marca todos los permisos `repo`
2. Haz fork: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. Activa GitHub Pages: Settings → Pages → main → Save
4. Abre el panel: `https://TUUSUARIO.github.io/admin/`

---

## 🇵🇹 Português

### O que é SYL CMS?

SYL CMS é um sistema de gerenciamento de conteúdo de código aberto que usa seu **repositório GitHub como banco de dados** — sem servidor ou banco de dados necessário.

```
Repositório GitHub  =  Banco de Dados
GitHub API          =  Backend
GitHub Pages        =  Frontend (hospedagem gratuita)
Navegador           =  Painel Admin
```

### Por que SYL CMS?

> CMS tradicionais (WordPress, Drupal) exigem MySQL, PHP e custos de hospedagem.
> **Com SYL CMS, nada disso é necessário.**
> Funciona **completamente gratuito** no GitHub, Vercel ou Netlify.

### Instalação Rápida

1. Obtenha um token em [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — marque todas as permissões `repo`
2. Faça fork: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. Ative GitHub Pages: Settings → Pages → main → Save
4. Abra o painel: `https://SEUUSUARIO.github.io/admin/`

---

## 🇩🇪 Deutsch

### Was ist SYL CMS?

SYL CMS ist ein Open-Source-Content-Management-System, das dein **GitHub-Repository als Datenbank** verwendet — kein Server oder Datenbank erforderlich.

```
GitHub Repository  =  Datenbank
GitHub API         =  Backend
GitHub Pages       =  Frontend (kostenloses Hosting)
Browser            =  Admin-Panel
```

### Warum SYL CMS?

> Traditionelle CMS (WordPress, Drupal) erfordern MySQL, PHP und Hosting-Kosten.
> **Mit SYL CMS ist nichts davon nötig.**
> Läuft **völlig kostenlos** auf GitHub, Vercel oder Netlify.

### Schnellinstallation

1. Token holen: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — alle `repo`-Berechtigungen aktivieren
2. Fork erstellen: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. GitHub Pages aktivieren: Settings → Pages → main → Save
4. Admin öffnen: `https://DEINBENUTZERNAME.github.io/admin/`

---

## 🇫🇷 Français

### Qu'est-ce que SYL CMS?

SYL CMS est un système de gestion de contenu open source qui utilise votre **dépôt GitHub comme base de données** — aucun serveur ni base de données requis.

```
Dépôt GitHub  =  Base de données
GitHub API    =  Backend
GitHub Pages  =  Frontend (hébergement gratuit)
Navigateur    =  Panneau d'administration
```

### Pourquoi SYL CMS?

> Les CMS traditionnels (WordPress, Drupal) nécessitent MySQL, PHP et des coûts d'hébergement.
> **Avec SYL CMS, rien de tout cela n'est nécessaire.**
> Fonctionne **entièrement gratuitement** sur GitHub, Vercel ou Netlify.

### Installation Rapide

1. Obtenez un token : [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — cochez toutes les permissions `repo`
2. Fork : [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. Activez GitHub Pages : Settings → Pages → main → Save
4. Ouvrez le panneau : `https://VOTRENOMDUTILISATEUR.github.io/admin/`

---

## 🇮🇹 Italiano

### Cos'è SYL CMS?

SYL CMS è un sistema di gestione dei contenuti open source che utilizza il tuo **repository GitHub come database** — nessun server o database richiesto.

```
Repository GitHub  =  Database
GitHub API         =  Backend
GitHub Pages       =  Frontend (hosting gratuito)
Browser            =  Pannello Admin
```

### Installazione Rapida

1. Ottieni un token: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — seleziona tutti i permessi `repo`
2. Fork: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. Attiva GitHub Pages: Settings → Pages → main → Save
4. Apri il pannello: `https://TUONOME.github.io/admin/`

---

## 🇸🇦 العربية

### ما هو SYL CMS؟

SYL CMS هو نظام إدارة محتوى مفتوح المصدر يستخدم **مستودع GitHub الخاص بك كقاعدة بيانات** — لا يتطلب خادمًا أو قاعدة بيانات.

```
مستودع GitHub  =  قاعدة البيانات
GitHub API     =  الخلفية
GitHub Pages   =  الواجهة (استضافة مجانية)
المتصفح        =  لوحة التحكم
```

### لماذا SYL CMS؟

> أنظمة إدارة المحتوى التقليدية (WordPress، Drupal) تتطلب MySQL وPHP وتكاليف الاستضافة.
> **مع SYL CMS، لا شيء من هذا مطلوب.**
> يعمل **مجانًا تمامًا** على GitHub أو Vercel أو Netlify.

### التثبيت السريع

1. احصل على رمز مميز: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — حدد جميع أذونات `repo`
2. انسخ المستودع: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. فعّل GitHub Pages: Settings → Pages → main → Save
4. افتح لوحة التحكم: `https://اسمك.github.io/admin/`

---

## 🇮🇳 हिन्दी

### SYL CMS क्या है?

SYL CMS एक ओपन-सोर्स कंटेंट मैनेजमेंट सिस्टम है जो आपके **GitHub रिपॉजिटरी को डेटाबेस के रूप में** उपयोग करता है — कोई सर्वर या डेटाबेस की आवश्यकता नहीं।

```
GitHub Repository  =  डेटाबेस
GitHub API         =  बैकएंड
GitHub Pages       =  फ्रंटएंड (मुफ्त होस्टिंग)
ब्राउज़र           =  एडमिन पैनल
```

### त्वरित स्थापना

1. टोकन प्राप्त करें: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — सभी `repo` अनुमतियां चेक करें
2. फोर्क करें: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. GitHub Pages सक्रिय करें: Settings → Pages → main → Save
4. एडमिन पैनल खोलें: `https://YOURUSERNAME.github.io/admin/`

---

## 🇨🇳 中文

### SYL CMS 是什么？

SYL CMS 是一个开源内容管理系统，将您的 **GitHub 仓库用作数据库** — 无需服务器或数据库。

```
GitHub 仓库   =  数据库
GitHub API   =  后端
GitHub Pages =  前端（免费托管）
浏览器        =  管理面板
```

### 为什么选择 SYL CMS？

> 传统 CMS（WordPress、Drupal 等）需要 MySQL、PHP 和托管费用。
> **使用 SYL CMS，这些都不需要。**
> 在 GitHub、Vercel 或 Netlify 上**完全免费**运行。

### 快速安装

1. 获取令牌：[github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — 选中所有 `repo` 权限
2. Fork：[github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. 启用 GitHub Pages：Settings → Pages → main → Save
4. 打开管理面板：`https://您的用户名.github.io/admin/`

---

## 🇷🇺 Русский

### Что такое SYL CMS?

SYL CMS — это CMS с открытым исходным кодом, которая использует ваш **репозиторий GitHub в качестве базы данных** — без сервера и базы данных.

```
Репозиторий GitHub  =  База данных
GitHub API          =  Бэкенд
GitHub Pages        =  Фронтенд (бесплатный хостинг)
Браузер             =  Панель администратора
```

### Быстрая установка

1. Получите токен: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — отметьте все разрешения `repo`
2. Сделайте форк: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. Активируйте GitHub Pages: Settings → Pages → main → Save
4. Откройте панель: `https://ВАШЕИМЯ.github.io/admin/`

---

## 🇯🇵 日本語

### SYL CMSとは？

SYL CMSは、**GitHubリポジトリをデータベースとして**使用するオープンソースのCMSです — サーバーやデータベースは不要です。

```
GitHubリポジトリ  =  データベース
GitHub API       =  バックエンド
GitHub Pages     =  フロントエンド（無料ホスティング）
ブラウザ          =  管理パネル
```

### クイックインストール

1. トークン取得: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — すべての`repo`権限にチェック
2. フォーク: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. GitHub Pages有効化: Settings → Pages → main → Save
4. 管理パネルを開く: `https://あなたのユーザー名.github.io/admin/`

---

## 📁 File Structure / Dosya Yapısı

```
sylcms.github.io/
├── _content/
│   ├── config.json      ← Site settings / Site ayarları
│   ├── pages/           ← Markdown pages / Markdown sayfalar
│   └── posts/           ← Blog posts / Blog yazıları
├── admin/
│   └── index.html       ← Browser admin panel / Tarayıcı admin paneli
├── install/
│   └── index.html       ← Installation guide / Kurulum kılavuzu
├── demo/
│   └── index.html       ← Live demo / Canlı demo
├── api/
│   └── index.html       ← API documentation
└── index.html           ← Homepage / Ana sayfa
```

## ⚡ One-Click Deploy

| Platform | Deploy |
|:---|:---|
| **Vercel** | [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/sylcms/sylcms.github.io) |
| **Netlify** | [![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/sylcms/sylcms.github.io) |
| **GitHub Pages** | [Fork & Enable Pages →](https://github.com/sylcms/sylcms.github.io/fork) |

## 📄 License / Lisans

MIT — Free to use with attribution / Kaynak göstererek serbestçe kullanılabilir.

---

<div align="center">

### 🙏 Teşekkür / Credits

> Bu proje **[SYL Ekosistemi](https://github.com/mustafa-soylu-full-stack-developer)** ile geliştirilmiştir.  
> **Built with [SYL Ecosystem](https://github.com/mustafa-soylu-full-stack-developer)**  
> **Desarrollado con [SYL Ecosystem](https://github.com/mustafa-soylu-full-stack-developer)**  
> **Entwickelt mit [SYL Ecosystem](https://github.com/mustafa-soylu-full-stack-developer)**  
> **Construit avec [SYL Ecosystem](https://github.com/mustafa-soylu-full-stack-developer)**

### 💛 Geliştirici / Developer

**[Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer)**

[![GitHub](https://img.shields.io/badge/GitHub-mustafa--soylu--full--stack--developer-181717?logo=github)](https://github.com/mustafa-soylu-full-stack-developer)
[![SYL](https://img.shields.io/badge/SYL-Ecosystem-E8192C)](https://github.com/mustafa-soylu-full-stack-developer/syl)

> SYL CMS Geliştirme Ekibi olarak Mustafa Soylu'ya ve SYL ekosistemine katkılarından dolayı içtenlikle teşekkür ederiz.  
> We sincerely thank Mustafa Soylu and the SYL ecosystem for their contributions.  
> Gracias a Mustafa Soylu y al ecosistema SYL por sus contribuciones.  
> Nous remercions sincèrement Mustafa Soylu et l'écosystème SYL pour leurs contributions.  
> شكرًا جزيلًا لـ Mustafa Soylu ونظام SYL Ecosystem على مساهماتهم.  
> Mustafa Soylu और SYL ecosystem को उनके योगदान के लिए हार्दिक धन्यवाद।  
> 衷心感谢 Mustafa Soylu 和 SYL 生态系统的贡献。

</div>
