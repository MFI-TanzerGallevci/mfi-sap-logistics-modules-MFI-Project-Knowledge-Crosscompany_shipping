# Şirketler Arası Sevkiyat – Kullanım Kılavuzu

**Süreç:** Üretim yerleri arası sevk emri ile sevkiyat ve mal kabul · **Sürüm:** 10.12.2026, tamamlandı

> Bu kılavuz şirketler arası sevkiyat sürecinde sahada ve ofiste çalışan kullanıcılar içindir. 1–3. bölümleri herkes okusun; sonra kendi rolünüzün bölümüne geçin.

| Rolünüz | Bölüm |
|---------|-------|
| Gönderen depo operatörü (PDA) | 4. Sevk emrine etiket okutma (`ZMM246`) |
| Sevkiyat sorumlusu | 5. Sevk emri kokpiti (`ZSD153`) |
| Alıcı plant mal kabul sorumlusu | 6. Mal girişi (`ZSD153` › Mal Girişi) |
| Key user | 7. Bakımlar (`ZSD230` ve diğerleri) |

## 1. Süreç kısaca

```mermaid
flowchart LR
  A["PDA ile<br/>etiket okutma"] --> B["Kaydet:<br/>teslimat, plaka,<br/>çekme"] --> C["Mal çıkışı"] --> D["Ambalaj<br/>(varsa)"] --> E["Fatura, gümrük,<br/>gelen teslimat"] --> F["Mal girişi<br/>(alıcı plant)"]
```

1. Gönderen depoda koli ve paletler PDA ile bir **sevk emrine** (BİM No) okutulur. Okutulan mal sevke ayrılır, başka işte kullanılamaz.
2. PDA'da **Kaydet**'e basılınca sistem teslimatı yaratır, plaka ve şoförü yazar, etiketleri teslimata çeker ve mal çıkışını yapar. Aynı iş masaüstünde `ZSD153` kokpitinden **Aktar** ile de yapılabilir.
3. Teslimatta ambalaj malzemesi varsa ambalaj miktarları onaylanır ve ambalaj ayrıca gönderilir.
4. Alıcı tarafta fatura, ithalat faturası, gümrük ve gelen teslimat tamamlanınca **Mal Girişi** yapılır.

## 2. Bilmeniz gereken kavramlar

| Kavram | Anlamı |
|--------|--------|
| BİM No (sevk emri) | Bir sevkiyatta birlikte gidecek etiketleri toplayan numara. Bir gönderen ve bir alıcı üretim yeri / depo yeri taşır. |
| Gönderen / alıcı üretim yeri (ÜY) | Malın çıktığı ve gideceği plant. Bu süreçte ikisi farklıdır. |
| Etiket | Koli veya palet etiketi. Palet okutulursa içindeki koliler birlikte gelir. |
| Blokaj | Okutulan etiket sevke ayrıldığı için blokelenir; mal çıkışı yapılınca kalkar. |
| Teslimat planı | Gönderen ve alıcı üretim yeri arasındaki anlaşma. Malzemenin planı yoksa etiket okutulamaz. |
| Karışık palet | İçinde farklı malzeme / parti olan palet. Kolileri farklı teslimat planlarına düşüyorsa okutulamaz. |
| Ambalaj | Teslimatla giden ambalaj malzemesi; ayrı belgelerle gönderilir ve alıcıda ayrıca girişi yapılır. |

## 3. Sevk emri statüleri

Kokpitte her BİM'in bir statüsü görünür. Statü belgelerin durumuna bakılarak her yenilemede yeniden hesaplanır.

| Statü | Anlamı | Sıradaki iş |
|-------|--------|-------------|
| 10 | Etiketler okutuldu | Kaydet / Aktar |
| 20 | Teslimat planı bağlandı, teslimat yok | Aktar'a tekrar basın; kırmızı ışık mesajını okuyun |
| 30 | Teslimat yaratıldı, plaka / şoför yazılmamış | Aktar'a tekrar basın |
| 50 | Plaka yazıldı, çekme tamam değil | Aktar'a tekrar basın; mesajı okuyun |
| 60 | Çekme tamam, mal çıkışı yok | Aktar'a tekrar basın |
| 70 | Mal çıkışı yapıldı | Ambalaj (varsa), irsaliye; alıcıda mal girişi |
| 80 | Mal girişi yapıldı | – |

