<div align="center">

# SYL CMS

**GitHub'ta Yönetilebilir Web Sitesi | Veritabanı Gerektirmez | Tek Tıkla Kur**

[![MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Pages](https://img.shields.io/badge/GitHub_Pages-Ready-blue)](https://sylcms.github.io)
[![Vercel](https://img.shields.io/badge/Vercel-Deploy-black)](https://vercel.com/new/clone?repository-url=https://github.com/sylcms/sylcms.github.io)
[![Netlify](https://img.shields.io/badge/Netlify-Deploy-00C7B7)](https://app.netlify.com/start/deploy?repository=https://github.com/sylcms/sylcms.github.io)
[![SYL](https://img.shields.io/badge/Built_with-SYL_Ecosystem-E8192C)](https://github.com/mustafa-soylu-full-stack-developer)

[Canlı Site](https://sylcms.github.io) &nbsp;·&nbsp;
[Kurulum](https://sylcms.github.io/install/) &nbsp;·&nbsp;
[Demo](https://sylcms.github.io/demo/) &nbsp;·&nbsp;
[Admin](https://sylcms.github.io/admin/)

---

**Dil seçin / Select language:**

</div>

<details open>
<summary>TR &nbsp;Türkçe</summary>

## SYL CMS Nedir?

SYL CMS, **hiçbir veritabanı veya özel sunucu gerektirmeden** GitHub deposunu hem kod deposu hem de içerik yönetim sistemi olarak kullanan açık kaynak bir CMS'dir.

```
GitHub Deposu  =  Veritabanı
GitHub API     =  Backend
GitHub Pages   =  Frontend (ücretsiz hosting)
Tarayıcı       =  Admin Panel
```

### En Büyük Avantaj

> Geleneksel CMS sistemlerinde (WordPress, Drupal vb.) MySQL veritabanı, PHP sunucusu ve hosting ücreti gerekir.
> **SYL CMS ile bunların hiçbiri gerekmez.**
> GitHub, Vercel veya Netlify'de **tamamen ücretsiz** çalışır.

### Nerede Çalışır?

| Platform | Ücretsiz | Özel Domain | Tek Tıkla |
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
| Çoklu dil (TR/EN/AR/DE/FR...) | ✅ |
| Modüler yapı | ✅ |
| API endpoint | ✅ |
| Yapay zeka hazır | ✅ |
| Sunucu gerektirmez | ✅ |
| Tamamen ücretsiz | ✅ |

### Adım Adım Kurulum

**1. GitHub Token Alın**

1. [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) adresine gidin
2. "Note": `SYL CMS Admin` yazın
3. **Tüm `repo` izinlerini** işaretleyin
4. `workflow` iznini işaretleyin
5. "Generate token" tıklayın → Kopyalayın ve saklayın

**2. Depoyu Fork Edin**

[github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork) adresine gidin.
Depo adını `KULLANICIADINIZ.github.io` yapın.

**3. GitHub Pages Aktif Edin**

Depo → Settings → Pages → Source: main / (root) → Save

**4. Admin Paneli Açın**

```
https://KULLANICIADINIZ.github.io/admin/
```

Token'ı ve depo adını girin. Başlayın!

### Uygulama Geliştirme

```javascript
// İçerik çekme
fetch('https://raw.githubusercontent.com/KULLANICI/REPO/main/_content/pages/sayfa.md')
  .then(r => r.text())
  .then(md => console.log(md));
```

</details>

---

<details>
<summary>EN &nbsp;English</summary>

## What is SYL CMS?

SYL CMS is an open-source CMS that uses your **GitHub repository as a database** — no server or database required.

```
GitHub Repository  =  Database
GitHub API         =  Backend
GitHub Pages       =  Frontend (free hosting)
Browser            =  Admin Panel
```

### Why SYL CMS?

> Traditional CMS (WordPress, Drupal) require MySQL, PHP and hosting costs.
> **With SYL CMS, none of that is needed.**
> Runs **completely free** on GitHub, Vercel, or Netlify.

### Where Does It Run?

| Platform | Free | Custom Domain | One-Click |
|:---|:---:|:---:|:---:|
| GitHub Pages | ✅ | ✅ | ✅ |
| Vercel | ✅ | ✅ | ✅ |
| Netlify | ✅ | ✅ | ✅ |
| Cloudflare Pages | ✅ | ✅ | ✅ |

### Features

| Feature | Status |
|:---|:---:|
| GitHub Pages deploy | ✅ |
| Vercel / Netlify deploy | ✅ |
| Browser-based admin panel | ✅ |
| Markdown content editor | ✅ |
| Multi-language (TR/EN/AR/DE/FR...) | ✅ |
| Modular architecture | ✅ |
| API endpoint | ✅ |
| AI-ready | ✅ |
| No server required | ✅ |
| Completely free | ✅ |

### Step-by-Step Setup

**1. Get a GitHub Token**

1. Go to [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow)
2. Note: `SYL CMS Admin`
3. Check **all `repo` permissions**
4. Check `workflow`
5. Click "Generate token" → Copy and save it

**2. Fork the Repository**

Go to [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork).
Set repository name to `YOURUSERNAME.github.io`.

**3. Enable GitHub Pages**

Repository → Settings → Pages → Source: main / (root) → Save

**4. Open Admin Panel**

```
https://YOURUSERNAME.github.io/admin/
```

Enter your token and repository name. Start creating content!

### One-Click Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/sylcms/sylcms.github.io)

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/sylcms/sylcms.github.io)

</details>

---

<details>
<summary>ES &nbsp;Español</summary>

## ¿Qué es SYL CMS?

SYL CMS es un CMS de código abierto que usa tu **repositorio GitHub como base de datos** — sin servidor ni base de datos.

```
Repositorio GitHub  =  Base de datos
GitHub API          =  Backend
GitHub Pages        =  Frontend (hosting gratuito)
Navegador           =  Panel de administración
```

### ¿Por qué SYL CMS?

> WordPress, Drupal, etc. requieren MySQL, PHP y costos de hosting.
> **Con SYL CMS, nada de eso es necesario.**

### Instalación Rápida

1. Token: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — marca todos los permisos `repo`
2. Fork: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. GitHub Pages: Settings → Pages → main → Save
4. Admin: `https://TUUSUARIO.github.io/admin/`

</details>

---

<details>
<summary>PT &nbsp;Português</summary>

## O que é SYL CMS?

SYL CMS é um CMS de código aberto que usa seu **repositório GitHub como banco de dados** — sem servidor ou banco de dados.

```
Repositório GitHub  =  Banco de Dados
GitHub API          =  Backend
GitHub Pages        =  Frontend (hospedagem gratuita)
Navegador           =  Painel Admin
```

### Por que SYL CMS?

> WordPress, Drupal etc. exigem MySQL, PHP e custos de hospedagem.
> **Com SYL CMS, nada disso é necessário.**

### Instalação Rápida

1. Token: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — marque todas as permissões `repo`
2. Fork: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. GitHub Pages: Settings → Pages → main → Save
4. Admin: `https://SEUUSUARIO.github.io/admin/`

</details>

---

<details>
<summary>DE &nbsp;Deutsch</summary>

## Was ist SYL CMS?

SYL CMS ist ein Open-Source-CMS, das dein **GitHub-Repository als Datenbank** verwendet — kein Server oder Datenbank erforderlich.

```
GitHub Repository  =  Datenbank
GitHub API         =  Backend
GitHub Pages       =  Frontend (kostenloses Hosting)
Browser            =  Admin-Panel
```

### Warum SYL CMS?

> WordPress, Drupal etc. erfordern MySQL, PHP und Hosting-Kosten.
> **Mit SYL CMS ist nichts davon nötig.**

### Schnellinstallation

1. Token: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — alle `repo`-Berechtigungen aktivieren
2. Fork: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. GitHub Pages: Settings → Pages → main → Save
4. Admin: `https://DEINBENUTZERNAME.github.io/admin/`

</details>

---

<details>
<summary>FR &nbsp;Français</summary>

## Qu'est-ce que SYL CMS?

SYL CMS est un CMS open source qui utilise votre **dépôt GitHub comme base de données** — sans serveur ni base de données.

```
Dépôt GitHub  =  Base de données
GitHub API    =  Backend
GitHub Pages  =  Frontend (hébergement gratuit)
Navigateur    =  Panneau d'administration
```

### Pourquoi SYL CMS?

> WordPress, Drupal etc. nécessitent MySQL, PHP et des coûts d'hébergement.
> **Avec SYL CMS, rien de tout cela n'est nécessaire.**

### Installation Rapide

1. Token: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — cochez toutes les permissions `repo`
2. Fork: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. GitHub Pages: Settings → Pages → main → Save
4. Admin: `https://VOTRENOMDUTILISATEUR.github.io/admin/`

</details>

---

<details>
<summary>IT &nbsp;Italiano</summary>

## Cos'è SYL CMS?

SYL CMS è un CMS open source che utilizza il tuo **repository GitHub come database** — nessun server o database richiesto.

### Installazione Rapida

1. Token: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — seleziona tutti i permessi `repo`
2. Fork: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. GitHub Pages: Settings → Pages → main → Save
4. Admin: `https://TUONOME.github.io/admin/`

</details>

---

<details>
<summary>AR &nbsp;العربية</summary>

## ما هو SYL CMS؟

SYL CMS هو نظام إدارة محتوى مفتوح المصدر يستخدم **مستودع GitHub الخاص بك كقاعدة بيانات** — لا يتطلب خادمًا أو قاعدة بيانات.

```
مستودع GitHub  =  قاعدة البيانات
GitHub API     =  الخلفية
GitHub Pages   =  الواجهة (استضافة مجانية)
المتصفح        =  لوحة التحكم
```

### التثبيت السريع

1. احصل على رمز مميز: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — حدد جميع أذونات `repo`
2. انسخ المستودع: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. فعّل GitHub Pages: Settings → Pages → main → Save
4. لوحة التحكم: `https://اسمك.github.io/admin/`

</details>

---

<details>
<summary>HI &nbsp;हिन्दी</summary>

## SYL CMS क्या है?

SYL CMS एक ओपन-सोर्स CMS है जो आपके **GitHub रिपॉजिटरी को डेटाबेस** के रूप में उपयोग करता है — कोई सर्वर या डेटाबेस आवश्यक नहीं।

### त्वरित स्थापना

1. टोकन: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — सभी `repo` अनुमतियां चेक करें
2. फोर्क: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. GitHub Pages: Settings → Pages → main → Save
4. एडमिन: `https://YOURUSERNAME.github.io/admin/`

</details>

---

<details>
<summary>ZH &nbsp;中文</summary>

## SYL CMS 是什么？

SYL CMS 是一个开源 CMS，将您的 **GitHub 仓库用作数据库** — 无需服务器或数据库。

```
GitHub 仓库   =  数据库
GitHub API   =  后端
GitHub Pages =  前端（免费托管）
浏览器        =  管理面板
```

### 快速安装

1. 获取令牌：[github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — 选中所有 `repo` 权限
2. Fork：[github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. 启用 GitHub Pages：Settings → Pages → main → Save
4. 管理面板：`https://您的用户名.github.io/admin/`

</details>

---

<details>
<summary>RU &nbsp;Русский</summary>

## Что такое SYL CMS?

SYL CMS — CMS с открытым исходным кодом, использующая **репозиторий GitHub в качестве базы данных** — без сервера и БД.

### Быстрая установка

1. Токен: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — отметьте все разрешения `repo`
2. Форк: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. GitHub Pages: Settings → Pages → main → Save
4. Панель: `https://ВАШЕИМЯ.github.io/admin/`

</details>

---

<details>
<summary>JA &nbsp;日本語</summary>

## SYL CMSとは？

SYL CMSは、**GitHubリポジトリをデータベース**として使用するオープンソースCMSです — サーバー・データベース不要。

### クイックインストール

1. トークン取得: [github.com/settings/tokens/new](https://github.com/settings/tokens/new?description=SYL+CMS+Admin&scopes=repo,workflow) — すべての`repo`権限にチェック
2. フォーク: [github.com/sylcms/sylcms.github.io/fork](https://github.com/sylcms/sylcms.github.io/fork)
3. GitHub Pages有効化: Settings → Pages → main → Save
4. 管理パネル: `https://あなたのユーザー名.github.io/admin/`

</details>

---

## Dosya Yapısı / File Structure

```
sylcms.github.io/
├── _content/
│   ├── config.json      ← Site ayarları / Settings
│   ├── pages/           ← Markdown sayfalar / Pages
│   └── posts/           ← Blog yazıları / Posts
├── admin/index.html     ← Tarayıcı admin paneli / Browser admin
├── install/index.html   ← Kurulum kılavuzu / Install guide
├── demo/index.html      ← Canlı demo / Live demo
├── api/index.html       ← API dökümantasyon
└── index.html           ← Ana sayfa / Homepage
```

## One-Click Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/sylcms/sylcms.github.io)

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/sylcms/sylcms.github.io)

## License

MIT

---

<div align="center">

**Bu proje SYL Ekosistemi ile geliştirilmiştir.**

**Geliştirici / Developer: [Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer)**

[![GitHub](https://img.shields.io/badge/GitHub-mustafa--soylu--full--stack--developer-181717?logo=github)](https://github.com/mustafa-soylu-full-stack-developer)

> SYL CMS ekibi olarak Mustafa Soylu'ya ve SYL ekosistemine katkılarından dolayı içtenlikle teşekkür ederiz.

</div>
