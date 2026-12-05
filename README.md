# Denizli Durak

Denizli'de otobüsle nasıl gidileceğini bulmak için kişisel sayfa. Google ve Apple Haritalar'daki gibi Nereden / Nereye kutuları, kayıtlı yerler ve canlı rota bağlantısı.

- Adres: https://alterosberkay.github.io/durak/
- Yayın: GitHub Pages, `main` dalının kökünden; her gönderimde kendiliğinden güncellenir.
- Neden GitHub Pages: Cloudflare Pages'in `pages.dev` alan adı Türkiye'de bazı internet sağlayıcılarında erişime kapalı (TFF kararı, Kasım 2025). Eski adres durak-x75k6tm.pages.dev bu yüzden mobil veride açılmıyordu.

## Yazıları değiştirmek (kod bilmeden)

Ekrandaki yazılar (başlık, imza satırı, Kayıtlı yerler başlığı, açılış penceresinin tamamı, en alttaki açıklama) `metinler.txt` dosyasından gelir.

1. https://github.com/alterosberkay/durak/edit/main/metinler.txt adresini aç (GitHub'a giriş yapmış olmalısın).
2. Değiştirmek istediğin satırda iki noktadan sonraki yazıyı düzenle. Anahtarlara dokunma.
3. Sağ üstte **Commit changes…** → tekrar **Commit changes**.
4. 1-2 dakika sonra site güncellenir (telefonda sayfayı kapatıp aç).

`*eğik*`, `**kalın**`, `[[piksel yazı]]` (Minecraft tarzı Monocraft yazı tipi; `monocraft.woff2`, SIL OFL 1.1, lisansı `monocraft-LICENSE.txt`) yazılabilir. Bir yazıyı alt alta birkaç satır yapmak için devam satırları anahtarın hemen altına, araya boş satır koymadan yazılır (boş satır yazıyı bitirir). Bir satır boş bırakılırsa sitedeki eski yazı görünür.

## Nasıl çalışır

- **Tanıtım penceresi:** İlk açılışta "Nasıl kullanılır?" penceresi çıkar (sağ üstte ✕ veya "Anladım, başlayalım" ile kapanır, bir daha kendiliğinden açılmaz). Başlıktaki **?** düğmesi pencereyi tekrar açar.