## 4. Gönderen depo operatörü – Sevk emrine etiket okutma (`ZMM246`)

### 4.1 Giriş

PDA'da `ZMM246`'yı açın. **Gönderen ÜY**, **Alıcı ÜY**, **Gönderen Depo** ve **Alıcı Depo**'yu girip **Devam**'a basın. "Alıcı ya da gönderici üretim yeri hatalı!" mesajı gelirse girdiğiniz kodları kontrol edin.

### 4.2 Sevk emri açma

- Yeni sevkiyat için **Yeni**'ye basın; ekrana yeni bir BİM No gelir.
- Yarım kalan bir sevkiyata devam etmek için BİM No'yu okutun. Giriş ekranındaki dört değer o BİM'inkiyle aynı olmalıdır; değilse geri dönüp düzeltin.

Boşuna **Yeni**'ye basmayın; her basış yeni bir boş sevk emri açar.

### 4.3 Etiket okutma

1. Etiketi okutun. Kontrolleri geçerse "İşlem Başarıyla Gerçekleştirildi !" gelir ve etiket listeye eklenir.
2. Palet ise **palet etiketini** okutun; paletin içindeki bir koliyi tek başına okutamazsınız.
3. Yanlış okuttuğunuz etiketi listeden çıkarmak için aynı etiketi **tekrar okutun** ve onaylayın.

Etiket reddedilirse sık nedenler:

| Mesaj konusu | Ne yapmalı |
|--------------|-----------|
| Etiket bulunamadı | Etiketi doğru okuttuğunuzu kontrol edin |
| Etiket başka bir açık sevk emrinde | O sevk emrini tamamlayın ya da etiketi oradan çıkarın |
| Etiket blokajlı | Sevkiyat sorumlusuna danışın |
| Stok yetersiz / LE gönderen depoda değil | Etiketin gerçekten gönderen depoda olduğunu kontrol edin |
| Teslimat planı yok | Malzeme için gönderen → alıcı teslimat planı yok; planlamaya bildirin |
| FIFO hatası | Daha eski stok var; önce onu gönderin |
| Karışık palet | Paletin kolileri farklı planlara düşüyor; sevkiyat sorumlusuna danışın |

### 4.4 Kaydetme

Tüm etiketleri okuttuktan sonra **Kaydet**'e basın. Sistem sırasıyla:

1. Plaka / şoför / rota listesini gösterir. Satır numarasını girip seçin; listede yoksa **Yeni** ile plaka, şoför ve rotayı elle girin.
2. Gerekiyorsa **palet sayısını** sorar (0 olamaz).
3. Teslimatı yaratır, etiketleri çeker ve mal çıkışını yapar. İşlem uzun sürerse **Devam** ekranı gelir; PDA'nın zaman aşımına düşmemesi için Enter'a basın.
4. Teslimatta ambalaj varsa **ambalaj ekranı** gelir: miktarları kontrol edip **Kaydet**'e basın.
5. Son ekranda sevk emrinin belgeleri görünür: sipariş / plan, teslimat, mal çıkışı.

**Dikkat:**

- Kayıt hata verirse mesajı not edin ve sevkiyat sorumlusuna BİM No ile bildirin. Bazen işlem başarılı olduğu halde hata mesajı görünebilir; durumu kokpitte kontrol ettirin.
- Türkiye lokasyonlarında irsaliye e-İrsaliye (GİB) ile düzenlenir, basılmaz. Yurtdışı lokasyonlarda irsaliyenin kayıttan sonra PDA'dan otomatik basılması gerekir; bu şu an çalışmıyor, sevkiyat sorumlusu irsaliyeyi kokpitten basar.

