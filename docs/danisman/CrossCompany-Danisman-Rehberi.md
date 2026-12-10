# Şirketler Arası Sevkiyat – Modül Danışmanı Rehberi

**Kapsam:** Farklı üretim yerleri arası sevk emri (gönderen plant → alıcı plant) · **Kaynak sistem:** `UED` · **Sürüm:** 10.12.2026, tamamlandı

> Bu rehber SAP SD / MM modül danışmanları içindir. Sürecin uçtan uca işleyişini, her adımda çalışan programı ve işlem kodunu, bakım tablolarını, yeni lokasyonda devreye almayı ve sorun giderme yollarını anlatır. Kod düzeyindeki ayrıntılar için repodaki teknik dokümanlara (`docs/objeler/`) bakın.

## 1. Kapsam

Etiketli stok, gönderen plant'te PDA ile bir **sevk emrine** (BİM No) okutulur. Sistem gönderen → alıcı plant teslimat planına bağlı teslimatı yaratır, plaka / şoför yazar, etiketleri çeker ve mal çıkışı yapar. Teslimatta ambalaj malzemesi varsa ambalaj ayrı bir zincirle gönderilir. Alıcı plant'te fatura, ithalat faturası, gümrük ve gelen teslimattan sonra mal girişi yapılır.

- Çözüm **plant parametreli** tasarlanmıştır: bakım tabloları gönderen / alıcı plant ve depo anahtarlı. Lokasyona bağlı sabitler [8. bölümde](#8-yeni-lokasyonda-devreye-alma).
- Periyodik job yoktur; tüm adımlar kullanıcı işlemiyle ilerler.
- Aynı programlar aynı plant içinde depo → depo nakli de yapar (`ZD06` sipariş). Bu dal bu rehberin kapsamı dışındadır.

## 2. Temel kavramlar

| Kavram | Açıklama |
|--------|----------|
| BİM No / Ref. No | Sevk emri numarası (`KYTNO`, `ZUBSD_T294`). Bir gönderen plant + depo ve bir alıcı plant + depo taşır. PDA'da *Yeni* ile `ZUBMM001` / `01` aralığından alınır. |
| BİM etiketi | BİM'e okutulan her koli veya palet etiketi (`ZUBSD_T293`). |
| Etiket blokajı | `ZUBMM_T001-BLKAJ`. Okutmada konur, mal çıkışında kalkar. Blokajlı etiket başka BİM'e okutulamaz. |
| Sanal depo | `ZUBSD_T315-DIGITAL_STLOC`. Okutulan stok 311 ile buraya taşınır ve mal çıkışına kadar bekler. |
| Açık BİM | Teslimatı olmayan ya da teslimatının mal çıkışı tamamlanmamış (`WBSTK ≠ C`) BİM. |
| Teslimat planı | Gönderen → alıcı plant çizelgeleme anlaşması (`EKKO-BSTYP = L`, `RESWK` = gönderen plant). Sistem sipariş yaratmaz; her etiket malzemesi için plan kalemi olmalı. |
| Karışık (mix) palet | Farklı malzeme / partiden kolilerin bulunduğu palet. Kolileri farklı teslimat planlarına düşerse okutulamaz (`ZUBSD_CL043`). |
| Ambalaj | `NLCC` teslimatlarındaki ambalaj malzemesi. Ayrı satış siparişi, teslimat, mal çıkışı ve satın alma siparişiyle gönderilir (`ZUBSD_CL044`). |

## 3. Uçtan uca akış

```mermaid
flowchart TD
  A["ZMM246 PDA: BİM + etiket okutma<br/>311 → sanal depo, blokaj · statü 10"] --> D["PDA Kaydet / ZSD153 Aktar<br/>teslimat planı 20 → teslimat 30 → plaka 50 → çekme 60"]
  D --> H["Mal çıkışı 641 / 643 · statü 70<br/>blokaj kalkar"]
  H --> I["Fatura → ithalat faturası<br/>→ gümrük → gelen teslimat"]
  H --> P["Ambalaj zinciri (NLCC)<br/>ekran 400 / Ambalaj Gönder"]
  I --> J["ZSD153 Mal Girişi modu<br/>101 · statü 80"]
  P --> J
```

## 4. Süreç adımları

### 4.1 Okutma (`ZMM246`, `SAPLZUBSD_FG046`)

1. **Ekran 200:** gönderen / alıcı plant ve depo yerleri; `T001W` ve `T001L` kontrolü. Kullanıcı – plant yetkisi burada değil, kayıtta (`ZUBSD001`) kontrol edilir.
2. **Ekran 100:** *Yeni* ile BİM açılır ve `ENQUEUE_EZUBSD_T294` ile kilitlenir. Mevcut BİM okutulursa dört lokasyon alanı eşleşmeli (`ZUBSD153_001 024`).
3. **Etiket kontrolleri** (mesaj sınıfı `ZUBSD153_001`):

| Kontrol | Mesaj |
|---------|-------|
| Etiket `ZUBMM_T001`'de yok | `035` |
| Palet içindeki koli tek başına okutuldu / palette koli yok / tedarikçisiz palette koli toplamı ≠ palet miktarı | `049` / `059` / `048` |
| Etiket başka açık BİM'de | `031` |
| WM: LE gönderen depoda değil / quant miktarı farklı | `033` / `047` |
| MM depo: etiket hâlâ bir WM depoda | `067` |
| `MCHB-CLABS` (gönderen + sanal depo) yetersiz | `036` |
| Gönderen → alıcı plant teslimat planı yok | `037` |
| Etiket blokajlı | `034` |
| FIFO (`ZUBSD_T327-CHECK_FIFO`) | `ZUBWM 127`, `ZUBWM 009` |
| Mix palet farklı teslimat planlarına düşüyor | `ZUBSD_CL043` mesajı |

4. **Ekleme:** koli başına `BAPI_GOODSMVT_CREATE` 311 (gönderen depo → `ZUBSD_T315` sanal depo), `T293` satırı, `BLKAJ = X`. Aynı etiketi tekrar okutmak onayla çıkarır (ters 311, satır silinir, blokaj kalkar).

### 4.2 Belge zinciri (PDA *Kaydet* / `ZSD153` *Aktar*, `ZUBSD_P125`)

PDA, `PERFORM f_remote_call_rf_save IN PROGRAM zubsd_p125` ile kokpitin *Aktar* mantığını aynı oturumda çalıştırır. Zincir bir adımda durursa tekrar çalıştırıldığında kaldığı yerden devam eder.

| Adım | Program / BAPI | Sonuç |
|------|----------------|-------|
| Ön kontrol | `ZUBSD_T287` gönderen plant kaydı | Yoksa `003` |
| Rota / plaka / şoför | `ZUBSD_FG046_003`: `ZUBSD_T324` listesi (ekran 500) veya elle giriş (600) | `T294-PLATE/DRIVER/ROUTE`; seçilmezse `055` |
| Palet sayısı | `ZUBSD_FG046_004`, `ZUBSD_T327-GET_PALLET` işaretliyse | `T294-PALLET_COUNT` |
| Teslimat planı | `ZI_UBSD_CDS_017`, malzeme bazında; `ZUBSD_CL043=>CHECK_PALLET_SA_DIFF` | 20; plan yoksa `030` |
| Teslimat | `BAPI_OUTB_DELIVERY_CREATE_STO`, `SHIP_POINT` = gönderen plant; satış ölçü birimi `ZUBSD_T021` + `MVKE-VRKME`; kalem depo yeri gönderen depoya çekilir; aynı ülkede kanban | 30; `T294/T293-VBELN` |
| Plaka / şoför / rota | `ZUBSD_FG046_002` (VL02N BDC → `LIKP-ZZSIGNI` / `ZZEXTI1`), rota `BAPI_OUTB_DELIVERY_CHANGE` | 50; hata `005` |
| Çekme | `SUBMIT ZUBSD_P174` teslimat başına; kontrol `ZUBWM_T002-CEKME` | 60; hata `013` / `004` / `015` |
| Palet sayısı dağıtımı | `WS_DELIVERY_UPDATE_2` (`ANZPK`) | |
| Mal çıkışı | `WS_DELIVERY_UPDATE_2` (`WABUC`), `MSEG` 641 / 643 kontrolü; etiket lokasyonu alıcıya (`ZUBWM_CL011`), blokaj kalkar | 70; hata `020` / `021` |

PDA'da süre 240 saniyeyi aşarsa `ZUBSD_FG046_005` *Devam* ekranını (800) açar; PDA oturumunun güvenlik nedeniyle zaman aşımına düşmemesi içindir.

### 4.3 Ambalaj (PDA ekran 400 / `ZSD153` *Ambalaj Gönder*)

- Koşul: teslimat türü `NLCC`, teslimatta ambalaj malzemesi (`ZI_UBSD_CDS_025`), mal çıkışı tamam. PDA'da kayıttan sonra kendiliğinden gelir; kokpitte statü 70 / 80 satırında `ZUBSD_FG046_001` popup açar.
- Miktarlar onaylanınca `ZUBSD_T308`'e yazılır. `ZUBSD_CL044=>SAVE_PACKING`: ambalaj satış siparişi → `BAPI_OUTB_DELIVERY_CREATE_SLS` (depo `ZUBSD_T309`, yoksa `9002`) → plaka kopyası → çekme → mal çıkışı → satın alma siparişi.
- Ambalaj statüleri: 10 sipariş, 20 teslimat, 30 çekme, 40 mal çıkışı, 50 SAS, 60 mal girişi. Tamamsa `039`.

### 4.4 Mal girişi (`ZSD153` *Mal Girişi* modu, `ZUBSD_CL045`)

Alıcı plant ile açılır. Liste BİM bazında iki zinciri gösterir:

| Zincir | CDS | Adımlar |
|--------|-----|---------|
| Teslimat | `ZI_UBSD_CDS_024` | 10 mal çıkışı → 20 fatura → 30 ithalat faturası (`ZDT_T002`) → 40 gümrük (`ZDT_T004`) → 50 gelen teslimat → 60 mal girişi |
| Ambalaj | `ZI_UBSD_CDS_029` | 10 sipariş → 20 ithalat faturası → 30 gümrük → 40 gelen teslimat → 50 mal girişi |

*Mal Girişi* butonu: mal çıkışı tamam olmalı (`021`); ithalat teslimatında gelen teslimat zorunlu (`045`) ve giriş ona yapılır. `BAPI_GOODSMVT_CREATE` 101; depo teslimat planı kalem deposu, yoksa `T294-ALICI_DEPO`. Ambalaj girişi `ZUBSD_T311` deposuna (yoksa `9002`). Fatura bu programın dışında, mal çıkışından sonra kesilir; ileride programa alınması planlanıyor. `EKPO-WABWE` ve `MKPF-ZZPLKA` doğrudan güncellenir. Bu mod `T294-ZZSTATUS`'u yazmaz; 80 kokpit listesinde hesaplanır.

### 4.5 İrsaliye, geri alma, diğer butonlar (`ZSD153`)

| Buton | Ön şart | İşlem | Statü |
|-------|---------|-------|-------|
| İrsaliyeyi Yazdır | Teslimatta WE partnerli `NAST` | `SD70AV2A`; `TVARVC ZUBSD_P125_ZL30_WERKS` plant'lerinde yalnızca `ZL30` | – (`069` kayıt yok) |
| Mal Hareketi Ters Kayıt | Mal girişi yok (`028`), ambalaj başlamamış (`041`) | `WS_REVERSE_GOODS_ISSUE` (VL09), etiket lokasyonu geri, blokaj tekrar | 60 |
| İndirme | Mal çıkışı yok | `SUBMIT ZUBSD_P174` (`P_REV`) | 50 |
| Teslimat Belgesi Sil | Çekmeler geri alınmış (`018`) | `BAPI_OUTB_DELIVERY_CHANGE` (`DLV_DEL`), kanban geri; teslimat planına dokunulmaz | 20 |
| TP Bloke | – | Gönderen plant'in teslimat planı kalemlerinde `LOEKZ = S` aç / kapa (`BAPI_SAG_CHANGE`) | – |
| Bloke Et/Kaldır (alt liste) | – | Seçili etiketlerin `BLKAJ` değerini tersine çevirir | – |

PDA *İptal* ters kayıt → indirme → teslimat silme sırasını otomatik çalıştırır (`f_remote_call_rf_cancel`). Sanal depo devredeyse (`ZUBSD_T315`) stok iptalden sonra sanal depodan geri alınır.

**İrsaliye:** Türkiye lokasyonlarında GİB e-İrsaliye kullanıldığı için sistemden otomatik basılmaz. Yurtdışı lokasyonlarda iki yoldan basılmalıdır: PDA *Kaydet*'ten sonra otomatik ve *İrsaliyeyi Yazdır* ile. PDA'daki otomatik baskı şu an çalışmıyor (R2); geçici olarak buton kullanılır.

## 5. Statüler

Domain `ZUBMM_DM204`. Butonlar `T294-ZZSTATUS`'a yazar, ama kokpit statüyü **her okumada belgelerden yeniden hesaplar**; saklanan değer yalnızca butonları kısıtlar (70 / 80'de *Aktar* çalışmaz).