- **Rotayı göster (CANLI):** Denizli Büyükşehir'in resmî planlayıcısını (ulasim.denizli.bel.tr/nasil-giderim) seçilen başlangıç, varış ve saatle açar. Oradaki «Canlı» süreler belediyenin araç takibinden gelir. Hazır yerler planlayıcıya yer adıyla gönderilir; böylece planlayıcı aramayı kendiliğinden başlatır. "Hasan Tekin Ada Lisesi" hazır yeri durak koduyla gönderilir: Nereden'deyse 1665 (şehir merkezi, Forum, Otogar yönü), Nereye'deyse 1666 (Üniversite yönü, eve dönüşte inilen taraf). Okulun kendisini hedef vermek planlayıcıyı uzak duraklara yürüttüğü için bırakıldı. Diğer uç da koordinatsa (Konumum, haritadan nokta) planlayıcıda "Güzergah Bul"a basmak gerekir. İki uç da koordinat olursa (Konumum + konumla kaydedilmiş favori) planlayıcıda “Güzergah Bul”a basmak gerekir.
- **Google Haritalar / Apple Haritalar:** Aynı rotayı toplu taşıma modunda bu uygulamalarda açar (yedek; Denizli verileri zayıf olabilir).
- **Yer arama:** Kutulara 3 harf yazınca Denizli içindeki yerler (kafe, durak, hastane, cadde…) OpenStreetMap verisinden, Photon (komoot) servisiyle aranır; ücretsiz ve anahtarsızdır, yalnızca yazılan metin bu servise gider. Seçilen yer favorilere eklenebilir ve son aramalarda tutulur. Bulunamazsa yazılan metin olduğu gibi belediye planlayıcısına gönderilebilir.
- **Listeden seç:** Kutuya dokununca kategoriler çıkar: Mahalleler (Pamukkale 61, Merkezefendi 50; Vikipedi listesi, sitede gömülü), Hastane ve sağlık, Üniversite ve okul, Kamu kurumları, AVM ve çarşı, Ulaşım, Park ve gezi, Kafe ve restoran, Otel ve yurt. Kategori listeleri ilk açılışta OpenStreetMap/Nominatim'den çekilir (kategori başına birkaç saniye, sorgular arası 1 sn), sonra 30 gün telefonda saklanır. Liste, kutuya yazılanla süzülür. Kategori başına sorgu başına en fazla 50 sonuç geldiği için listeler her yeri kapsamaz; olmayan yer için yazarak arama kullanılır.
- **Daha akıllı arama:** Yazılan metnin tamamı bulunamazsa kelimeler tek tek aranır; diğer kelimeleri adresinde geçen sonuçlar öne alınır, "Yakın eşleşme" diye işaretlenir (ör. "çamlık mackbear" → MackBear Cofee Co, Kınıklı).
- **Haritadan seç:** Kutu açılınca Konumum'un altındaki seçenek. Leaflet + OpenStreetMap haritasında dokunulan nokta hedef/başlangıç olur, adı Photon ile bulunur ("… yakını"). Belediye planlayıcısı en yakın durağı ve yürüme yolunu kendisi hesaplar. Nokta favorilere kaydedilebilir. Konumum + haritadan nokta seçilirse iki uç da koordinat olduğu için planlayıcıda "Güzergah Bul"a basmak gerekir.
- **Toplu taşıma haritası:** Hazır rotalarda (ev ↔ Forum, Otogar, Nüfus) önerilen otobüsün yolculuğu haritada çizilir: durağa yürüme (kesikli, OSRM yaya), otobüsün bindiğin duraktan indiğin durağa yolu (sarı; duraklar arası en kısa yol, yani yaklaşık), inince yürüme. Altında bölüm süreleri, toplam süre ve "bu otobüse yetişmek için şu saatte yola çık" yazar. OpenStreetMap'te Denizli hatlarından yalnız 110 girili olduğu ve canlı veri olmadığı için otobüs yolu tarifeden ve durak konumlarından çıkarılır; canlı durum yine belediye planlayıcısında.
- **Yürüyüş ve Araba:** Rota kartının üstünde Toplu taşıma / Yürüyüş / Araba sekmeleri (seçim telefonda hatırlanır). Yürüyüş ve arabada rota bu sitede hesaplanır: OSRM (routing.openstreetmap.de, `routed-foot` / `routed-car`), harita Leaflet + OpenStreetMap. Kartta rota çizgisi, süre ve mesafe; araba süresi trafiksiz tahmindir. **Başlat** butonları Apple Haritalar'ı (dirflg=w/d) ve Google Haritalar'ı (dir_action=navigate) yol tarifi modunda açar. Yazılan ama haritada yeri seçilmemiş uçlar için konum Photon ile bulunur. Hasan Tekin Ada için çıkışta 1665, varışta 1666 durağının konumu kullanılır.
- **Zaman:** Şimdi, Kalkış saati veya Varış saati. Saat yalnızca belediye planlayıcısına iletilir; Google/Apple bağlantıları saat almıyor.
- **Kayıtlı yerler:** 4 hazır yer (Hasan Tekin Ada Lisesi durağı, Forum Çamlık, Otogar, Pamukkale Nüfus Müdürlüğü) + kullanıcının isim verdiği favoriler. Favoriler, son aramalar ve son "Nereden" seçimi telefonun tarayıcısında (localStorage) tutulur.
- **Favorileri paylaş / Kod ile ekle:** "Kayıtlı yerlerimi başka telefona gönder" bir bağlantı üretir (`#fav=…`). iPhone'da ana ekrana eklenen site Safari'den ayrı bir hafıza kullandığı için bağlantıyı Safari'de açmak yerleri ana ekran uygulamasına eklemez; bağlantı uygulamanın içinde, Kayıtlı yerler altındaki **Kod ile ekle** kutusuna yapıştırılır. Safari'de açılırsa yine "Ekle" sorusu çıkar (Safari'deki kopyaya ekler).
- **Sitede durak ve otobüs bilgisi (canlı değil):** Hazır yerler arasındaki 6 rotada (Hasan Tekin Ada ↔ Forum Çamlık / Otogar / Nüfus Müdürlüğü) sonuç sitenin içinde gösterilir: hat numarası, otobüsün alın yazısı, hangi duraktan ve hangi taraftan binileceği, nerede inileceği, tarifeye göre sıradaki otobüs ve sonraki geçişler. Kalkış/Varış saati seçilirse saatler ona göre hesaplanır. Hafta içi ve hafta sonu (cumartesi/pazar) tarifeleri ayrı; bayram tarifeleri dahil değil. "Durağa yürü" bağlantıları Google veya Apple Haritalar'ı yürüme modunda binilecek durağa açar. Son sefere 90 dakikadan az kalınca "Son otobüse az kaldı" uyarısı çıkar, son sefer listede işaretlenir. "Konumum" bir hazır yere 350 m'den yakınsa o yer sayılır. Bu rotalarda belediye bağlantısı "Canlı durumu kontrol et" olarak ikinci planda kalır.
- **İnternetsiz çalışma:** `sw.js` (service worker) sayfayı ve yazı tiplerini telefonda saklar. İnternet yokken site açılır, hazır rotalar ve saatler çalışır; canlı rota, yer arama ve kategori listeleri (ilk kez açılanlar) internet ister. Sayfa önce ağdan güncel sürümü dener.
- **Görünüm:** Başlıkta Alteros logosu (`alteros-logo.png`, Alteros Link'in `web/static/alteros-512.png` dosyasından 96 px). "Nereye gideceğini seç" butonu ile Kayıtlı yerler arasında sayfayla birlikte kayan, silik renkli "2026 || designed by alteros" satırı.
- **Ana ekran ikonu:** `apple-touch-icon.png` (180 px, iPhone), `icon-192.png` / `icon-512.png` ve `manifest.json` (Android ve diğerleri). Alteros piksel logosu (yazı + kâğıt uçak), beyaz zeminde ortalanmış. iPhone ikonu ana ekrana eklenirken bir kez alır; ikon değişirse ana ekrandan silip yeniden eklemek gerekir.
- **Diğer hatlar:** Site içi kart her zaman en hızlı (en erken gelen) seçeneği gösterir; hat seçme düğmesi yoktur. Forum Çamlık ↔ Hasan Tekin Ada rotalarında sitede saati olmayan hatlar kapalı bir "Başka otobüsler de var" bölümünde listelenir (Forum'dan dönüş: 340, 120, 300, 110; gidiş: 110, 300, 450): alın yazısı, durak, nerede inileceği ve durağa yürüme bağlantısı. Saatleri canlı planlayıcıda görülür.
- **Tema:** Sağ üstte Otomatik / Açık / Koyu seçimi; tercih telefonda saklanır.

## Sınırlar

- Belediye veri paylaşımı yapmıyor (Aralık 2026'da soruldu, olumsuz yanıt). Sayfa belediyenin veri servisine istek atmaz; canlı veri yalnızca resmî planlayıcı açıldığında görülür.
- Serbest yazılan yerleri belediye planlayıcısı kendi listesindeki en yakın eşleşmeye çevirir; açılınca başlangıç ve varışı kontrol et.

## Durum

- [x] Nereden / Nereye, yer değiştirme, Konumum, zaman seçimi
- [x] Kayıtlı yerler: ekle, yeniden adlandır, sil, başka telefona gönder
- [x] Pastel sarı tema, Otomatik / Açık / Koyu seçimi
- [x] Hazır rotalarda site içi durak, hat ve tarife bilgisi
- [x] Denizli içi yer arama (OpenStreetMap / Photon)
- [x] Kategorili "Listeden seç" menüsü (mahalleler + 8 kategori)
- [x] İlk açılışta tanıtım penceresi, ? ile tekrar açılır
- [x] Durağa yürüme bağlantıları
- [x] Hafta sonu tarifeleri (180, 150; 190 için sıklık)
- [x] İnternetsiz çalışma
- [x] Son otobüs uyarısı
- [x] Kartta diğer hatlar listesi (kapalı bölüm); hat seçme düğmeleri kullanıcı isteğiyle kaldırıldı
- [x] Haritadan seç, kelime kelime arama
- [x] Hazır rotalar için toplu taşıma haritası
- [x] Yürüyüş ve araba modu, Başlat (Apple / Google yol tarifi)
- [ ] 340, 120, 300, 110, 450 için site içi saatler
- [ ] Yeni hazır rotalar (kullanıcıdan bilgi bekleniyor)

## Tarife kaynağı

ulasim.denizli.bel.tr/hat/180, /hat/150, /hat/190 sayfalarındaki kalkış saatleri, Aralık 2026. Durak geçiş saatleri kalkış saatine sabit süre eklenerek hesaplanır. Tarifeler birkaç ayda bir kontrol edilmeli.
- [ ] Belediye planlayıcısını site içinde açmak: denendi, iframe içinde rota dolmuyor; yapılmadı
- [ ] Kalkış öncesi bildirim / hatırlatma (fikir)
