[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | 🇹🇷 Türkçe

# Glysolid LoRa Node 📡

El kremi kutusunun içine yapılmış, küçük, ucuz ve **üst üste dizilebilen** bir LoRa düğümü. **MeshCore**, **Meshtastic**, **LoRa Italia** ve **Heltec WiFi LoRa 32 V3** ile (veya kutuya sığan aynı boyuttaki benzer kartlarla) uyumlu tüm yazılımlarla kullanabileceğin bir mini vericidir.

![Harici antenli bitmiş düğüm](images/01-finished-node.jpg)

## Özellikler

- Ucuz, sağlam ve kolay bulunan bir kutu (el kremi kutusu)
- **SMA panel konektörü** ile harici anten
- Pil yuvalı **18650 Li-ion pil** ile çalışır
- Kutunun yan tarafında **sürgülü açma/kapama anahtarı**
- Kutular **üst üste dizilebilir**: birden fazla düğüm yapıp üst üste koyabilirsin
- 3D yazıcı gerekmez, birkaç basit alet yeterlidir

## Uyumlu yazılımlar

Heltec V3 (veya benzer kartlar) üzerinde çalışan her şey, örneğin:

- [Meshtastic](https://meshtastic.org)
- MeshCore
- LoRa Italia

Yazılımı yüklemek için her projenin resmi talimatlarını izle.

## Malzeme listesi

| Parça | Adet | Notlar |
|---|---|---|
| El kremi kutusu (Glysolid "Crema Mani Classica") | 1 | Boş ve temiz |
| Heltec WiFi LoRa 32 V3 (veya aynı boyutta benzer kart) | 1 | Bölgene uygun sürümü kullan (Avrupa'da 868 MHz) |
| 18650 Li-ion pil | 1 | Güvenilir markadan, tercihen **korumalı** pil |
| Kablolu tekli 18650 pil yuvası | 1 | |
| Sürgülü anahtar (küçük, 3 uçlu) | 1 | |
| SMA panel konektörü | 1 | Anten tipine uygun olmalı (SMA / RP-SMA) |
| u.FL (IPEX) → SMA pigtail kablo | 1 | Kartı SMA konektörüne bağlar |
| SMA konektörlü LoRa anteni | 1 | Kartla aynı frekans bandında |
| Bağlantı kablosu, lehim, ısıyla büzüşen makaron | | |
| Sıcak silikon veya çift taraflı bant | | Pil yuvasını ve kartı sabitlemek için |

## Aletler

- Havya ve lehim
- Kablo kesici / soyucu
- Kademeli matkap ucu **veya** delikleri eritmek için havya ucu (aşağıya bak)
- Multimetre (şiddetle tavsiye edilir)
- Bulaşık deterjanı, izopropil alkol, kağıt havlu
- Koruyucu gözlük, eldiven, havalandırma (vantilatör / açık pencere)

## ⚠️ Önce güvenlik

- **Anten takılı değilken asla yayın yapma.** Radyo zarar görebilir. Antenı güç vermeden *önce* tak.
- Herhangi bir şey bağlamadan önce **pil kutuplarını multimetre ile kontrol et.** Kablolar ve pil yuvalarında renkler veya konektörler bazen ters olabilir.
- 18650 piller kısa devre, delinme veya aşırı şarj durumunda tehlikeli olabilir. Kaliteli pil kullan, şarjda başıboş bırakma ve + ile − kablolarının birbirine değmesine asla izin verme.
- Erimiş plastik duman çıkarır: **açık havada veya çok iyi havalandırılan bir yerde** çalış, dumanı solumaktan kaçın ve koruyucu gözlük tak.
- Havya ve erimiş plastik yanıklara neden olur. Havyayı her zaman standında tut.
- Yerel telsiz düzenlemelerine uy (frekans, güç sınırları, yazılımdaki bölge ayarı).

## Yapım adımları

### 1. Kutuyu temizle

1. Kalan kremi kaşık veya kağıt havluyla çıkar.
2. Kutuyu ve kapağı sıcak su ve bulaşık deterjanıyla yıka.
3. Yağlı tabakayı gidermek için içini biraz izopropil alkolle sil (önce küçük bir yerde dene).
4. İçine herhangi bir elektronik parça koymadan önce **tamamen kurula.**

### 2. Delikleri aç

Kutunun yan duvarında iki delik gerekir: biri **SMA konektörü**, diğeri **anahtar** için. Önce kendi parçalarını ölç: SMA panel konektörü genellikle yaklaşık 6,5 mm'lik bir delik ister (diş çapını kontrol et), anahtar ise küçük dikdörtgen bir yuva ister.

**Seçenek A: matkap**
- Yeri işaretle, önce küçük bir kılavuz delik aç, sonra kademeli uç kullan.
- Düşük hızda çalış ve kutuyu sıkıca tut, çünkü plastik çatlayabilir.
- Çapakları bıçak veya zımpara ile temizle.

**Seçenek B: havya ucuyla deliği eritmek** (bu projede kullanılan yöntem)
- Kirlenmesine aldırmadığın bir havya ucu kullan, orta sıcaklıkta.
- Yavaşça bastır ve plastiğin erimesine izin ver, deliği genişletmek için döndür.
- Bunu **açık havada veya çok iyi havalandırılan bir yerde** yap, gözlük tak ve oturmayı denemeden önce plastiğin soğumasını bekle.
- Sonra kenarları bıçakla temizle.

### 3. SMA konektörünü tak

1. SMA panel konektörünü delikten içeriden dışarıya geçir.
2. Rondelayı ekle ve somunu dışarıdan sık.
3. u.FL pigtail'i karta ancak en son bağla (u.FL konektörü hassastır, çekme).
4. Kabloyu düzenli bir şekilde yerleştir ve konektöre yük binmemesi için bir damla sıcak silikonla sabitle.

![Kutunun içindeki SMA panel konektörü](images/04-sma-bulkhead-connector.jpg)

### 4. Pil yuvasını yerleştir

1. 18650 pil yuvasını sıcak silikon veya çift taraflı bantla kutunun içine sabitle.
2. Kart ve kablolar için yer bırak.
3. Pili henüz **takma.**

### 5. Anahtarı bağla

Anahtar, pilin **artı (+)** kablosuna seri bağlanır; böylece karta giden gücü keser.

1. Pil yuvasının artı kablosunu ikiye kes.
2. Bir ucu sürgülü anahtarın **orta ucuna**, diğer ucu **yan uçlardan birine** lehimle. Üçüncü uç boşta kalır.
3. Lehim noktalarını ısıyla büzüşen makaron veya yalıtım bandıyla koru.
4. Multimetreyle devrenin doğru şekilde açılıp kapandığını kontrol et.
5. Anahtarı yuvasına sabitle (sıcak silikon).

![Kabloları lehimlenmiş sürgülü anahtar](images/05-switch-soldering.jpg)

> **Not:** Anahtar pili tamamen devreden çıkardığı için, anahtar OFF konumundayken pil **şarj olmaz.** USB-C ile şarj ederken ON konumuna getir.

### 6. Kartı bağla

1. Pilin **eksi (−)** ucunu kartın GND / pil − ucuna, anahtardan gelen kabloyu ise kartın pil + ucuna bağla. Kartın pil konektörünü kullan veya doğru pedlere dikkatlice lehimle.
2. u.FL pigtail'i kartın anten konektörüne tak.
3. Anteni SMA konektörüne vidala.
4. Kartı az miktarda sıcak silikon veya çift taraflı bantla sabitle.

![Düğümün içi: kart, pil yuvası ve kablolama](images/03-inside-wiring-closeup.jpg)

### 7. Test et ve kapat

1. Pili tak ve anahtarı ON konumuna getir: ekran yanmalı.
2. Yanmazsa hemen kapat ve kutupları ile lehimleri kontrol et.
3. Kutuyu kapatmadan **önce** yazılımı yükle (aşağıya bak).
4. Kapağı kapat.

![Monte edilmiş düğüm, genel görünüm](images/02-assembled-overview.jpg)

## Yazılım

1. Kartı USB-C kablosuyla bilgisayara bağla (anahtar ON, anten takılı).
2. Tercih ettiğin yazılımı (Meshtastic, MeshCore, LoRa Italia...) resmi kılavuzunu izleyerek yükle.
3. Doğru **bölgeyi** ayarla (örneğin Avrupa'da EU_868).

## Üst üste dizilebilir

Kutular üst üste konabilir; böylece birden fazla düğüm yapıp (örneğin her amaç veya frekans için bir tane) kompakt bir yığın halinde tutabilirsin.

## Sık karşılaşılan sorunlar

| Sorun | Olası neden |
|---|---|
| Kart açılmıyor | Ters kutup, kötü lehim, boş pil, anahtar OFF |
| Pil şarj olmuyor | Anahtar OFF konumunda (pili devreden çıkarır) |
| Zayıf menzil | Yanlış anten bandı, gevşek SMA/u.FL konektörü, metale yakın anten |
| Kart ısınıyor veya kötü kokuyor | Pili hemen çıkar ve kısa devre olup olmadığını kontrol et |

## Katkıda bulunma

İyileştirmeler, çeviriler ve kendi yaptığın düğümlerin fotoğrafları memnuniyetle karşılanır: bir **Issue** veya **Pull request** aç.

## Lisans

Bu çalışma (belgeler, fotoğraflar ve talimatlar) **Creative Commons Atıf-AynıLisansla Paylaş 4.0 (CC BY-SA 4.0)** lisansı ile yayımlanmıştır. Bkz. [LICENSE](LICENSE).

## Uyarı

Bu bağımsız bir hobi projesidir. Glysolid ilgili sahibinin ticari markasıdır ve bu proje onunla bağlantılı değildir, onun tarafından onaylanmamıştır. Kendi sorumluluğunda yap ve kullan.

Yazar: [ADIN / GITHUB KULLANICI ADIN]