| Statü | Anlamı | Kokpit hesabı |
|-------|--------|---------------|
| 10 | Etiket okutuldu | Teslimat planı bağlanmamış |
| 20 | Teslimat planı bağlandı | Teslimat yok |
| 30 | Teslimat yaratıldı | Plaka ve şoför boş |
| 50 | Plaka yazıldı | `KOSTK ≠ C` |
| 60 | Çekme yapıldı | `WBSTK ≠ C` |
| 70 | Mal çıkışı | 641 / 643 belgesi var |
| 80 | Mal girişi | `ZUBSD_CL045` teslimat statüsü 60 |

40 kullanılmıyor.

## 6. Dış bileşenler

| Bileşen | Açıklama |
|---------|----------|
| `ZUBSD_P174` | Etiket bazlı çekme / indirme. Kokpit `SUBMIT` ile çağırır; sonucu ABAP belleğinden (`ZUBSD_P174_RET`) ve `ZUBWM_T002`'den okur. |
| VL02N BDC | Plaka / şoför `ZUBSD_FG046_002` ile yazılır. `ZUBSD_T328` değişiklik kontrolü BDC için bellek ID'si `ZSD153_AUTH_BYPASS` ile aşılır. |
| Dış ticaret | İthalat faturası `ZDT_T002`, gümrük beyannamesi `ZDT_T004`; bu programların dışında yaratılır. |
| `SD70AV2A` | İrsaliye çıktısı. |

