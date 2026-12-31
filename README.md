# Bugün Ne Pişirsem?

Türkçe, mobil uyumlu ve çevrimdışı açılabilen bir PWA. Harici paket veya derleme adımı gerektirmez.

## Dosyalar

- `index.html`: Uygulama, 200 yemek seçeneği, menü öneri motoru ve tarif kaynak seçimi.
- `manifest.json`: Ana ekrana ekleme ayarları.
- `sw.js`: Uygulama dosyalarını çevrimdışı önbelleğe alır.
- `icon.svg`, PNG dosyaları: Uygulama simgeleri.

## Malzemeler

Malzeme listesi gruplara ayrılmıştır ve arama kutusuyla daraltılabilir. `Tümünü Seç` bütün yerleşik ve özel malzemeleri seçer; `Seçimleri Temizle` tüm seçimleri tek dokunuşta kaldırır. Kullanıcı yeni malzeme de ekleyebilir.

## Yemek kataloğu

Uygulamanın öneri havuzunda toplam 200 yemek seçeneği bulunur: 28 çorba, 46 ana yemek, 27 salata, 33 pilav/makarna, 33 meze ve 33 tatlı. Bunların 50 tanesinde ölçülü malzeme listesi ve adım adım çevrimdışı tarif vardır. Genişletme için eklenen diğer 150 yemek de menü önerilerine, malzeme eşleştirmesine ve istek filtrelerine katılır; bunlar için henüz uygulama içinde tarif metni veya doğrulanmış doğrudan tarif bağlantısı olmayabilir.

## Tarif kaynakları

Her yemek kartındaki `Tarif Seç` düğmesi bir kaynak seçme penceresi açar. Bilinen doğrudan tarif sayfaları önce Yemek.com altında listelenir. Nefis Yemek Tarifleri alternatifleri ikinci grupta gösterilir. Örneğin Sebzeli Tavuk Sote için Yemek.com'daki birden fazla tarif ve kullanıcının sağladığı iki Nefis Yemek Tarifleri sayfası listelenir.

Doğrudan tarif adresi henüz eklenmemiş yemeklerde uygulama önce Yemek.com'daki yemek adına göre aramayı, ardından Nefis Yemek Tarifleri aramasını açar. Kaynak sitelerin sayfa metinleri uygulamaya kopyalanmaz; seçilen tarif kendi sitesinde açılır. İnternet yoksa yalnızca ölçülü tarifi uygulamaya kayıtlı olan 50 yemekte yerleşik tarif gösterilebilir; diğer yemekler için internet bağlantısı gerekir.

**Teknik sınır:** Bu proje yalnızca tarayıcıda çalışan statik bir PWA'dır. Yemek.com ve Nefis Yemek Tarifleri arama sonuçlarını arka planda otomatik okuyup doğrulayamaz; siteler arası istekler ve erişim kontrolleri buna izin vermeyebilir. Bu nedenle bilinen tarif bağlantıları uygulamada listelenir, diğerlerinde ilgili sitenin arama sonuçları açılır. Bütün yeni tarifleri otomatik tarayıp kendi içinde indekslemek için ayrıca bir sunucu/veri sağlayıcı entegrasyonu gerekir.

## Öneri davranışı

Öneri geçmişi veya tekrar engelleme kuralı yoktur. Aynı yemek iki menüde arka arkaya, aynı gün içinde veya sonraki günlerde yeniden önerilebilir.

## "Bunu Sevmiyorum" davranışı

Bu düğme kalıcı kara liste oluşturmaz. Yemeği yalnızca açık olan menüden çıkarır ve mümkünse yerine yeni bir öneri ekler. Yeni bir menü oluşturulduğunda bu geçici gizleme sıfırlanır; yemek yeniden önerilebilir.

## Bilgisayarda çalıştırma

`index.html` dosyasına çift tıklayarak uygulamayı açabilirsiniz. PWA önbelleği ve Service Worker için klasörü yerel HTTP sunucusuyla açın. Python kuruluysa proje klasöründe şu komutu çalıştırın:

```bash
py -m http.server 8000
```

Ardından `http://localhost:8000` adresini açın.

## Ücretsiz yayınlama (GitHub Pages)

1. GitHub'da yeni bir depo oluşturun.
2. Bu klasördeki dosyaları deponun ana dizinine yükleyin.
3. Depoda **Settings → Pages** bölümünü açın.
4. **Deploy from a branch**, `main` ve `/(root)` seçeneklerini belirleyip kaydedin.
5. GitHub Pages'in verdiği HTTPS adresini iPhone Safari'de açın.

## iPhone'a kurma

Safari'de yayın adresini açın → Paylaş → Ana Ekrana Ekle → Ekle.

## Veri ve gizlilik

Malzeme tercihleri, kategori sayıları, özel malzemeler, mevcut açık menü ve ayarlar `localStorage` içinde o cihazın tarayıcısında tutulur. Öneri geçmişi saklanmaz ve eski sürümden kalmış geçmiş kaydı ilk açılışta silinir. Veriler başka cihaza otomatik taşınmaz. Eski sürümdeki kalıcı kara liste bilgisi de yeni sürüm açıldığında temizlenir.

İsteğe bağlı canlı yapay zekâ ayarı, kullanıcının girdiği API anahtarını o cihazın tarayıcı hafızasında saklar. Anahtarın paylaşılan cihazlarda kullanılmaması önerilir.


## Öneri motoru güncellemesi (v6)

- Malzeme eşleşmesi puanı dengelendi; tüm malzemeler seçiliyken aynı birkaç yemek sürekli öne çıkmaz.
- Öneriler ağırlıklı rastgele sıralanır: seçilen malzeme ve isteklerle uyum korunurken eşit/yakın puanlı yemekler çeşitlenir.
- **Başka Öner** mevcut ekrandaki yemekleri önce aday havuzundan çıkarır. Yeterli alternatif yoksa eksik kalan sayı eski menüden tamamlanabilir.
- Önceki günleri veya kalıcı öneri geçmişini kontrol eden bir tekrar kuralı eklenmedi.
- Art arda **Başka Öner** tıklamalarında son birkaç menüde gösterilen yemekler geçici oturum belleğinde kısa süreliğine geriye alınır; bu liste sayfa kapatılınca kaybolur ve günler arasında tekrar kuralı oluşturmaz.

## Son mobil görünüm düzeltmesi

Menü kategorilerinin kartları artık ekran genişliğine göre otomatik sütun sayısı kullanır. iPhone gibi dar ekranlarda her kategori tam genişlikte görünür; ad, eksi düğmesi, sayı ve artı düğmesi üst üste binmez. Service Worker önbellek sürümü de `v2` olarak güncellendi.


## v8 – Menü kategori düğmeleri

- Telefon ekranlarında yemek türü sayaçları tek sütunda gösterilir; +/− düğmeleri etiket alanından ayrı ve sabit genişliktedir.
- Sayaç düğmeleri en az 40×40 px dokunma alanına sahiptir.
- Tabletlerde iki, geniş masaüstü ekranlarda üç sütun kullanılır.
- Service Worker önbelleği `bugun-ne-pisirsem-v8` olarak yenilendi.

Güncelleme için GitHub deposundaki `index.html` ve `sw.js` dosyalarını birlikte değiştirin. iPhone'da siteyi Safari'de yenileyin; gerekirse açık PWA'yı tamamen kapatıp tekrar açın.
