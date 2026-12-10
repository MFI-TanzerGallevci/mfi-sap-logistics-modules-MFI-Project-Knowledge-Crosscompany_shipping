# Şirketler Arası Sevkiyat – Kurgu

> Durum: **Tamamlandı** (10.12.2026). Kaynak: `UED_500_11000_EN`, aktif versiyon, 2026-12-10 tarihinde okundu. Süreç adımları ve kurallar koddan çıkarıldı; kaynak sunum yok. İşlem kodu – program eşlemesi ve kapsam kullanıcıyla teyit edildi. Teyit edilecek noktalar en altta.

## 1. Kapsam

Etiketli stoğun bir üretim yerinden (gönderen plant) başka bir üretim yerine (alıcı plant) **sevk emri** (BİM No) ile gönderilmesi. Akış kısaca:

1. Gönderen depoda koli / palet etiketleri PDA ile (`ZMM246`) okutulur ve bir BİM'de toplanır. Okutulan stok sanal depoya taşınır ve etiket blokelenir.
2. PDA'da *Kaydet* ya da masaüstünde `ZSD153` *Aktar* ile belge zinciri yaratılır: gönderen → alıcı plant teslimat planına bağlı teslimat, plaka / şoför / rota, çekme, mal çıkışı.
3. Teslimatta ambalaj malzemesi varsa ambalaj ayrı bir sipariş / teslimat zinciriyle gönderilir.
4. Alıcı tarafta fatura, ithalat faturası, gümrük ve gelen teslimat adımlarından sonra mal girişi `ZSD153` *Mal Girişi* modundan yapılır; ambalajın mal girişi de burada.

