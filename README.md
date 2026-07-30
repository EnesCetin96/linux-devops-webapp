# Linux & DevOps Çalışma Kitabı — GitHub Pages Kurulumu

Bu klasördeki dosyalar artık bir "web app" (PWA — Progressive Web App). Yani:
- GitHub'a yükleyip **ücretsiz bir link** üzerinden yayınlayabilirsin.
- iPad'de Safari'den açıp **"Ana Ekrana Ekle"** dersen, gerçek bir uygulama gibi ikon olarak durur, tam ekran açılır, tarayıcı çubuğu görünmez.
- Bir kere açtıktan sonra **internet olmadan da** çalışır (service worker sayesinde dosyalar cihazına önbelleğe alınır).

## Klasördeki dosyalar
```
index.html              ← ana sayfa (çalışma kitabının kendisi)
manifest.json           ← uygulama adı, ikon, renk ayarları
sw.js                   ← çevrimdışı çalışmayı sağlayan "service worker"
icons/icon-192.png      ← uygulama ikonu (küçük)
icons/icon-512.png      ← uygulama ikonu (büyük)
icons/apple-touch-icon.png ← iOS ana ekran ikonu
```

## Adım 1 — GitHub'da repo oluştur
1. github.com'da oturum aç, sağ üstten **"New repository"**.
2. Bir isim ver, örn. `linux-devops-workbook`.
3. **Public** seç (GitHub Pages'in ücretsiz sürümü sadece public repolarda çalışır).
4. "Create repository" de.

## Adım 2 — Dosyaları yükle
En kolay yol: **tarayıcıdan sürükle-bırak**.
1. Az önce oluşturduğun repo sayfasında **"uploading an existing file"** linkine tıkla.
2. Bu klasördeki TÜM dosyaları (index.html, manifest.json, sw.js, icons/ klasörü dahil) sürükleyip bırak.
3. Alt kısımda "Commit changes" de.

*(Eğer terminalden yapmak istersen: `git init`, `git add .`, `git commit -m "ilk yükleme"`, `git remote add origin <repo-url>`, `git push -u origin main`)*

## Adım 3 — GitHub Pages'i aç
1. Repo sayfasında **Settings** sekmesine git.
2. Sol menüden **Pages**'e tıkla.
3. "Branch" kısmından **main** ve **/ (root)** seç, **Save** de.
4. Birkaç dakika bekle — sayfa şu adreste yayınlanacak:
   ```
   https://<kullanici-adin>.github.io/linux-devops-workbook/
   ```

## Adım 4 — iPad'de "uygulama" gibi kur
1. iPad'de Safari'yi aç, yukarıdaki linke git.
2. Alt/üstteki **paylaş ikonuna** (kare + ok) dokun.
3. **"Ana Ekrana Ekle" (Add to Home Screen)** seç.
4. Artık ana ekranında bir ikon var — dokunduğunda tarayıcı çubuğu olmadan, tam ekran, gerçek bir uygulama gibi açılır.

## Notlar
- İçeriği güncellemek istersen, sadece `index.html` dosyasını GitHub'da değiştirip commit etmen yeterli — Pages otomatik günceller.
- Notlar (✎ Notlarım kutuları) hâlâ sadece o oturumda tutuluyor, kalıcı değil — "Notlarımı indir" butonunu kullanmaya devam et.
- Bu tamamen ücretsizdir, App Store'a yüklemene ya da Apple Developer hesabına gerek yoktur.