### 4.5 İptal

Teslimat yaratıldıktan sonra **İptal** butonu görünür. İptal; mal çıkışını geri alır, çekmeyi kaldırır ve teslimatı siler. Lokasyonunuzda sanal depo kullanılıyorsa stok sanal depodan geri alınır. Alıcı tarafta mal girişi yapılmışsa ya da ambalaj gönderilmişse iptal edilemez.

## 5. Sevkiyat sorumlusu – Sevk emri kokpiti (`ZSD153`)

### 5.1 Ekran

`ZSD153`'ü açın, **Sevk emri** seçeneğinde kalın, **Gönderen ÜY**'yi girin; isterseniz BİM No, etiket, teslimat, tarih, alıcı ÜY ve statüyle süzün. Tarih varsayılan olarak bugün ve yarındır. Seçim ekranındaki **Alan Bakımları** butonu `ZSD230`'u açar.

Kokpit iki listeden oluşur:

- **Üst liste:** sevk emirleri; gönderen / alıcı ÜY ve depo, belgeler, plaka, statü, mesaj ikonu.
- **Alt liste:** seçili BİM'in etiketleri ve ambalaj belgeleri. Sipariş numarasına tıklayınca ME23N, teslimata tıklayınca VL03N açılır.

Butonlar üst listede **seçili ilk satıra** uygulanır. İkon kırmızıya dönerse işlem bir yerde durmuştur; ikona tıklayıp mesajları okuyun.

### 5.2 Aktar

PDA'da kaydedilemeyen ya da yarım kalan sevk emrini tamamlar. Sırayla teslimat planını bağlar, teslimatı yaratır, plaka / şoför / rotayı yazar, etiketleri çeker ve mal çıkışını yapar. Bir adımda durursa sorunu giderip **Aktar**'a tekrar basın; kaldığı yerden devam eder. Statü 70 veya 80 olan satırda çalışmaz.

### 5.3 Ambalaj Gönder

Statüsü 70 / 80 olan ve ambalajı olan satırda **Ambalaj Gönder** bir pencere açar. Miktarları kontrol edip kaydedin; ambalajın satış siparişi, teslimatı, mal çıkışı ve satın alma siparişi yaratılır.

### 5.4 İrsaliyeyi Yazdır

Teslimatın çıktı ekranını açar. Çıktı kaydı yoksa "kayıt bulunamadı" mesajı gelir; çıktı belirlemesini key user'a sorun.

### 5.5 Geri alma

Geri alma ters sırayla yapılır:

| Sıra | Buton | Ne zaman çalışmaz |
|------|-------|-------------------|
| 1 | **Mal Hareketi Ters Kayıt** | Alıcıda mal girişi yapılmışsa ya da ambalaj gönderilmişse |
| 2 | **İndirme** (çekmeyi geri alma) | Mal çıkışı duruyorsa |
| 3 | **Teslimat Belgesi Sil** | Çekme geri alınmamışsa |

Teslimat planı silinmez, yalnızca sevk emriyle bağı kopar.

### 5.6 Diğer butonlar

- **TP Bloke:** gönderen ÜY'nin teslimat planı kalemlerini listeler; seçtiklerinizi bloke eder ya da blokesini kaldırır. Seçili BİM'den bağımsızdır; doğru planı seçtiğinizden emin olun.
- **Bloke Et/Kaldır** (alt liste): seçili etiketlerin blokajını açar / kapatır.
- **Yenile:** listeyi yeniden okur.

## 6. Alıcı plant mal kabul sorumlusu – Mal girişi (`ZSD153` › Mal Girişi)

