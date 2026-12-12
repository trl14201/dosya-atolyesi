# Dosya Atölyesi

Tarayıcıda çalışan PDF ve fotoğraf araçları. Dosyalar hiçbir sunucuya yüklenmez; tüm işlem bilgisayarındaki tarayıcıda yapılır.

## Araçlar

**PDF araçları (`pdf.html`)**
- Birden fazla PDF'i birleştirme (fotoğraflar da sayfa olarak eklenebilir)
- Sayfaları sürükleyerek sıralama, silme, 90° döndürme
- Kenar kırpma (yüzde ile ya da önizlemede alan çizerek)
- Bölme: her sayfa ayrı, her N sayfada bir, ya da `1-3, 4-6, 9` gibi aralıklar
- Sayfaları PNG/JPG görsele çevirme (72 / 150 / 300 DPI)
- Geri alma (Ctrl+Z)

**Fotoğraf araçları (`foto.html`)**
- Kırpma (serbest veya 1:1, 4:3, 16:9 vb. oranlarla)
- Döndürme, yatay/dikey aynalama
- Parlaklık, kontrast, doygunluk, siyah-beyaz, sepya, bulanıklık
- Boyutlandırma: yüzde, en fazla (sığdır), tam ölçü
- JPG / PNG / WebP dönüştürme ve kalite ayarı, çıktı boyutu önizlemesi
- Birden çok fotoğrafı toplu işleyip ZIP olarak indirme

## Bilgisayarında çalıştırma

`index.html` dosyasına çift tıkla. Tarayıcıda açılır, başka kurulum gerekmez.

İnternet gerekmez. Kullanılan kütüphaneler (pdf-lib 1.17.1, PDF.js 3.11.174, JSZip 3.10.1) `lib` klasöründe hazır durur. `lib` klasörünü sayfaların yanından ayırma.

## GitHub Pages ile yayınlama

1. GitHub'da yeni bir depo oluştur, bu klasördeki dosyaları içine yükle.
2. Depoda **Settings → Pages** bölümüne git.
3. **Source** olarak `Deploy from a branch`, dal olarak `main` ve klasör olarak `/ (root)` seç.
4. Birkaç dakika sonra araçlar `https://<kullanıcı-adın>.github.io/<depo-adı>/` adresinde açılır.

GitHub Pages'te de işlem senin tarayıcında yapılır; dosyaların GitHub'a gönderilmez.
