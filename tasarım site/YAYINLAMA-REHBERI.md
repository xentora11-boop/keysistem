# Xentora Design — GitHub'a Ekleme + Sadece Sana Özel Admin Girişi

Bu rehberi baştan sona sırayla takip et. Yaklaşık 10 dakika sürer.

═══════════════════════════════════════════════════════
## BÖLÜM 1 — Siteyi GitHub'a Yükleme (GitHub Desktop ile)
═══════════════════════════════════════════════════════

Bilgisayarında GitHub Desktop kurulu. Onu kullanacağız (kod bilmeye gerek yok).

1. **GitHub Desktop**'ı aç. (Yoksa: https://desktop.github.com → indir, GitHub
   hesabınla giriş yap.)

2. Üst menü: **File → Add local repository**
   - "Choose..." de ve şu klasörü seç:
     `C:\Users\taskin\Desktop\tasarım site`
   - "Add repository" de.
   (Klasörü zaten git deposu yaptım, sorunsuz eklenecek.)

3. Sol altta değişiklikleri göreceksin. Alt kısımdaki kutuya
   **"ilk sürüm"** yaz, mavi **"Commit to main"** butonuna bas.

4. Üstte **"Publish repository"** butonu çıkacak, ona bas.
   - Name: `xentora-design` (istediğin adı verebilirsin)
   - **"Keep this code private"** kutusunu İSTERSEN işaretle (özel repo).
   - **"Publish repository"** de.

✅ Artık siten GitHub'da. 

═══════════════════════════════════════════════════════
## BÖLÜM 2 — Netlify'da Yayınlama
═══════════════════════════════════════════════════════

1. https://app.netlify.com → giriş yap (GitHub hesabınla girebilirsin).

2. **"Add new site" → "Import an existing project"**

3. **"Deploy with GitHub"** de → GitHub'a izin ver → `xentora-design`
   reposunu seç.

4. Ayar ekranında:
   - Branch: **main**
   - Build command: **BOŞ bırak**
   - Publish directory: **.** (sadece nokta)
   - **"Deploy"** butonuna bas.

✅ 1 dakika içinde siten yayında olur. Adres şuna benzer:
   `https://xentora-design-xxxx.netlify.app`
   (Bu adresi "Site configuration → Change site name" ile değiştirebilirsin.)

═══════════════════════════════════════════════════════
## BÖLÜM 3 — Admin Girişi: SADECE SEN Girebilesin
═══════════════════════════════════════════════════════

Netlify panelinde, sitenin sayfasındayken:

1. Üst menü: **Site configuration** (veya "Settings")

2. Sol menüden **Identity** → **"Enable Identity"** butonuna bas.

3. **Registration** bölümünü bul → **"Edit settings"** →
   **"Invite only"** seç → Save.
   ⚠️ BU ÖNEMLİ: Bu sayede senden başka kimse kayıt olamaz/giremez.

4. Aynı Identity sayfasında aşağı in → **Services → Git Gateway** →
   **"Enable Git Gateway"** bas.
   (Bu, panelden yüklediğin resimlerin GitHub'a kaydolmasını sağlar.)

5. Yukarı çık → **"Invite users"** butonuna bas →
   **kendi e-posta adresini** yaz → gönder.

6. E-postana bir davet maili gelir → içindeki linke tıkla →
   **kendi ŞİFRENİ belirle.**

   → İşte senin giriş bilgin:
      Kullanıcı adı = e-posta adresin
      Şifre        = az önce belirlediğin şifre
   → Başka HİÇ KİMSE giremez.

═══════════════════════════════════════════════════════
## BÖLÜM 4 — Tasarım Ekleme (günlük kullanım)
═══════════════════════════════════════════════════════

1. Tarayıcıda: **senin-siten.netlify.app/admin/**
2. E-posta + şifrenle giriş yap.
3. **Tasarımlar → Galeri Listesi** → **"+"** ile yeni tasarım ekle:
   - Başlık yaz
   - Kategori seç (Afiş / Logo / Banner / Gif / Diğer)
   - Resmi/GIF'i yükle
4. Sağ üstten **"Publish"** de.
5. ~30 saniye sonra site otomatik güncellenir. Herkes görür.
   Resim boyutu ne olursa olsun kırpılmadan, oranı korunarak gösterilir.

═══════════════════════════════════════════════════════
## İLERİDE Tasarım Değişikliği Yapınca
═══════════════════════════════════════════════════════
Sitenin kod/tasarımında değişiklik olursa: GitHub Desktop'ı aç →
Commit et → "Push origin" → Netlify otomatik günceller.
(Admin panelden eklediğin resimler için bunu yapmana gerek YOK, o otomatik.)
