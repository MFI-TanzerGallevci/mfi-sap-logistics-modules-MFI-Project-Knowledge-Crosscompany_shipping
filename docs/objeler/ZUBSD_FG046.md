# ZUBSD_FG046 – Sevk emri yaratma RF ekranları (PDA)

> Durum: **Tamamlandı** (10.12.2026). Kaynak: `UED_500_11000_EN`, aktif versiyon, 2026-12-10 tarihinde okundu. Tam okunanlar: `LZUBSD_FG046TOP`, `CLD`, `PBO`, `PAI`, `FRM`, beş FM, metin havuzu ve ana include `LZUBSD_FG046CLI` (2.101 satır; yorum satırına alınmış eski `CHECK_SCANNIG`, `UPDATE_ITEMS`, `CHECK_COMPLETED_BIMS` sürümleri yalnızca tarandı). Ayrıca `ZUBSD_P125_003` (RF formları) ve `ZUBSD_CL044` tam, `ZUBSD_P125_004` yalnızca FG046 çağrı noktaları okundu. Dynpro yerleşimleri, GUI status `GUI100` ADT'de okunamadı; `ZMM246` → `SAPLZUBSD_FG046` eşlemesi kullanıcı tarafından teyit edildi. Satır numaraları `LZUBSD_FG046CLI` içindir.

## 1. Özet

Fonksiyon grubunun açıklaması *Sevk Emri Yaratma RF (ZMM246, ZSD153)*. PDA'da gönderen ve alıcı üretim yeri / depo yeri girilir, bir **BIM No** (`KYTNO`, sevk emri referansı) açılır, etiketler okutulur ve **Kaydet** ile belge zinciri (satınalma / teslimat / mal çıkışı / mal girişi) cockpit programı `ZUBSD_P125` (`ZSD153`) üzerinden yaratılır. Aynı grubun FM'leri `ZSD153` cockpit'i tarafından da (plaka-rota seçimi, palet sayısı, ambalaj, plaka yazma) kullanılır.

