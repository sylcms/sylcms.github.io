# SYL CMS

> **GitHub'ta yönetilebilir web sitesi — tek tıkla kur, tarayıcıdan yönet**

[![MIT Lisansı](https://img.shields.io/badge/Lisans-MIT-green.svg)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-blue)](https://sylcms.github.io)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-black)](https://vercel.com/new/clone?repository-url=https://github.com/sylcms/sylcms.github.io)
[![SYL Ecosystem](https://img.shields.io/badge/Built%20with-SYL%20Ecosystem-E8192C)](https://github.com/mustafa-soylu-full-stack-developer)

**[🌐 Canlı Site](https://sylcms.github.io)** · **[⚡ Kurulum](https://sylcms.github.io/install/)** · **[🎮 Demo](https://sylcms.github.io/demo/)** · **[📖 API](https://sylcms.github.io/api/)**

---

## Nedir?

SYL CMS, GitHub deposunu hem kod hem de veritabanı olarak kullanan, sunucu gerektirmeyen açık kaynak içerik yönetim sistemidir.

```
GitHub repo = Veri tabanı
GitHub API  = Backend  
GitHub Pages = Frontend
Tarayıcı     = Admin Panel
```

## Hızlı Başlangıç

```bash
# 1. Fork et
gh repo fork sylcms/sylcms.github.io --clone

# 2. Ayarla
nano _content/config.json

# 3. Deploy
git push  # GitHub Pages otomatik devreye girer
```

## Özellikler

| Özellik | Durum |
|---|---|
| GitHub Pages deploy | ✅ |
| Vercel / Netlify deploy | ✅ |
| Tarayıcı tabanlı admin | ✅ |
| Markdown içerik | ✅ |
| Çoklu dil (TR/EN/AR/DE/FR) | ✅ |
| Modüler yapı | ✅ |
| API endpoint | ✅ |
| Yapay zeka hazır | ✅ |

## Dosya Yapısı

```
sylcms.github.io/
├── _content/
│   ├── config.json      ← Site ayarları
│   ├── pages/           ← Markdown sayfalar
│   └── posts/           ← Blog yazıları
├── admin/
│   └── index.html       ← Admin panel (tarayıcı tabanlı)
├── install/
│   └── index.html       ← Kurulum kılavuzu
├── demo/
│   └── index.html       ← Canlı demo
├── api/
│   └── index.html       ← API dökümantasyon
└── index.html           ← Ana sayfa
```

## Admin Paneli

```
https://sylcms.github.io/admin/
```

GitHub Personal Access Token ile giriş yapın. Token yerel olarak saklanır, sunucuya gönderilmez.

## Dil Desteği

🇹🇷 Türkçe · 🇬🇧 English · 🇸🇦 العربية · 🇩🇪 Deutsch · 🇫🇷 Français

## Lisans

MIT — Kaynak göstererek serbestçe kullanılabilir.

---

> Bu proje [SYL Ekosistemi](https://github.com/mustafa-soylu-full-stack-developer) ile geliştirilmiştir.  
> Geliştirici: **[Mustafa Soylu](https://github.com/mustafa-soylu-full-stack-developer)**