1. `ZSD153`'ü açın, **Mal girişleri** seçeneğini işaretleyin, **Alıcı ÜY**'yi girin; isterseniz BİM No ve tarihle süzün.
2. Üst listede sevk emirleri, altta solda teslimat belgeleri, sağda ambalaj belgeleri görünür.
3. Teslimat için sırasıyla fatura, ithalat faturası, gümrük ve gelen teslimat tamamlanmış olmalıdır. Fatura bu programın dışında, mal çıkışından sonra kesilir. Ambalaj için de ithalat faturası, gümrük ve gelen teslimat gerekir.
4. Satırı seçip **Mal Girişi**'ne basın. Teslimatın ve ambalajın mal girişi yapılır; her ikisi tamamsa ikon yeşil olur.

Mal girişi reddedilirse: gönderende mal çıkışı tamamlanmamış ya da gelen teslimat yaratılmamıştır.

## 7. Key user – Bakımlar

| Bakım | Ne tanımlanır | Eksik olursa |
|-------|---------------|--------------|
| `ZSD230` – Teslimat Yaratma Alan Bakımları | Gönderen ÜY için satın alma org. / grubu, sevk türü, plaka | Aktar / Kaydet başlamaz |
| Rota bakımı (`ZUBSD_V324`) | Gönderen / alıcı ÜY ve depo için plaka, şoför, rota | Kullanıcı her seferinde elle girmek zorunda kalır |
| Palet sayısı (`ZUBSD_V327`) | Gönderen ÜY + depo için palet sayısı sorusu ve FIFO kontrolü | Soru / kontrol yapılmaz |
| Sanal depo (`ZUBSD_V315`) | Gönderen ÜY + depo için sanal depo yeri | Okutulan mal sevke ayrılmaz (hata da verilmez) |
| Ambalaj depo yerleri (`ZUBSD_V309`, `ZUBSD_V311`) | Ambalajın çıkış ve giriş depo yeri | Sabit depo `9002` kullanılır |
| Teslimat değişiklik yetkisi (`ZUBSD_V328`) | BİM'e bağlı teslimatı elle değiştirebilecek kullanıcılar | VL02N'de değişiklik engellenir |

Ayrıca her malzeme için gönderen → alıcı ÜY **teslimat planı** olmalıdır.

## 8. Sık sorulan sorular

**Etiketi okutuyorum, "başka bir sevk emrinde" diyor.**
Etiket mal çıkışı yapılmamış başka bir sevk emrinde. O sevk emrini tamamlayın ya da etiketi oradan çıkarın (aynı BİM'i açıp etiketi tekrar okutun).

**PDA'da Kaydet hata verdi, ne yapmalıyım?**
BİM No'yu sevkiyat sorumlusuna verin. Kokpitte statüye bakılır ve **Aktar** ile kaldığı yerden tamamlanır.

**Plaka listesi boş geliyor.**
Bu gönderen / alıcı için rota bakımı yok. **Yeni** ile elle girin ve key user'a bakımı bildirin.

**İrsaliye çıkmadı.**
Türkiye'de irsaliye e-İrsaliye ile düzenlenir, kağıt basılmaz. Yurtdışında PDA'nın otomatik baskısı şu an çalışmıyor (bilinen hata); kokpitte **İrsaliyeyi Yazdır** kullanın.

**Ambalaj ekranı gelmedi.**
Teslimatta ambalaj malzemesi yoksa ekran gelmez. Varsa ve gelmediyse kokpitte **Ambalaj Gönder** ile yapın.

**Alıcıda Mal Girişi butonu çalışmıyor.**
Fatura, ithalat faturası, gümrük veya gelen teslimat eksik. Alt listede hangi adımın eksik olduğuna bakın.

**Sevk emrini tamamen geri almak istiyorum.**
Mal girişi yapılmamışsa PDA'da **İptal** ya da kokpitte sırasıyla ters kayıt, indirme ve teslimat silme.

## 9. Destek

- Kullanıcı tanımı, bakımlar ve yetkiler: lokasyonunuzun SAP key user'ı.
- Hata mesajı çözülemiyorsa: ekran görüntüsü, BİM No ve teslimat numarasıyla SAP SD destek ekibine kayıt açın.
- Teknik detay: [docs/01-kurgu.md](../01-kurgu.md).
