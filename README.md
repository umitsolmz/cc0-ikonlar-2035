# CC0 + Simple Icons — Çevrimdışı İkon Kütüphanesi

**3.686 ikonluk** (**206 CC0** + **3.480 marka ikonu**) ve **14 dil** destekli, tamamen tek HTML dosyası (`index.html`) içinde çalışan, responsive ve çevrimdışı ikon kütüphanesi.

Harici `.css`, `.stil.css` veya `.js` dosyası içermez; tüm SVG verileri, çeviriler, stiller ve JavaScript kodları `index.html` içine gömülüdür.

# Önizleme
<img src="https://raw.githubusercontent.com/umitsolmz/cc0-ikonlar/refs/heads/main/assets/demo.gif" alt="img" class="responsive">

## Özellikler

- **Tek Dosya & Çevrimdışı Çalışma:** `index.html` dosyasını herhangi bir tarayıcıda açarak internet bağlantısı olmadan kullanabilirsiniz.
- **3.686 İkon:**
  - **206 CC0 ikonu** — 14 dilde yerelleştirilmiş ad, anlam, kategori ve etiketler.
  - **3.480 marka ikonu** — `simple-icons v16.42.0` koleksiyonu ve resmi marka renkleri.
- **Responsive Tasarım:** Mobil (dar ekranlar dahil), tablet ve masaüstü ekran boyutlarına otomatik uyum sağlar.
- **Yararlanılan Kaynaklar Popup Kutusu:** Kaynak, lisans ve çevrimdışı yapı bilgileri erişilebilir bir modal pencere içinde sunulur (üst buton, alt bağlantı, `×` / **Kapat** butonu, arka plana tıklama ve `Esc` tuşu desteği).
- **Hızlı Arama ve Filtreleme:** Anlık arama, sekme geçişi (*Tümü / CC0 / Marka*), kategori filtresi ve 14 dil desteği (Arapça, Urduca ve Peştuca için RTL dahil).
- **Kopyalama ve İndirme:** İkon detay penceresinden SVG kodu, shortcode (CC0 için), ikon adı kopyalama ve `.svg` dosyası indirme.

## Yerelde Kullanım

1. Bu depoyu indirin veya klonlayın.
2. `index.html` dosyasını çift tıklayarak tarayıcınızda açın.

Ekstra kurulum, paket yöneticisi veya yerel sunucu gerekmez.

## GitHub’a Yükleme ve GitHub Pages ile Yayınlama

### Web Arayüzü ile
1. GitHub’da yeni bir depo (repository) oluşturun.
2. Bu klasördeki tüm dosyaları (`.github/` klasörü ve `.nojekyll` dahil) depoya yükleyin.
3. Depo ayarlarından **Settings → Pages** bölümüne gidin.
4. **Source** olarak **Deploy from a branch** seçip `main` dalını (`/(root)`) kaydedin (veya **GitHub Actions** seçeneğini kullanarak `.github/workflows/pages.yml` iş akışıyla otomatik yayınlayın).

### Git Komut Satırı ile
```bash
git init
git add .
git commit -m "İlk sürüm: tek dosya çevrimdışı ikon kütüphanesi"
git branch -M main
git remote add origin https://github.com/KULLANICI_ADINIZ/DEPO_ADINIZ.git
git push -u origin main
```

## Dosya Yapısı

```text
.
├── .github/
│   └── workflows/
│       └── pages.yml   # GitHub Pages otomatik dağıtım iş akışı
├── .gitignore          # Git tarafından yoksayılacak dosyalar
├── .nojekyll           # GitHub Pages Jekyll işleme devre dışı
├── CHANGELOG.md        # Sürüm notları
├── CONTRIBUTING.md     # Katkı kuralları
├── LICENSE             # CC0 1.0 Universal lisansı
├── README.md           # Proje açıklaması ve kullanım kılavuzu
└── index.html          # Tek dosya çevrimdışı uygulama (CSS + JS + SVG verileri)
```

## Yararlanılan Kaynaklar ve Lisans

| Kaynak | İçerik | Lisans |
| --- | --- | --- |
| [CC0 Icons (jonh.eu)](https://cc0-icons.jonh.eu/) | 206 ikon + 14 dilde ad, anlam ve etiket | CC0 1.0 (atıf gerekmez) |
| [simple-icons v16.42.0](https://github.com/simple-icons/simple-icons) | 3.480 marka ikonu (SVG + renk kodu) | CC0-1.0 |

> **Ticari Marka Notu:** SVG dosyaları CC0-1.0 lisanslı olsa da marka adları ve logoları sahiplerinin marka/ticari marka hakları ile korunuyor olabilir; sorumlu şekilde kullanın.

## Teknik Not

`index.html` yaklaşık **5.3 MB** boyutundadır. GitHub’ın web yükleme (25 MB) ve Git dosya (100 MB) sınırlarının altındadır; ancak büyük tek satırlık JSON veri blokları nedeniyle tarayıcı içi GitHub kod editöründe düzenleme yavaş olabilir. Değişiklikleri yerelde yapıp `git push` ile göndermeniz önerilir.