## 7. Bakım tabloları ve parametreler

| Tablo | Bakım | Anahtar | İçerik | Eksik olursa |
|-------|-------|---------|--------|--------------|
| `ZUBSD_T287` | `ZSD230` › `ZUBSD_V287` | Gönderen plant | Satın alma org. / grubu, sevk türü, plaka, şoför | *Aktar* başlamaz (`003`) |
| `ZUBSD_T324` | `ZUBSD_V324` | Gönderen / alıcı plant + depo, sayaç | Plaka, şoför, rota | Kullanıcı elle girmezse durur (`055`) |
| `ZUBSD_T327` | `ZUBSD_V327` | Gönderen plant + depo | Palet sayısı sorusu, FIFO kontrolü | Soru / kontrol yapılmaz |
| `ZUBSD_T315` | `ZUBSD_V315` | Gönderen plant + depo | Sanal depo yeri | 311 sessizce atlanır (R5) |
| `ZUBSD_T309` | `ZUBSD_V309` | Gönderen plant + depo | Ambalaj çıkış depo yeri | `9002` |
| `ZUBSD_T311` | `ZUBSD_V311` | Alıcı plant + depo | Ambalaj mal girişi depo yeri | `9002` |
| `ZUBSD_T328` | `ZUBSD_V328` | Kullanıcı | BİM'e bağlı teslimatı elle değiştirme yetkisi | VL02N değişikliği engellenir (`060`) |
| `ZUBSD_T088` | Teyit edilecek | Şoför | Şoför listesi | Plant 5101'de elle şoför girilemez (`056`) |
| `ZUBSD_T021` | – | Plant + hat kodu | Satış organizasyonu | Teslimat temel ölçü birimiyle yaratılır |
| `TVARVC ZUBSD_P125_ZL30_WERKS` | STVARV | Plant listesi | İrsaliyede yalnızca `ZL30` | Teslimatın WE çıktı tipi kullanılır |