- Ekranlar: 200 (lokasyon), 100 (BIM No + etiket), 300 (belge özeti), 400 (ambalaj), 500 / 600 (plaka-şoför-rota), 700 (palet sayısı), 800 (devam).
- Mantık tek yerel sınıfta: `LCL_HELPER` (yalnızca statik metotlar). Ekran alanları `TOP`'taki global yapılarda (`GS_SCREEN01` … `GS_SCREEN07`).
- İlk ekran kodda 200 olarak görünüyor (100'den geri 200'e döner, 200'den geri programdan çıkar). `ZMM246` → `SAPLZUBSD_FG046` kullanıcı tarafından teyit edildi. SE93 kısa metni *Elterminali Etiket Çıktı Programı* (paket `ZUBMM`) işleviyle uyuşmuyor; yalnızca metin farkı.

## 2. Fonksiyonlar

| FM | Açıklama | Çağıran | İşi |
|----|----------|---------|-----|
| `ZUBSD_FG046_001` | Packaging Process | `ZUBSD_P125_004` `CREATE_PACMAT_DOCUMENTS` (statü 70/80 şartıyla) | `PACKING_PROCESS`'i GUI modunda çalıştırır; ekran 400 popup açılır. `ET_RETURN`, `EV_ALL_DONE` döner. |
| `ZUBSD_FG046_002` | Write Plate No | `ZUBSD_P125_004` (teslimat yaratma sonrası), `ZUBSD_CL044` (ambalaj teslimatı) | VL02N BDC ile `LIKP-ZZSIGNI` (plaka) ve `LIKP-ZZEXTI1` (şoför) yazar, LIKP'yi okuyup sonucu doğrular. |
| `ZUBSD_FG046_003` | Plate Determination | `ZUBSD_P125_004` `GET_ROUTE_INFORMATION` | `ZUBSD_T324`'ten aday plaka/şoför/rota listesi, ekran 500 (seçim) / 600 (yeni giriş). Seçilmezse `NO_CONFIG_FOUND`. |
| `ZUBSD_FG046_004` | Plate Determination (fiilen palet sayısı) | `ZUBSD_P125_004` `GET_PALLET_COUNT` | `ZUBSD_T327-GET_PALLET` işaretliyse ekran 700'de palet sayısı alır. |
| `ZUBSD_FG046_005` | Call Screen for Continue | `ZUBSD_P125_004` `CHECK_RUNTIME_PROGRESS` (240 sn), `ZUBSD_CL047` | Ekran 800 (*Devam*). Uzun süren kayıtta PDA oturumunun güvenlik nedeniyle zaman aşımına düşmemesi için (kullanıcı teyidi). |

`_003`, `_004`, `_005` `I_CALL_GUI = X` ise popup (`STARTING AT 10 20`), değilse tam ekran açar. P125 bunu `SY-TCODE = 'ZSD153'` ile belirler; `ZMM246` altında PDA'da tam ekran gelir.

## 3. Ekran akışı

| Ekran | İçerik | OK kodları | Geçiş |
|-------|--------|------------|-------|
| 200 | Gönderen ÜY, alıcı ÜY, gönderen depo, alıcı depo | `DEVAM`, `BACK`/`&F3` | DEVAM → 100; BACK → çıkış |
| 100 | BIM No, etiket, okutulan etiket listesi (step loop) | Enter, `NEWN`, `SAVE`, `CANCEL`, `NEXT_LINE`/`PREV_LINE`, `BACK` | SAVE → 400 (ambalaj gerekiyorsa) veya 300; BACK → onay → 200 |
| 300 | BIM'in belgeleri: SAS (`EBELN`), teslimat, mal çıkışı, mal girişi | `PGUP`/`PGDN`, `BACK` | BACK → 100 |
| 400 | Ambalaj kalemleri (teslimat, malzeme, ambalaj malzemesi, miktar) ve toplam | `SAVE`, satır kaydırma, `BACK` | SAVE → 300 (RF) veya çağırana dönüş (GUI); BACK → `LEAVE TO SCREEN 0` |
| 500 | `ZUBSD_T324` aday listesi (sıra no, plaka, şoför, rota) | Satır no + `SAVE`/Enter, `NEW`, `BACK` | NEW → 600 |
| 600 | Plaka, şoför, rota elle giriş | `SAVE`/Enter, `BACK` | BACK → 500 |
| 700 | Palet sayısı | `SAVE`/Enter, `BACK` | – |
| 800 | Devam | `CONT`/Enter | – |

Ekran 100 PBO'su (`STATUS_0100`): BIM No doluysa etiket alanı yalnızca SAS (`T294-EBELN`) yokken açılır. **Kaydet** statü 70 / 80'de veya liste boşken, **İptal** SAS yokken gizlenir. BIM No boşken ikisi de gizli.

## 4. Ekran 200 – Lokasyon

`DEVAM`'da iki üretim yeri dolu olmalı, `T001W`'de bulunmalı, iki depo yeri `T001L`'de ilgili üretim yerinde tanımlı olmalı. Hatada tek mesaj: TEXT-006 *Alıcı ya da gönderici üretim yeri hatalı!*. Kullanıcı–üretim yeri yetkisi (`ZUBWM_T001`) bu ekranda kontrol edilmiyor; P125 `CHECK_PLANT` kayıtta kontrol ediyor (kapsamı **teyit edilecek**).

## 5. Ekran 100 – BIM No ve etiket okutma

**Yeni BIM (`NEWN`, FRM `GET_NEWNUMBER`):** numara `NUMBER_GET_NEXT` ile (nesne `ZUBMM001`, aralık `01`), `ENQUEUE_EZUBSD_T294` ile kilit, ardından `ZUBSD_T294` başlığı yazılır (ÜY/depo, kullanıcı, tarih, saat, `TCODE`) ve `COMMIT`.

**Mevcut BIM (yalnız BIM No + Enter, `CHECK_AND_FILL_BIM`):** `T294` kaydı ekran 200'deki dört değerle birebir eşleşmeli, yoksa `ZUBSD153_001 024`. Kalemler `T293` + `ZUBMM_T001` + `MAKT`'tan listelenir.

**Etiket okutma (Enter):** kilit kontrolü → `CHECK_BIM` (BIM eşleşmesi `024`; teslimat oluşmuşsa `006`) → etiket format dönüşümü `ZUBMM_FG007_007` → `CHECK_SCANNIG` → `UPDATE_ITEMS`.

`CHECK_SCANNIG` kontrolleri (528–835; mesaj sınıfı belirtilmeyenler `ZUBSD153_001`):

| # | Kontrol | Mesaj |
|---|---------|-------|
| 1 | Etiket `ZUBMM_T001`'de var | `035` |
| 2 | Paletin içindeki koli etiketi doğrudan okutulamaz (`PLTETK` dolu) | `049` (palet no ile) |
| 3 | Palet etiketinin altında koli etiketi var | `059` |
| 4 | Tedarikçisiz palette (`LIFNR` boş) koli toplamı = palet miktarı | `048` |
| 5 | Etiket başka bir **açık** BIM'de değil | `031` |
| 6 | WM depo (`T320`'de gönderen ÜY + depo): LE gönderen depoda, malzeme + partiyle `LQUA`'da var | `033` |
| 7 | WM: `LQUA-VERME` = etiketteki malzeme + parti toplamı | `047` |
| 8 | MM depo: etiket herhangi bir WM depoda stokta kalmamış | `067` |
| 9 | `MCHB-CLABS` (gönderen depo + sanal depo `ZUBSD_T315`) ≥ etiket + diğer açık BIM'lerde ayrılmış miktar | `036` |
| 10 | ÜY farklıysa: alıcı ÜY / gönderen ÜY (`RESWK`) / malzeme için silinmemiş teslimat planı (`EKKO-BSTYP = L`) | `037` |
| 11 | Etiket blokajlı değil (bu BIM'de değilse) | `034` |
| 12 | `ZUBWM_CL011->SET_LABEL_CURRENT` (etiketin güncel durumu) | Sınıfın mesajı |
| 13 | FIFO (yeni eklemede, `ZUBSD_T327-CHECK_FIFO` işaretliyse) | `ZUBWM 009` (WM depo no yok), `ZUBWM 127` (FIFO ihlali), `059` |
| 14 | Karışık palette teslimat planı ayrışması (`ZUBSD_CL043=>CHECK_PALLET_SA_DIFF`) | Sınıfın mesajı (muhtemelen `066`); okutmayı engeller (teyitli) |

Kontroller palet ise koli etiketlerinin malzeme + parti toplamı üzerinden yapılır (karışık palet desteği).

FIFO (`CHECK_FIFO`, 24–308): WM depoda aynı malzeme **ve aynı parti** içindeki en eski `WDATU` ile okutulan LE'nin `WDATU`'su karşılaştırılır. MM depoda `VB_BATCH_DETERMINATION` (`KAPPL = ME`, `KALSM = ZUB001`, hareket türü 311, Q stokta 323) önerdiği parti okutulan partiden farklıysa hata verir.

**Ekleme (`UPDATE_ITEMS`, 1085–1137):**
- Her koli için `BAPI_GOODSMVT_CREATE` (GM kodu `04`, hareket türü **311**) ile gönderen depodan sanal depoya (`ZUBSD_T315-DIGITAL_STLOC`) transfer, her biri ayrı commit (1985–2048). `T315` kaydı yoksa hareket yapılmaz, hata da verilmez.
- `ZUBSD_T293`'e tek satır (okutulan etiket; palet ise palet no; `MATNR`/`CHARG` palet başlığından, karışık palette boş).
- `ZUBMM_T001-BLKAJ = X` (palet ve kolileri).
- Ekranda TEXT-002 *İşlem Başarıyla Gerçekleştirildi !*.

**Çıkarma (aynı etiket tekrar okutulursa, 1036–1083):** onay popup'ı `ZUBMM_FG009_001` (TEXT-004 / 005). Her koli için ters 311 (sanal depo → gönderen depo), `T293` satırı silinir, blokaj kaldırılır. BIM'de etiket kalmazsa `T294` başlığı da silinir.

**Geri (`BACK`):** TEXT-007 onayı, kilit bırakılır, ekran 200.

## 6. Kaydet / İptal – ZUBSD_P125 bağlantısı

FG046, P125'i `SUBMIT` ile değil, **`PERFORM … IN PROGRAM zubsd_p125`** ile aynı oturumda çağırır (`SAVE_101` 1197–1218, `CANCEL_101` 1220–1235). Formlar `ZUBSD_P125_003`'te:

| Form | Parametre | İşi |
|------|-----------|-----|
| `F_REMOTE_INIT_RF` | `USING p_kytno p_werks` | P125 seçim ekranını temizler: `S_KYTNO2 = BIM No`, `P_GON_UY = gönderen ÜY`, `P_RF = X`, zaman damgası `GV_RF_RUN_CURRENT_TIME`. |
| `F_REMOTE_CALL_RF_SAVE` | `CHANGING c_msg c_error` | `CHECK_PLANT` → `GET_ALV_DATA` → `CREATE_DOCS`; satır yeşil değilse `GET_ERROR_MESSAGE_FOR_RF` ile mesaj ve dur. Ardından `GOOD_RECEIPT_DOCS` (mal girişi). |
| `F_REMOTE_CALL_RF_CANCEL` | `CHANGING c_msg c_error` | `REVERSE_GOODS_MVM` → `CANCEL_PICK_DOCS` → `CANCEL_DOCUMENTS`; her adımdan sonra 1 sn bekler, ilk hatada durur. |

Belge yaratma ayrıntısı P125 dokümanındadır. P125 kayıt sırasında FG046'nın 003 / 004 / 005 FM'lerini çağırdığı için PDA kullanıcısı kayıt esnasında ekran 500/600 (plaka-rota), 700 (palet sayısı) ve 800 (devam) ekranlarını görebilir; P125 seçilen değerleri `T294-PLATE / DRIVER / ROUTE / PALLET_COUNT`'a yazar.

Hata durumunda mesaj P125'ten gelir; çağrı başarısız sayılırsa `ZUBSD153_001 025` (kaydet) / `026` (iptal). Başarılı kayıttan sonra:
1. `T293`'teki SAS / teslimat / mal çıkışı / mal girişi belgeleri ekran 300'e yüklenir.
2. Her teslimat için `PRINT_DOCUMENTS` çağrılır (bkz. bulgu B1).
3. `PACKING_PROCESS` çalışır; ambalaj gerekiyorsa ekran 400, değilse ekran 300.

## 7. Ambalaj süreci (ekran 400)

`PACKING_PROCESS` (1921–1983) ambalajı şu durumlarda atlar: gönderen ÜY = alıcı ÜY; BIM'de teslim türü `NLCC` (`ZCL_SD_SALESORDER=>C_LFART`) teslimat yok; teslimatlarda ambalaj malzemesi yok (`ZI_UBSD_CDS_025`). Teslimatların mal çıkışı tamamlanmamışsa (`WBSTK ≠ C`) `ZUBSD_CL044=>CHECK_READYFORPACKING` hata döner (`021` / `038`); RF akışında bu hata gösterilmez, ekran 300'e geçilir.

Ekran 400'de satırlar `ZI_UBSD_CDS_025`'ten hesaplanan miktarla gelir; ambalaj siparişi zaten varsa (`ZI_UBSD_CDS_027-SALESORDER`) miktar değiştirilemez. **Kaydet** → `ZUBSD_CL044=>SAVE_PACKING`:

1. Siparişi olmayan satırların miktarı `ZUBSD_T308`'e yazılır; miktarı ≤ 0 olan satırlar akışa girmez.
2. Teslimat başına, `ZI_UBSD_CDS_021` bayraklarına göre eksik adımlar sırayla: ambalaj satış siparişi (`ZCL_SD_SALESORDER`), çıkış teslimatı (`BAPI_OUTB_DELIVERY_CREATE_SLS`, depo yeri `BAPI_OUTB_DELIVERY_CHANGE` ile ambalaj depo yerine çekilir), malzeme teslimatındaki plaka/şoför `ZUBSD_FG046_002` ile kopyalanır, çekme (`WS_DELIVERY_UPDATE_2`), mal çıkışı (`WS_DELIVERY_UPDATE_2`, `WABUC`), satınalma siparişi (`ZCL_SD_PO_ORDER`).
3. Ambalaj depo yeri: `ZUBSD_T309` (gönderen ÜY + gönderen depo); bakım yoksa sabit **9002**.
4. Hepsi tamamsa `ZUBSD153_001 039`; değilse ilk E/A/X mesajı.

Ambalaj statüleri (`ZUBSD_CL044`): 10 sipariş, 20 teslimat, 30 çekme, 40 mal çıkışı, 50 SAS, 60 mal girişi.

## 8. Plaka, rota, palet sayısı (ekran 500–700)

- `_003` önce gönderen ÜY + alıcı ÜY + iki depo yeriyle, bulamazsa depo yerleri boş kayıtla `ZUBSD_T324`'ü okur. Tek kayıt olsa da liste gösterilir (otomatik seçim kodu yorum satırında). Satır no boşsa / listede yoksa `050`.
- Ekran 600 (elle giriş): plaka `051`, şoför `052`, rota `053` zorunlu; rota `TVRO`'da yoksa `054`; gönderen ÜY **5101** ise şoför `ZUBSD_T088`'de olmalı (`056`). Elle girilen değer `T324`'e yazılmaz, yalnızca o BIM için döner.
- Hiçbir şey seçilmeden çıkılırsa P125 `055` verir.
- `_004`: `ZUBSD_T327` (gönderen ÜY + depo) `GET_PALLET` işaretliyse ekran 700; palet sayısı 0 olamaz (`057`).
- `_002`: `ZUBSD_CL046=>C_MEMORY_ID` (`ZSD153_AUTH_BYPASS`) belleğe yazılır. Böylece BIM'e bağlı teslimatlarda manuel değişikliği engelleyen kontrol (`ZUBSD_CL046=>IS_CHANGE_ALLOWED`, `ZUBSD_T328`, mesaj `060`) BDC için aşılır. VL02N `MODE N`, `UPDATE S`.

## 9. Statüler

`T294-ZZSTATUS` (domain `ZUBMM_DM204`): 10 Etiket okutuldu, 20 SAS yaratıldı, 30 Teslimat planı yaratıldı, 50 Plaka yazdırıldı, 60 Çekme yapıldı, 70 Mal çıkışı tamamlandı, 80 Mal girişi yapıldı. FG046 statü **yazmaz**; yalnızca 70 / 80'de Kaydet butonunu gizler. Statüyü P125 yazar ([ZUBSD_P125 6. bölüm](ZUBSD_P125.md#6-sevk-emri-statüsü-t294-zzstatus-_001-127133)).

"Açık BIM" tanımı (`CHECK_COMPLETED_BIMS`, 1670–1758): SAS veya teslimatı olmayan ya da teslimatı mal çıkışı tamamlanmamış (`LIKP-WBSTK ≠ C`) BIM açıktır. Mal çıkışı tamamlanan BIM'deki etiket yeni bir BIM'e okutulabilir.

## 10. Lokasyona bağlı sabitler

| Sabit | Yer | Etki |
|-------|-----|------|
| ÜY `5101` | `LZUBSD_FG046PAI` `USER_COMMAND_0600` | Elle girilen şoför `ZUBSD_T088`'de olmalı |
| ÜY `7801` | CLI 1328 | Çıktıda `NAST` mesaj türü `ZL30` (ölü kod, B1) |
| Depo yeri `9002` | `ZUBSD_CL044=>GET_STORAGE_LOC` | `ZUBSD_T309` bakımı yoksa ambalaj depo yeri |
| Teslim türü `NLCC` | `ZCL_SD_SALESORDER=>C_LFART`, CLI 1935 | Ambalaj yalnızca bu teslimatlar için |
| `KALSM = ZUB001`, BWART 311/323 | CLI 120–153 | MM depoda FIFO parti belirleme |
| Numara aralığı `ZUBMM001` / `01` | FRM `GET_NEWNUMBER` | BIM No |
| Çıktı mesaj türleri `ZLA1` … `ZL40`, `ZI01`–`ZI03`, cihaz `ZLAZ` | CLI 1441–1616 | Ölü kod (B1) |

Lokasyon bazlı davranış bakım tablolarıyla yönetiliyor: `ZUBSD_T315` (sanal depo), `ZUBSD_T327` (palet sayısı / FIFO), `ZUBSD_T324` (rota), `ZUBSD_T309` (ambalaj depo yeri), `LRF_WKQU` (FIFO için kullanıcının WM depo no'su).

## 11. Bulgular ve riskler

| # | Bulgu | Etki |
|---|-------|------|
| B1 | `PRINT_DOCUMENTS` içinde `LV_FM_NAME` hiç doldurulmuyor; `IF lv_fm_name IS NOT INITIAL` (1343) hep yanlış. Ayrıca `PRINT_FORM`'a teslimat yerine `I_EBELN` geçiliyor (1397) ve `ZI02` dalında `BREAK tbasaraner` (1551) var. | PDA'dan irsaliye çıktısı fiilen basılmıyor. Kullanıcı teyidi (2026-12-10): yurtdışında PDA kaydından sonra basılması gerekiyor → **hata, kod düzeltmesi gerekli**. Türkiye'de e-İrsaliye (GİB) nedeniyle etkisiz. |
| B2 | `ZUBSD_FG046_002` VL02N'den sonra `DEQUEUE_ALL` çağırıyor. P125 bunu RF kaydı sırasında çağırdığı için FG046'nın BIM kilidi (`EZUBSD_T294`) de düşer; `MV_KYTNO_LOCK` dolu kalır. | Kayıttan sonra aynı BIM başka PDA'dan açılabilir (**teyit edilecek**). |
| B3 | `SAVE_101` / `CANCEL_101` `PERFORM … IN PROGRAM` sonrasında `SY-SUBRC`'ye bakıyor (1207, 1225); bu değer formun son komutuna bağlı. | Başarılı kayıt `025` / `026` ile hatalı görünebilir ya da tersi. |
| B4 | Etiket ekleme / çıkarmada koli başına ayrı 311 ve ayrı commit. Ortadaki bir koli hata verirse öncekiler geri alınmaz, `T293` yazılmaz. | Karışık palette stok kısmen sanal depoda kalabilir. |
| B5 | `ZUBSD_T315` kaydı yoksa 311 sessizce atlanıyor (hata `046` yorum satırında, 1999–2003). | Stok gönderen depoda kalır, etiket yine BIM'e eklenir. |
| B6 | `CHECK_COMPLETED_BIMS`'te `READ TABLE lt_delivery` sonucu kontrol edilmiyor ve `LS_DELIVERY` temizlenmiyor (1724–1727). | Silinmiş teslimatlı BIM, önceki satırın `WBSTK = C` değeriyle kapalı sayılabilir. |
| B7 | Karışık palet SA kontrolü yorumda "sadece uyarı" denmiş, kod `R_RETURN` doldurup dönüyor (813–833). | Okutma fiilen engelleniyor. Kullanıcı teyidi (2026-12-10): engel olması doğru; yanıltıcı olan yalnızca yorum. |
| B8 | Kontrol 10 (`037`) yalnızca silinmemiş teslimat planını arıyor; açık miktar şartı (`MENGE > WEMNG`) yorum satırında. | Açık miktarı kalmamış plan da geçerli sayılır. |
| B9 | WM FIFO kontrolü aynı partideki quant'ları karşılaştırıyor (`CHARG = etiketin partisi`, 179–185). | Partiler arası FIFO WM depoda kontrol edilmiyor (**teyit edilecek**). |
| B10 | `CHECK_BIM` mesaj `006`'da parametreler ters: metin "teslimat &2 / BIM &1", kod v1 = teslimat, v2 = BIM (2066–2070). | Mesajda değerler yer değiştirmiş görünür. |
| B11 | `NEWN` her basışta numara tüketip boş `T294` başlığı yazıyor; başlık yalnızca son etiket çıkarılınca siliniyor. | Etiketsiz BIM başlıkları birikir. |
| B12 | RF akışında ambalaj hazır değil hatası (`CHECK_READYFORPACKING`) ve `PACKING_PROCESS` dönüşü kullanıcıya gösterilmiyor. | Ambalaj sessizce atlanabilir; ZSD153'ten tamamlanması gerekir. |
| B13 | Ekran 400 `BACK` → `LEAVE TO SCREEN 0`. | RF'de ekran 100'e dönmek yerine işlemden çıkabilir (**teyit edilecek**). |
| B14 | `CHECK_SCANNIG`'te palet kolileri için `SET_LABEL_CURRENT` döngüsü her seferinde palet etiketini geçiyor (787–802). | Gereksiz tekrar; koli bazında kontrol yapılmıyor. |
