# B11 Market

Manavgat / Antalya'da bulunan **B11 Market** için hazırlanmış, kategori ve ürün
yönetimi yapılabilen basit bir market sitesi + yönetici (admin) paneli.

📍 Sorgun Blv. No:7, Manavgat / Antalya
📞 +90 532 222 99 95

## Özellikler

- Kategori ve ürün listeleme, sepete ekleme, demo sipariş akışı
- Yönetici panelinden:
  - Kategori ekleme / düzenleme / silme
  - **Kategori ve ürün görselini istediğin zaman değiştirme** (dosya yükle, otomatik sıkıştırılır)
  - Ürün ekleme / düzenleme / silme (fiyat, stok, birim)
  - Gelen siparişleri görme ve durumunu güncelleme (Yeni / Hazırlanıyor / Tamamlandı)
  - Mağaza bilgilerini (isim, telefon, adres) düzenleme

## Nasıl çalıştırılır

Tek bir `index.html` dosyasından oluşur, herhangi bir kuruluma gerek yoktur.

- **Yerelde denemek için:** `index.html` dosyasını çift tıklayıp tarayıcıda açman yeterli.
- **GitHub Pages ile yayınlamak için:**
  1. Bu depoyu GitHub'a yükle.
  2. Repo ayarlarından **Settings → Pages** yolunu izle.
  3. Branch olarak `main`, klasör olarak `/ (root)` seç, kaydet.
  4. Birkaç dakika sonra siten `https://kullanici-adi.github.io/repo-adi/` adresinde yayında olur.

## Yönetici paneline giriş

Site altbilgisindeki **"Yönetici Girişi"** butonuna tıkla.

- Kullanıcı adı: `b11admin`
- Şifre: `B11market2026!`

> Bu bilgileri `index.html` içindeki `ADMIN_USER` ve `ADMIN_PASS`
> değişkenlerinden değiştirebilirsin (dosyada "ADMIN_USER" diye arat).
> Bu koruma basit bir arayüz kilididir, gerçek bir sunucu güvenliği değildir —
> siteyi herkese açık paylaşmadan önce bu şifreyi mutlaka değiştir.

## Önemli sınırlama: veri nerede saklanıyor?

Bu sürüm, veriyi (kategoriler, ürünler, siparişler) tarayıcının
**localStorage**'ında saklar. Yani:

- Admin panelinden yaptığın değişiklikler, **işlemi yaptığın cihaz/tarayıcıda** saklanır.
- Başka bir cihazdan veya başka bir tarayıcıdan siteye girenler bu değişiklikleri
  otomatik olarak görmez (statik bir GitHub Pages sitesinde gerçek bir veritabanı
  olmadığı için).

Gerçek bir markette tüm müşterilerin aynı kataloğu görmesi için ileride ücretsiz
bir bulut veritabanı (ör. **Firebase Firestore** + **Firebase Storage**) eklememiz
gerekecek. İstersen bir sonraki adımda bunu birlikte ekleyebiliriz — sadece
depolama katmanını değiştirmek yeterli, arayüzün geri kalanı aynı kalır.

## Dosya yapısı

```
.
├── index.html   → Tüm site + admin panel burada (tek dosya)
└── README.md
```