Hareket tabloları: `ZUBSD_T294` (BİM başlığı), `ZUBSD_T293` (BİM etiketleri), `ZUBSD_T308` (ambalaj miktarları). Alan listeleri: [TABLOLAR.md](../objeler/TABLOLAR.md).

## 8. Yeni lokasyonda devreye alma

**Bakım ve ayar:**

1. `ZSD230`: gönderen plant kaydı.
2. Sanal depo yerini `T001L`'de açın, `ZUBSD_T315`'e girin.
3. `ZUBSD_T324` (rota / plaka / şoför), isteğe bağlı `ZUBSD_T327`.
4. Gönderen → alıcı plant teslimat planları (her malzeme).
5. Ambalaj: `ZUBSD_T309`, `ZUBSD_T311`, ambalaj malzemesi ana verisi, `NLCC` teslimat türü.
6. Alıcı tarafta fatura / ithalat faturası / gümrük / gelen teslimat süreci.
7. Kullanıcılar: `ZUBSD001` (`WERKS`), PDA için `ZUBWM_T001`, FIFO için `LRF_WKQU`.
8. İrsaliye çıktı belirlemesi; gerekiyorsa `TVARVC ZUBSD_P125_ZL30_WERKS`.
9. Yetkiler: `ZMM246`, `ZSD153`, `ZSD230`.