- Çözüm **plant parametreli**: bakım tabloları gönderen / alıcı plant ve depo anahtarlı. Lokasyona bağlı sabitler [8. bölümde](#8-tüm-lokasyonlar-için-engeller).
- **Kapsam dışı:** Aynı programlar gönderen ve alıcı plant aynıyken depo → depo nakli de yapar (`ZD06` sipariş, otomatik 101 mal girişi). Bu dal kullanıcı kararıyla bu bilgi tabanında anlatılmaz; kod ayrıntısı [ZUBSD_P125 7. bölüm](objeler/ZUBSD_P125.md#7-akış-aynı-plant-ve-şirketler-arası)'de.

## 2. İşlem kodları ve objeler

| İşlem kodu / araç | Program / obje | İşi | Doküman |
|-------------------|----------------|-----|---------|
| `ZMM246` (PDA) | `SAPLZUBSD_FG046` | Sevk emri RF: BİM açma, etiket okutma, kaydet, iptal, ambalaj | [ZUBSD_FG046](objeler/ZUBSD_FG046.md) |
| `ZSD153` | `ZUBSD_P125` | Sevk emri kokpiti (*Shipment Order Creation Program*): belge zinciri, geri alma, irsaliye, ambalaj, mal girişi modu | [ZUBSD_P125](objeler/ZUBSD_P125.md) |
| `ZSD230` | `SAPLZUBSD_V287` (bakım view'ı `ZUBSD_V287`) | *Delivery Creation Maintenance*: gönderen plant ayarı. `ZSD153` seçim ekranındaki *Alan Bakımları* butonu da açar. | [TABLOLAR](objeler/TABLOLAR.md#4-zubsd_t287--gönderen-plant-ayarı) |
| – | `ZUBSD_P174` | Etiket bazlı çekme ve indirme (`SUBMIT` ile) | Bu repoda ayrı doküman yok |
| İrsaliye | `SD70AV2A` | Teslimat çıktısı | [ZUBSD_P125](objeler/ZUBSD_P125.md#32-diğer-butonlar) |
| – | `ZUBSD_CL043`, `ZUBSD_CL044`, `ZUBSD_CL045`, `ZUBSD_CL046` | Mix palet / sanal depo / kanban; ambalaj; mal girişi statüsü; teslimat değişiklik yetkisi | Okunanlar obje dokümanlarında |
| – | `ZUBSD_P125_UPDATE` | Tek seferlik veri düzeltme programı | [ZUBSD_P125](objeler/ZUBSD_P125.md#10-zubsd_p125_update) |

İşlem kodu – program eşlemesi kullanıcı tarafından teyit edildi: `ZMM246` → `SAPLZUBSD_FG046`, `ZSD153` → `ZUBSD_P125`, `ZSD230` → `SAPLZUBSD_V287`. `ZMM246`'nın SE93 kısa metni (*Elterminali Etiket Çıktı Programı*) işleviyle uyuşmuyor; yalnızca metin farkıdır.

Bağlantı: `ZMM246` kayıt ve iptalde `ZUBSD_P125`'i ayrı çalıştırmaz; `PERFORM … IN PROGRAM zubsd_p125` ile aynı oturumda kokpitin *Aktar* / geri alma mantığını çağırır. Ters yönde `ZSD153`, `ZUBSD_FG046`'nın FM'lerini (plaka-rota seçimi, palet sayısı, plaka yazma, ambalaj) popup olarak kullanır.

## 3. Temel kavramlar

| Kavram | Anlamı | Tutulduğu yer |
|--------|--------|---------------|
| BİM No / Ref. No | Sevk emri numarası (`KYTNO`). Bir gönderen plant + depo ve bir alıcı plant + depo taşır. | `ZUBSD_T294` |
| BİM etiketi | BİM'e okutulan her koli veya palet etiketi. | `ZUBSD_T293` |
| Etiket blokajı | Okutulan etiket `BLKAJ = X` ile blokelenir; mal çıkışından sonra kalkar. Blokajlı etiket başka BİM'e okutulamaz. | `ZUBMM_T001-BLKAJ` |
| Sanal depo | Okutulan stoğun mal çıkışına kadar beklediği depo yeri. | `ZUBSD_T315-DIGITAL_STLOC` |
| Açık BİM | Teslimatı olmayan ya da teslimatı mal çıkışı tamamlanmamış BİM. Açık BİM'deki etiket başka BİM'e okutulamaz. | Hesaplanır |
| Teslimat planı (SAS) | Gönderen → alıcı plant arasındaki mevcut çizelgeleme anlaşması (`EKKO-BSTYP = L`). Her etiket malzemesi için olmalı; sistem sipariş yaratmaz. | `ZI_UBSD_CDS_017`, `T294-EBELN` |
| Karışık (mix) palet | Farklı malzeme / parti kolileri taşıyan palet. Kolileri farklı teslimat planlarına düşerse okutulamaz. | `ZUBSD_CL043` |
| Ambalaj | `NLCC` teslimatlarındaki ambalaj malzemesi; ayrı satış siparişi, teslimat ve satın alma siparişiyle gönderilir. | `ZUBSD_T308`, `ZUBSD_CL044` |

## 4. Süreç adımları

### 4.1 Ana veri ve bakımlar

| Bakım | Tablo | Gerekli mi |
|-------|-------|-----------|
| Gönderen plant ayarı (satın alma org. / grubu, sevk türü, plaka) | `ZUBSD_T287` (`ZSD230`) | Her gönderen plant için zorunlu (R8) |
| Rota, plaka, şoför | `ZUBSD_T324` | Zorunlu değil ama kayıt yoksa kullanıcı elle girmeli |
| Palet sayısı sorusu ve FIFO kontrolü | `ZUBSD_T327` | İsteğe bağlı |
| Sanal depo | `ZUBSD_T315` | Fiilen zorunlu; yoksa stok taşınmaz (R5) |
| Ambalaj depo yerleri | `ZUBSD_T309` (çıkış), `ZUBSD_T311` (giriş) | Yoksa `9002` |
| Teslimat değişiklik yetkisi | `ZUBSD_T328` | BİM'e bağlı teslimatı elle değiştirecek kullanıcılar |
| Teslimat planları | Standart (ME31L) | Gönderen → alıcı plant, her malzeme için |
| Sevk noktası = gönderen plant kodu | Standart ana veri | Bkz. [8. bölüm](#8-tüm-lokasyonlar-için-engeller) |

### 4.2 Lokasyon ve BİM – PDA ekran 200 / 100

Kullanıcı gönderen ve alıcı plant ile depo yerlerini girer (`T001W` / `T001L` kontrolü). *Yeni* ile BİM açılır ya da mevcut BİM No okutulur; mevcut BİM'in dört lokasyon değeri girilenlerle aynı olmalı (`ZUBSD153_001 024`). *Yeni* her basışta numara tüketir ve boş başlık yazar (R11).

### 4.3 Etiket okutma – PDA ekran 100

Kontroller ([ZUBSD_FG046 5. bölüm](objeler/ZUBSD_FG046.md#5-ekran-100--bim-no-ve-etiket-okutma)): etiket var, palet içindeki koli tek başına okutulamaz, etiket başka açık BİM'de değil, stok gönderen depoda (WM'de quant, MM'de `MCHB`) ve yeterli, gönderen → alıcı plant teslimat planı var, etiket blokajlı değil, FIFO (`T327-CHECK_FIFO`), mix palet teslimat planı ayrışması.

Geçen etiket için koli başına 311 ile gönderen depo → sanal depo taşıması, `T293` satırı ve blokaj. Aynı etiket tekrar okutulursa onayla çıkarılır: ters 311, satır silinir, blokaj kalkar.

### 4.4 Belge zinciri – PDA *Kaydet* / ZSD153 *Aktar*

Adımlar sırayla çalışır, hata olan adımda durur ve sonraki denemede kaldığı yerden devam eder ([ZUBSD_P125 3.1](objeler/ZUBSD_P125.md#31-aktar-redlv--create_docs-_004-6)):

1. Gönderen plant için `ZUBSD_T287` kaydı aranır.
2. Rota / plaka / şoför seçimi (`ZUBSD_T324`, PDA ekran 500 / 600), gerekiyorsa palet sayısı (ekran 700).
3. Her etiket malzemesi için gönderen → alıcı plant teslimat planı kalemi bulunur; sipariş yaratılmaz. Mix palet farklı planlara bölünüyorsa durur. → statü 20
4. `BAPI_OUTB_DELIVERY_CREATE_STO` ile teslimat, sevk noktası = gönderen plant; iki plant aynı ülkedeyse kanban güncellenir. → 30
5. Plaka / şoför VL02N BDC ile, rota BAPI ile teslimata yazılır. → 50
6. Etiketler `ZUBSD_P174` ile teslimata çekilir. → 60
7. Palet sayısı teslimatlara dağıtılır, mal çıkışı (641 / 643) yapılır, etiket lokasyonu alıcıya çevrilir ve blokaj kalkar. → 70

PDA'da işlem 240 saniyeyi aşarsa *Devam* ekranı (800) çıkar: PDA oturumunun güvenlik nedeniyle zaman aşımına düşmemesi için (kullanıcı teyidi). PDA kaydı sonunda mal girişi adımı da çağrılır ama farklı plant için atlanır.

### 4.5 Ambalaj – PDA ekran 400 / ZSD153 *Ambalaj Gönder*

`NLCC` teslimatlarında, teslimatta ambalaj malzemesi varsa ve mal çıkışı tamamsa. PDA'da kayıttan sonra ekran 400 kendiliğinden gelir; ZSD153'te statü 70 / 80 satırda *Ambalaj Gönder* popup açar. Kullanıcı miktarları onaylar (`ZUBSD_T308`); sonra ambalaj satış siparişi, teslimat (depo `T309`, yoksa `9002`), plaka kopyası, çekme, mal çıkışı ve satın alma siparişi yaratılır. Ayrıntı: [ZUBSD_FG046 7. bölüm](objeler/ZUBSD_FG046.md#7-ambalaj-süreci-ekran-400).

### 4.6 Mal girişi – ZSD153 *Mal Girişi* modu

Alıcı plant ile açılır (`P_GDRCP`). Her BİM için iki zincir izlenir ([ZUBSD_P125 4–5](objeler/ZUBSD_P125.md#4-mod-2--mal-girişi-p_gdrcp-lcl_controller_gdrcp)):

| Zincir | Adımlar |
|--------|---------|
| Teslimat | 10 mal çıkışı → 20 fatura → 30 ithalat faturası → 40 gümrük → 50 gelen teslimat → 60 mal girişi |
| Ambalaj | 10 sipariş → 20 ithalat faturası → 30 gümrük → 40 gelen teslimat → 50 mal girişi |

*Mal Girişi* butonu `BAPI_GOODSMVT_CREATE` 101 yapar: depo teslimat planı kalemindeki depo, yoksa `T294-ALICI_DEPO`; ithalat teslimatında gelen teslimat zorunlu ve giriş ona yapılır. Ambalaj girişi `ZUBSD_T311` deposuna (yoksa `9002`). Bu mod `T294` statüsünü yazmaz; 80 listede hesaplanır (R7). `EKPO-WABWE` ve `MKPF-ZZPLKA` standart tablolara doğrudan yazılır (R1).

Fatura, ithalat faturası ve gümrük adımları bu programların dışında yapılır (`ZDT_T002` / `ZDT_T004`, dış ticaret çözümü). Fatura mal çıkışından sonra ayrıca kesilir; faturanın ileride bu programa alınması planlanıyor (kullanıcı bilgisi).

### 4.7 İrsaliye

- **Türkiye lokasyonları:** irsaliye GİB e-İrsaliye ile düzenlendiği için sistemden otomatik basılmaz.
- **Yurtdışı lokasyonları:** irsaliye iki yoldan basılmalı (kullanıcı teyidi): PDA *Kaydet*'ten sonra otomatik ve ZSD153 *İrsaliyeyi Yazdır* ile. Butonda teslimatın NAST kaydıyla `SD70AV2A` açılır; `TVARVC ZUBSD_P125_ZL30_WERKS`'teki plant'lerde `ZL30`.
- **Hata:** PDA kaydından sonraki otomatik baskı fiilen çalışmıyor (R2). Yurtdışında irsaliye şu an yalnızca ZSD153 butonuyla basılabiliyor; kod düzeltmesi gerekiyor.

### 4.8 Geri alma

Sıra: mal çıkışı ters kaydı (VL09; mal girişi veya ambalaj başlamışsa reddedilir) → indirme (`ZUBSD_P174` ters) → teslimat silme. Teslimat planına dokunulmaz. Sanal depo devredeyse (`ZUBSD_T315` kaydı var) iptalden sonra stok sanal depodan geri alınır (kullanıcı teyidi). PDA *İptal* bu sırayı otomatik çalıştırır; ZSD153'te ayrı butonlar. Statüler geriye doğru 60 → 50 → 20 olur.

## 5. Statüler

`ZUBSD_T294-ZZSTATUS` (domain `ZUBMM_DM204`). Tabloda saklanan değer butonları kısıtlar; ekranda görünen statü her okumada belgelerden yeniden hesaplanır.

| Statü | Anlamı | Liste hesabı |
|-------|--------|--------------|
| 10 | Etiket okutuldu | Teslimat planı bağlanmamış |
| 20 | Teslimat planı bağlandı | Teslimat yok |
| 30 | Teslimat yaratıldı | Plaka ve şoför boş |
| 50 | Plaka yazıldı | Çekme tamam değil (`KOSTK ≠ C`) |
| 60 | Çekme yapıldı | Mal çıkışı tamam değil (`WBSTK ≠ C`) |
| 70 | Mal çıkışı | 641 / 643 belgesi var |
| 80 | Mal girişi | `ZUBSD_CL045` teslimat statüsü 60 |

40 kullanılmıyor. Mal girişi ve ambalaj zincirleri için [4.6](#46-mal-girişi--zsd153-mal-girişi-modu).

## 6. Job'lar ve dış sistemler

- Arka plan job'ı görülmedi.
- RFC, IDoc veya web servisi yok.
- Standart BAPI'ler ve VL02N BDC (plaka / şoför). Çekme ve indirme `SUBMIT ZUBSD_P174`, irsaliye `SUBMIT SD70AV2A`.
- İthalat faturası ve gümrük beyannamesi `ZDT_T002` / `ZDT_T004` üzerinden okunur (dış ticaret çözümü; bu repoda dokümante edilmedi).

## 7. Yeni lokasyonda devreye alma

1. `ZSD230`: gönderen plant için `ZUBSD_T287` kaydı.
2. Gönderen plant + depo için `ZUBSD_T315` sanal depo kaydı ve sanal depo yerinin `T001L`'de açılması.
3. Rota / plaka / şoför (`ZUBSD_T324`); gerekiyorsa `ZUBSD_T327` (palet sayısı, FIFO).
4. Gönderen → alıcı plant teslimat planları (her malzeme).
5. Ambalaj: `ZUBSD_T309` (gönderen), `ZUBSD_T311` (alıcı); ambalaj malzemesi ana verisi.
6. Gönderen plant koduyla aynı kodlu sevk noktası.
7. Alıcı tarafta fatura / ithalat faturası / gümrük / gelen teslimat süreci (dış ticaret çözümü).
8. Kullanıcılar: `ZUBSD001` (`WERKS`) yetkisi, PDA kullanıcısı için `ZUBWM_T001` ve FIFO kullanılıyorsa `LRF_WKQU`.
9. İrsaliye: NAST çıktı tipi; `ZL30` kullanılacaksa plant'in `TVARVC ZUBSD_P125_ZL30_WERKS`'e eklenmesi.

## 8. Tüm lokasyonlar için engeller

| Sabit | Yer | Etki |
|-------|-----|------|
| Sevk noktası = gönderen plant kodu | `ZUBSD_P125_004` ~673 | Her plant için aynı kodlu sevk noktası gerekir |
| Ambalaj depo yeri `9002` | `ZUBSD_CL044`, `ZUBSD_CL045` | Bakım yoksa sabit depo |
| Teslimat türü `NLCC` | `ZCL_SD_SALESORDER=>C_LFART` | Ambalaj yalnızca bu tür için |
| Plant `5101` | `LZUBSD_FG046PAI` | Elle girilen şoför `ZUBSD_T088`'de olmalı |
| Plant `7801`, çıktı tipleri | `LZUBSD_FG046CLI` | Ölü kod (R2) |
| Parti belirleme `ZUB001`, 311 / 323 | `LZUBSD_FG046CLI` 120–153 | MM depoda FIFO |

Aynı plant dalındaki sabitler (`ZD06`, satıcı = plant numarası) kapsam dışıdır.

## 9. Riskler ve bulgular

| No | Bulgu | Kaynak |
|----|-------|--------|
| R1 | `EKPO-WABWE` ve `MKPF-ZZPLKA` standart tablolara doğrudan `UPDATE`. | [P125 B1](objeler/ZUBSD_P125.md#11-bulgular) |
| R2 | **Hata (teyitli):** Yurtdışında PDA *Kaydet*'ten sonra irsaliye otomatik basılmalı, ama baskı kodu çalışmıyor: form FM adı hiç doldurulmuyor, `PRINT_FORM`'a teslimat yerine `I_EBELN` geçiliyor; ayrıca kullanıcıya özel `BREAK tbasaraner` var. Geçici çözüm ZSD153 *İrsaliyeyi Yazdır*. Türkiye'de e-İrsaliye nedeniyle etkisiz. İster `SPEC-4`, geliştirici devir paketi: [handoff](../handoff/2026-12-10-pda-irsaliye-baskisi.md). | [FG046 B1](objeler/ZUBSD_FG046.md#11-bulgular-ve-riskler) |
| R3 | PDA kaydı sırasında `ZUBSD_FG046_002` `DEQUEUE_ALL` çağırıyor; BİM kilidi düşebilir. | FG046 B2 |
| R4 | PDA *Kaydet* / *İptal* sonucu anlamsız `SY-SUBRC` ile değerlendiriliyor; başarı hata gibi görünebilir ya da tersi. | FG046 B3 |
| R5 | `ZUBSD_T315` kaydı yoksa 311 sessizce atlanıyor; koli başına ayrı commit, karışık palette yarım taşıma kalabilir. | FG046 B4, B5 |
| R6 | Mal çıkışında kısmi başarıda statü 70'e çıkmıyor, blokaj kalkmıyor. | P125 B5 |
| R7 | Mal Girişi modu `T294` statüsünü yazmıyor. | P125 B7 |
| R8 | Şirketler arası akışta sipariş yaratılmadığı halde `ZUBSD_T287` zorunlu. | P125 B3 |
| R9 | *TP Bloke* gönderen plant'in tüm teslimat planlarını listeliyor; alıcı / BİM süzmesi yok. | P125 B4 |
| R10 | Açık BİM kontrolünde silinmiş teslimat önceki satırın değeriyle kapalı sayılabilir. | FG046 B6 |
| R11 | *Yeni* her basışta boş BİM başlığı yazıyor. | FG046 B11 |
| R12 | Teslimat planı kontrolü açık miktara bakmıyor; WM FIFO yalnızca aynı parti içinde. | FG046 B8, B9 |
| R13 | PDA'da ambalaj hazır değil hatası gösterilmiyor; ambalaj sessizce atlanabilir. | FG046 B12 |
| R14 | Çok sayıda `WAIT UP TO 1 SECONDS` ve `SUBMIT`; yüksek hacimde süre. | P125 B10 |

## 10. Teyit edilecekler ve inceleme durumu

### Teyit edilecekler

| No | Konu |
|----|------|
| T1 | Domain metinleri: `ZUBMM_DM204`, `ZUBSD_DM069/070/071`. |
| T2 | Diğer bakım view'larının işlem kodları (`V309`, `V311`, `V315`, `V324`, `V327`, `V328`) ve `ZUBSD_T088` bakımı. |

Teyit edildi (2026-12-10, kullanıcı):

- `ZSD230` → `SAPLZUBSD_V287`, `ZSD153` → `ZUBSD_P125`, `ZMM246` → `SAPLZUBSD_FG046`; kapsam yalnızca şirketler arası akış.
- İrsaliye: Türkiye'de GİB e-İrsaliye nedeniyle otomatik basılmıyor; yurtdışında hem PDA kaydından sonra otomatik hem ZSD153 butonuyla basılmalı (PDA tarafı R2 nedeniyle çalışmıyor). Türkiye ölçütü: gönderen plant ülke kodu `TR` (`T001W-LAND1`). R2 düzeltmesi geliştiriciye devredildi: ister `SPEC-4` (talep eden Sufi Yıldız), öncelik yüksek, istenen tarih 14.12.2026.
- Ekran 800 / 240 sn: PDA'da güvenlik ve zaman aşımı önlemi.
- Fatura sonradan kesiliyor; programa alınması planlanıyor.
- İptal: sanal depo devredeyse stok iptalden sonra sanal depodan geri alınıyor.
- Karışık palet teslimat planı ayrışması okutmayı engellemeli; koddaki davranış doğru, "sadece uyarı" yorumu yanıltıcı.

### İnceleme durumu

| Obje | Durum |
|------|-------|
| `ZUBSD_P125` (ana program, `_001`–`_004`, `_CLD*`, `_CLI01`), `ZUBSD_P125_UPDATE`, `ZUBSD_CL045` | Tam okundu |
| `ZUBSD_FG046` (tüm include'lar ve FM'ler), `ZUBSD_CL044` | Tam okundu |
| Tablolar `T293`, `T294`, `T287`, `T309`, `T311`, `T315`, `T324`, `T327`, `T308`, `T088`, `T328` | SE11 yapısı okundu |
| `ZUBSD_CL043`, `ZUBSD_CL046`, `ZUBWM_CL005`, `ZUBWM_CL011`, `ZUBSD_P174`, CDS `ZI_UBSD_CDS_017/021/024/025/027/029/032_OPT` | Okunmadı |
| `ZUBSD_P125_TOP/_SEL/_CLS/_FRM/_MOD` | Programa bağlı değil (başka programdan kopya) |
| Dynpro yerleşimleri, GUI status | ADT'den okunamadı |
