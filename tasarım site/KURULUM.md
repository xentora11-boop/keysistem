# Xentora Design — Kurulum & Yayınlama Rehberi

## Dosya Yapısı
```
tasarım site/
├── index.html          → Ana sayfa (galeri)
├── css/style.css       → Tasarım
├── js/app.js           → Galeri motoru
├── data/designs.json   → Tasarım listesi (admin panel buraya yazar)
├── admin/              → Yönetim paneli (resim ekleme)
├── images/
│   ├── logo.png        → Logo
│   └── uploads/        → Tasarım görselleri buraya yüklenir
└── netlify.toml        → Netlify ayarı
```

---

## 1) Netlify'da Yayınlama

Admin panelinin (resim ekleme) çalışması için sitenin bir **GitHub reposuna** bağlı
olması gerekir. Sadece sürükle-bırak ile yayınlarsan site görünür ama admin panel
resim kaydedemez. Doğru yol:

### Adımlar
1. Bu klasörü bir **GitHub reposuna** yükle (GitHub Desktop ile kolayca yapılır).
2. https://app.netlify.com → **Add new site → Import an existing project**
3. GitHub'ı seç, bu repoyu seç. Ayar sorarsa:
   - Build command: **boş bırak**
   - Publish directory: **.** (nokta)
4. **Deploy** → site yayında.

---

## 2) Admin Panelini Aktifleştirme (resim ekleme)

Netlify panelinde, sitenin ayarlarından:

1. **Site configuration → Identity → Enable Identity**
2. **Identity → Registration** → **Invite only** seç (sadece sen girebilesin)
3. **Identity → Services → Git Gateway → Enable Git Gateway**
4. **Identity → Invite users** → kendi e-postanı davet et, gelen maildeki linkten şifre belirle.

Artık: **senstesi.netlify.app/admin/** adresine git → e-posta+şifre ile giriş yap.

### Tasarım Ekleme
- Panelde **Tasarımlar → Galeri Listesi** aç.
- **+** ile yeni tasarım ekle: başlık yaz, kategori seç, resmi/GIF'i yükle.
- **Publish** → birkaç saniye içinde site otomatik güncellenir, herkes görür.
- Resim boyutu ne olursa olsun sitede **kırpılmadan, oranı korunarak** gösterilir.

---

## Notlar
- Örnek 4 tasarım eklenmiş durumda; istemezsen admin panelden silebilirsin.
- İletişim: index.html içindeki `iletisim@xentora.design` ve Discord linkini
  kendi bilgilerinle değiştir.