**Kod değişikliği gerektirebilecek engeller:**

| # | Obje | Sorun |
|---|------|-------|
| E1 | `ZUBSD_P125` › `CREATE_DELIVERY` | `SHIP_POINT` = gönderen plant; sevk noktası kodu plant kodundan farklıysa teslimat yaratılmaz. |
| E2 | `ZUBSD_CL044`, `ZUBSD_CL045` | Ambalaj depo yeri bakım yoksa sabit `9002`. |
| E3 | `ZCL_SD_SALESORDER=>C_LFART` | Ambalaj yalnızca `NLCC` teslimat türünde. |
| E4 | `ZUBSD_FG046` ekran 600 | Plant `5101` için şoför `ZUBSD_T088`'de olmalı. |
| E5 | `ZUBSD_P125` › `set_data_for_230` | Sipariş yaratılmadığı halde `ZUBSD_T287` kaydı zorunlu. |

Ayrıntılı kontrol listesi: [kurgu 7. bölüm](../01-kurgu.md#7-yeni-lokasyonda-devreye-alma).

## 9. İşlem kodları

| İşlem kodu | Program | İşi |
|------------|---------|-----|
| `ZMM246` | `SAPLZUBSD_FG046` | PDA: BİM, etiket okutma, kaydet, iptal, ambalaj |
| `ZSD153` | `ZUBSD_P125` | Sevk emri kokpiti ve mal girişi modu |
| `ZSD230` | `SAPLZUBSD_V287` | Gönderen plant ayarı (`ZUBSD_T287`) |

## 10. Sorun giderme

Mesajlar aksi belirtilmedikçe `ZUBSD153_001` sınıfındandır.

| Belirti | Mesaj | Olası neden ve kontrol |
|---------|-------|------------------------|
| ZSD153 listesi açılmıyor | `042` / `043` / `044` | Gönderen plant boş / yok / `ZUBSD001` yetkisi yok |
| PDA ekran 200 reddediyor | TEXT-006 | Plant `T001W`'de yok ya da depo yeri o plant'te tanımlı değil |
| Mevcut BİM açılmıyor | `024` | Ekran 200'deki dört değer BİM'inkiyle aynı değil |
| Etiket okutulamıyor | `035`, `031`, `034`, `036`, `037` | Etiket yok / başka açık BİM'de / blokajlı / stok yetersiz / teslimat planı yok |
| Palet okutulamıyor | `049`, `059`, `048`, mix palet mesajı | Koli okutuldu (paleti okutun) / palet boş / miktar uyuşmuyor / koliler farklı planlara düşüyor |
| FIFO hatası | `ZUBWM 127`, `ZUBWM 009` | Daha eski stok var / kullanıcının `LRF_WKQU` kaydı yok |
| Okutma başarılı ama stok gönderen depoda | – | `ZUBSD_T315` kaydı yok (R5) |
| *Aktar* hemen duruyor | `003` | `ZSD230`'da gönderen plant kaydı yok |
| Rota seçimi gelmiyor / duruyor | `050`, `055` | `ZUBSD_T324` kaydı yok, elle de girilmedi |
| Elle şoför reddediliyor | `051`–`054`, `056` | Alan boş / rota `TVRO`'da yok / 5101'de şoför `ZUBSD_T088`'de yok |
| Teslimat yaratılmıyor | `030`, `032`, BAPI mesajları | Teslimat planı kalemi yok; sevk noktası = plant (E1); ölçü birimi |
| 30'da kalıyor | `005` | VL02N BDC yazamadı (kilit, `ZUBSD_T328`) |
| 50'de kalıyor | `013` / `004` / `015` | `ZUBSD_P174` çekemedi / etiket başka açık teslimatta |
| Mal çıkışı başarısız | `020` / `021` | Stok, dönem; kısmi başarıda statü 70 olmaz (R6) |
| PDA'da başarılı kayıt hata gibi görünüyor | `025` / `026` | R4; ZSD153'te BİM'in gerçek statüsüne bakın |
| Ambalaj ekranı gelmiyor | – | Teslimat `NLCC` değil, ambalaj malzemesi yok ya da mal çıkışı tamam değil (PDA'da mesaj gösterilmez, R13) |
| Mal Girişi reddediliyor | `021`, `045` | Mal çıkışı tamam değil / ithalat teslimatında gelen teslimat yok |
| Ters kayıt reddediliyor | `028`, `041` | Mal girişi yapılmış / ambalaj süreci başlamış |
| Teslimat silinmiyor | `018` | Önce *İndirme* |
| İrsaliye açılmıyor | `069` | Teslimatta WE partnerli `NAST` kaydı yok |
| Yurtdışında PDA kaydından sonra irsaliye çıkmıyor | – | Bilinen hata (R2); ZSD153 *İrsaliyeyi Yazdır* ile basın |

## 11. Bilinen riskler

| # | Bulgu |
|---|-------|
| R1 | `EKPO-WABWE` ve `MKPF-ZZPLKA` doğrudan `UPDATE` ile yazılıyor. |
| R2 | **Hata:** Yurtdışında PDA *Kaydet*'ten sonra irsaliye basılmalı ama basılmıyor (form FM adı boş, yanlış belge numarası); kodda `BREAK tbasaraner` var. Kod düzeltmesi gerekli; geçici çözüm *İrsaliyeyi Yazdır*. |
| R3 | PDA kaydında `DEQUEUE_ALL` BİM kilidini düşürebilir. |
| R4 | PDA *Kaydet* / *İptal* sonucu yanlış değerlendirilebilir. |
| R5 | `ZUBSD_T315` yoksa 311 sessizce atlanıyor; koli başına ayrı commit. |
| R6 | Mal çıkışında kısmi başarıda statü 70 olmuyor, blokaj kalkmıyor. |
| R7 | Mal Girişi modu `T294` statüsünü yazmıyor. |
| R8 | `ZUBSD_T287` sipariş yaratılmadığı halde zorunlu. |
| R9 | *TP Bloke* alıcı plant / BİM süzmesi olmadan listeliyor. |
| R10 | Açık BİM kontrolünde silinmiş teslimat yanlış "kapalı" sayılabilir. |
| R11 | *Yeni* her basışta boş BİM başlığı yazıyor. |
| R12 | Teslimat planı kontrolü açık miktara bakmıyor; WM FIFO yalnızca aynı parti içinde. |
| R13 | PDA'da ambalaj hazır değil hatası gösterilmiyor. |
| R14 | `WAIT UP TO 1 SECONDS` ve `SUBMIT`'ler; yüksek hacimde süre. |

Ayrıntı: [kurgu 9. bölüm](../01-kurgu.md#9-riskler-ve-bulgular).

## 12. Teknik dokümanlar

- [01-kurgu.md](../01-kurgu.md) – kurgu, statüler, engeller, riskler, teyit listesi
- [ZUBSD_P125.md](../objeler/ZUBSD_P125.md) – ZSD153 kokpiti ve mal girişi modu
- [ZUBSD_FG046.md](../objeler/ZUBSD_FG046.md) – ZMM246 PDA ekranları
- [TABLOLAR.md](../objeler/TABLOLAR.md) – tablolar
- Kullanıcı tarafı: [CrossCompany-Kullanici-Kilavuzu.md](../kullanici/CrossCompany-Kullanici-Kilavuzu.md)
