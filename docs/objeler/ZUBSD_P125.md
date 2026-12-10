# ZUBSD_P125 – Sevk Emri Yaratma Kokpiti (ZSD153)

> Durum: **Tamamlandı** (10.12.2026). Kaynak: `UED_500_11000_EN`, aktif versiyon, 2026-12-10 tarihinde okundu. Tam okunanlar: ana program, `_001`, `_002`, `_003`, `_CLD`, `_CLD01`, `_CLI01`, `_004` (6.120 satır; yorum satırına alınmış eski `create_goods_mvm` ile çağrılmayan private `prep_*` / `rollback_*` metotları taranarak), `ZUBSD_P125_UPDATE`, `ZUBSD_CL045`, `ZUBSD_FG046_001`…`_005`, `ZUBSD_FG046` içindeki çağıran satırlar (`LZUBSD_FG046CLI` 1180–1260), tablolar `ZUBSD_T293/T294/T287/T311/T324/T327`. Taranarak okunanlar: `ZUBSD_P174` başlık açıklaması. Okunmayanlar: `ZUBSD_CL043`, `ZUBSD_CL044`, `ZUBWM_CL005`, `ZUBWM_CL011`, CDS `ZI_UBSD_CDS_024/029/032_OPT`, `ZI_UBSD_LABELPARTS`. Satır numaraları ilgili include'a göredir.

## 1. Özet

| Bilgi | Değer |
|-------|-------|
| İşlem kodu | `ZSD153`. SAP'deki tanımı *Shipment Order Creation Program*. İşlem kodu → program eşlemesi kullanıcı tarafından teyit edildi; kod da `sy-tcode = 'ZSD153'` kontrol ediyor (`_004` 5086). |
| Bağlı işlem kodları | `ZSD230` (*Delivery Creation Maintenance*, program `SAPLZUBSD_V287`, seçim ekranı `FC01` butonu, ana program 29–31), `ZMM246` (RF ekranı, `SAPLZUBSD_FG046`, bkz. 9. bölüm) |
| Include'lar | `_001` (veri, statü ve buton sabitleri), `_002` (seçim ekranı), `_CLD` (`LCL_PO_HELPER`, `LCL_CONTROLLER`, `LCL_POP_ALV` tanımları), `_CLD01` (`LCL_CONTROLLER_GDRCP` tanımı), `_003` (form'lar, RF giriş noktaları), `_004` (sınıf implementasyonları), `_CLI01` (`LCL_CONTROLLER_GDRCP` implementasyonu) |
| Programa bağlı olmayan include'lar | `_TOP`, `_SEL`, `_CLS`, `_FRM`, `_MOD`: başlıkları `ZUP_T080_UPDATE_*`, `ZUBSD_T009` (JIT sıra / etiket teyidi) üzerinde çalışıyor. Ana program bunları `INCLUDE` etmiyor; başka programdan kopya artık görünüyor (teyit edilecek). |
| Yerel sınıflar | `LCL_CONTROLLER` (Sevk Emri modu, statik), `LCL_CONTROLLER_GDRCP` (Mal Girişi modu, singleton), `LCL_PO_HELPER` (`BAPI_PO_CREATE1` / `BAPI_PO_CHANGE` sarmalayıcı), `LCL_POP_ALV` (çağrısı görülmedi) |
| Z tablolar | `ZUBSD_T294` (BİM başlığı), `ZUBSD_T293` (BİM etiketleri), `ZUBSD_T287` (gönderen plant ayarı), `ZUBSD_T324` (rota/plaka/şoför), `ZUBSD_T327` (palet sayısı sorulacak depo), `ZUBSD_T311` (ambalaj mal girişi depo yeri, `ZUBSD_CL045` üzerinden), `ZUBSD_T021` (hat kodu → satış org.), `ZUBMM_T001` (etiket ana tablosu, blokaj), `ZUBWM_T002` (çekilen etiketler), `TVARVC` `ZUBSD_P125_ZL30_WERKS` |
| CDS | `ZI_UBSD_CDS_017` (teslimat planları, `EKKO-BSTYP = L`), `ZI_UBSD_LABELPARTS` (palet ana/parça etiket), `ZI_UBSD_CDS_032_OPT` (alt ALV), `ZI_UBSD_CDS_024` / `ZI_UBSD_CDS_029` (mal girişi ve ambalaj mal girişi statüsü, `ZUBSD_CL045`) |
| BAPI / FM | `BAPI_OUTB_DELIVERY_CREATE_STO`, `BAPI_OUTB_DELIVERY_CHANGE`, `BAPI_PO_CREATE1`, `BAPI_PO_CHANGE`, `BAPI_SAG_CHANGE`, `WS_DELIVERY_UPDATE_2`, `WS_REVERSE_GOODS_ISSUE`, `BAPI_GOODSMVT_CREATE`, `ZUBSD_FG046_001`…`_005`, `ENQUEUE/DEQUEUE_EZUBSD_T294`, `SUBMIT ZUBSD_P174` (çekme / indirme), `SUBMIT SD70AV2A` (çıktı) |
| Yardımcı sınıflar | `ZUBSD_CL043` (mix palet kontrolü, sanal depo nakli, kanban), `ZUBSD_CL044` (ambalaj malzemesi / statüsü), `ZUBSD_CL045` (mal girişi statüsü ve kaydı), `ZUBWM_CL011` (etiket güncel lokasyonu) |
| Mesaj sınıfları | `ZUBSD153_001` (ağırlıklı), `ZUBSD` |
| Yetki | `ZUBSD001` (`WERKS`), `check_plant` (`_004` ~4960) |

Terim: **BİM / Ref. No** = `KYTNO`, RF'te (ZMM246) okutulan etiketlerin toplandığı sevk emri numarası. Bir BİM bir gönderen plant/depo ve bir alıcı plant/depo taşır (`ZUBSD_T294`).

## 2. Seçim ekranı

| Parametre | Alan | Not |
|-----------|------|-----|
| `P_CRDLV` / `P_GDRCP` | Radyo butonu | `P_CRDLV` *sevk emri* (varsayılan), `P_GDRCP` *mal girişleri* (`_003` `f_initialization`) |
| `S_KYTNO2` | BİM no | Arama yardımı `ZUBMM_SH003` |
| `S_ETKNO2` | Etiket | Arama yardımı `ZUBMM_SH004` |
| `S_VBELN2` | Teslimat | |
| `S_TARIH2` | BİM yaratma tarihi (`CPUDT`) | Varsayılan bugün..yarın (ana program 21–25) |
| `P_GON_UY` | Gönderen plant | Boşsa / yoksa / yetki yoksa liste açılmaz (`ZUBSD153_001 042/043/044`) |
| `S_AL_UY`, `S_STAT` | Alıcı plant, statü | |
| `P_ALN_UY`, `S_KYTNO3`, `S_TARIH3` | Alıcı plant, BİM, tarih | Yalnızca Mal Girişi modunda |
| `P_RF` | RF çağrısı işareti | Her iki modda gizli; ZMM246'dan dolar |
| `FC01` | *Alan Bakımları* | `CALL TRANSACTION 'ZSD230' WITH AUTHORITY-CHECK`. Koddaki yorum "report documentation" diyor, buton metni (*Teslimat Yaratma İşlemleri Alan Bakımları*) ve `ZUBSD_T287` etiketi aynı; ZSD230 `SAPLZUBSD_V287` ile bu tabloyu açar (kullanıcı teyidi). |

## 3. Mod 1 – Sevk Emri kokpiti (`P_CRDLV`)

`get_alv_data` (`_004` ~1594): `ZUBSD_T294` ⋈ `ZUBSD_T293`, `GONDEREN_UY = P_GON_UY`. Sonra `check_alv_data_tab` statüyü belgelerden yeniden hesaplar (6. bölüm). Üstte BİM listesi, altta seçili BİM'in etiketleri (`ZI_UBSD_CDS_032_OPT`; ambalaj sipariş / teslimat / mal girişi belgeleriyle).

Ortak kurallar:

- Yalnızca seçili **ilk** satır işlenir; işlemden önce satır DB'den yeniden okunur, değişmişse `ZUBSD153_001 000` uyarısı (`added_function`, ~4315).
- Her buton BİM'i `ENQUEUE_EZUBSD_T294` ile kilitler (`_scope = 1`, `check_bimno_lock` ~3810); kilit hatada ya da işlem sonunda açılır.
- Mesajlar BİM'e bağlı saklanır, ikon (`MSG_ICON`) kırmızı / sarı / yeşil olur, ikona tıklanınca liste açılır.
- Alt ALV'de sipariş → ME23N, teslimat → VL03N, ambalaj siparişi → VA03.

### 3.1 Aktar (`REDLV` → `create_docs`, `_004` 6)

Statüsü 70 / 80 olmayan seçili satır için adımlar sırayla çalışır; hata olan adımda durur, sonraki basışta kaldığı yerden devam eder.

| Adım | Metot | Yaptığı | Statü / mesaj |
|------|-------|---------|---------------|
| 0 | `set_data_for_230` (27) | Gönderen plant için `ZUBSD_T287` kaydı zorunlu (satın alma org./grubu, sevk türü, plaka). | Yoksa `ZUBSD153_001 003` |
| 1 | `get_route_information` (53 → 5067) | Plaka, şoför, rota boşsa `ZUBSD_FG046_003` popup'ı `ZUBSD_T324`'ten (gönderen/alıcı plant + depo, yoksa depo boş kayıt) seçtirir; `T294-PLATE/DRIVER/ROUTE` yazılır. | Seçilmezse `055` |
| 2 | `get_pallet_count` (~5125) | Gönderen plant + depo `ZUBSD_T327-GET_PALLET` işaretliyse `ZUBSD_FG046_004` ile palet sayısı sorulur, `T294-PALLET_COUNT` yazılır. | |
| 3a | Aynı plant (`ALICI_UY = GONDEREN_UY`) | `check_po` / `create_po` (~1268): siparişi yoksa `BAPI_PO_CREATE1`. Belge türü **`ZD06`** (1279), şirket kodu alıcı plant'tan, satıcı = gönderen plant numarası, `COLLECT_NO = T287-PLAKA`, kalem: alıcı depo, tedarik eden depo = gönderen depo, miktar etiket toplamı. Sonra `check_po_and_change` miktar farkını `BAPI_PO_CHANGE` ile eşitler. `T294-EBELN`, `T293-EBELN` yazılır. | 20 |
| 3b | Farklı plant (şirketler arası) | `get_po_info_for_dif` (~466): sipariş **yaratılmaz**; her etiket malzemesi için `ZI_UBSD_CDS_017`'den gönderen → alıcı plant teslimat planı kalemi bulunur. Planı olmayan malzeme `030`. `ZUBSD_CL043=>check_pallet_sa_diff`: mix palette parçalar farklı planlara düşüyorsa hata. | 20 |
| 4 | `create_delivery` (616) | `BAPI_OUTB_DELIVERY_CREATE_STO`. Farklı plantta `SHIP_POINT = gönderen plant` (~673); aynı plantta `SHIP_POINT = alıcı plant`, `DUE_DATE = 99991231` (699–700) ve ABAP belleğine `TESL_PLAN`. Satış ölçü birimi `ZUBSD_T021` + `MVKE-VRKME`, yoksa `MARA-MEINS` (`get_sales_order_info`, 544). Bir referans kalem oluşmazsa geri alınır (`032`). Birden çok teslimat oluşursa `ZUBSD 115` uyarısı. `T294-VBELN/EBELN`, `T293-VBELN/EBELN` yazılır. Kalem depo yeri gönderen depoya `BAPI_OUTB_DELIVERY_CHANGE` ile çekilir. Gönderen ve alıcı plant aynı ülkedeyse `ZUBSD_CL043->update_kanban`. | 30 |
| 5 | `fill_licence_plate` (1056) | Rota farklıysa `BAPI_OUTB_DELIVERY_CHANGE` (`ROUTE`); plaka / şoför `ZUBSD_FG046_002` (VL02N BDC → `LIKP-ZZSIGNI/ZZEXTI1`). | 50; hata `005` |
| 6 | `check_picking` / `picking_wm_bulk` (~5400) | Çekilmemiş ana etiketler teslimat bazında tek `SUBMIT ZUBSD_P174` (`S_ETKNO`, `P_VBELN`, `P_KYTNO`, `P_VWERK/P_VLGOR` = gönderen plant/depo, RF'te `P_RF`); sonuç bellekten (`ZUBSD_P174_RET`). Çekme kontrolü `ZUBWM_T002` (`CEKME = X`). | 60; hata `013` / `004`; başka açık teslimatta `015` |
| 7 | `change_pallet_count` (5166) | Palet sayısı girilmişse miktar oranıyla teslimatlara dağıtılır, `WS_DELIVERY_UPDATE_2` (`ANZPK`). | |
| 8 | `create_goods_mvm` (2863) | Mal çıkışı yapılmamış her teslimat için `WS_DELIVERY_UPDATE_2` (`WABUC = X`, commit programda). `MSEG` 641/643 belgesi bulunmazsa hata sayılır. `T294/T293-MBLNR/MJAHR` yazılır; `ZUBWM_CL011` ile etiketlerin güncel lokasyonu gönderen → alıcı plant/depo yapılır. Kısmi başarı 70 sayılmaz. | 70; `020` / `021` |
| 9 | `release_labels` | Statü 70 ise BİM etiketlerinin `ZUBMM_T001-BLKAJ` blokajı kaldırılır. | İkon yeşil |

### 3.2 Diğer butonlar

| Fonksiyon kodu | Ekran metni | Metot | Yaptığı |
|----------------|-------------|-------|---------|
| `GOOD_RCP` | Mal Girişi | `good_receipt_docs` / `good_receipt` (3627 / 3662) | **Yalnızca aynı plant** BİM'lerinde; farklı plantta `029` ile reddeder (RF'te sessiz geçer). Mal çıkışı tamam olmalı, daha önce 101 yoksa `EKPO-WABWE` doğrudan `UPDATE` ile temizlenir, `BAPI_GOODSMVT_CREATE` 101 (`GM_CODE 01`, `MVT_IND B`, alıcı plant / depo, teslimat referanslı). `MKPF-ZZPLKA` = teslimat plakası (doğrudan `UPDATE`). `T294/T293-ZZMBLNR_GOODREC` yazılır. Statü 80. |
| `TRSDLV` | Teslimat Belgesi Sil | `cancel_documents` (1904) | Tüm çekmeler geri alınmış olmalı (`018`). `BAPI_OUTB_DELIVERY_CHANGE` `DLV_DEL = X`, kanban geri alınır; `T294` teslimat, plaka, şoför, rota temizlenir → 20. Aynı plantta sipariş `cancel_po` ile silme işaretlenir (`BAPI_PO_CHANGE`) → 10. Farklı plantta teslimat planına dokunulmaz, yalnızca `T294-EBELN` temizlenir. |
| `INDIR` | İndirme | `cancel_pick_docs` (3053) | Mal çıkışı varsa reddeder. `SUBMIT ZUBSD_P174` `P_REV = X` (`cancel_picking_bulk`). Statü 50. |
| `TRSPGI` | Mal Hareketi Ters Kayıt | `reverse_goods_mvm` (3173) → `cancel_goods_mvm` (3320) | Mal girişi varsa (`028`) ya da ambalaj süreci başlamışsa (`041`) reddeder. `WS_REVERSE_GOODS_ISSUE` (`I_TCODE = VL09`, tarih = `WADAT_IST`), etiket lokasyonu geri çevrilir, `T293/T294-MBLNR` temizlenir, etiketler tekrar blokelenir. Statü 60. |
| `PRINT` | İrsaliyeyi Yazdır | `print_docs` / `print_delivery` (~3476) | Teslimatın WE partnerine ait `NAST` kaydının output tipiyle `SD70AV2A` seçim ekranı açılır. Gönderen plant `TVARVC ZUBSD_P125_ZL30_WERKS` içindeyse yalnızca `ZL30` aranır. Kayıt yoksa `069`. |
| `REFSH` | Yenile | `get_alv_data` | |
| `BLOCK` | TP Bloke | `block_po_documents` (4617) | `RESWK = P_GON_UY` olan tüm teslimat planı kalemlerini (`BSTYP = L`, `LOEKZ` boş / `S`) popup'ta listeler; işaretlenen kalemlerde blokaj (`LOEKZ = S`) açılır / kapanır (`BAPI_SAG_CHANGE`). Seçili BİM'den bağımsızdır. |
| `PACKMAT` | Ambalaj Gönder | `create_packaging` → `create_pacmat_documents` (4848 / 4767) | Satırda ambalaj işareti varsa ve statü 70 / 80 ise `ZUBSD_FG046_001` (FG046 `packing_process`). Ambalaj işareti: farklı plant, teslimat türü `ZCL_SD_SALESORDER=>C_LFART` ve `ZUBSD_CL044` ambalaj malzemesi bulmuş. |
| `BLKJ` (alt ALV) | Bloke Et/Kaldır | `block_unblock_label` | Seçili etiketlerin (palet ise parçalarıyla) `ZUBMM_T001-BLKAJ` değerini tersine çevirir. |

## 4. Mod 2 – Mal Girişi (`P_GDRCP`, `LCL_CONTROLLER_GDRCP`)

Alıcı plant (`P_ALN_UY`) için BİM'leri `ZUBSD_CL045` üzerinden listeler: üstte BİM, altta solda teslimat belgeleri (`ZI_UBSD_CDS_024`: fatura, ithalat faturası `ZDT_T002`, gümrük beyannamesi `ZDT_T004`, gelen teslimat, mal girişi), sağda ambalaj belgeleri (`ZI_UBSD_CDS_029`). İkon, teslimat statüsü 60 ve ambalaj statüsü 50 ise yeşil.

`GOOD_RCP` → `ZUBSD_CL045->save_good_recepipt`:

1. Teslimat bazında: mal çıkışı tamam (`WBSTK = C`) olmalı (`021`). Teslimat türü `ITHALAT` ise gelen teslimat zorunlu (`045`), mal girişi gelen teslimata yapılır. Depo: teslimat planı kalem depo yeri, yoksa `T294-ALICI_DEPO`. `EKPO-WABWE` doğrudan temizlenir, `BAPI_GOODSMVT_CREATE` 101; `MKPF-ZZPLKA`, `T293-ZZMBLNR_GOODREC` yazılır.
2. Ambalaj: sipariş bazında 101 (ithalatta gelen teslimata). Depo `ZUBSD_T311` (alıcı plant + depo → ambalaj depo yeri), kayıt yoksa sabit **`9002`** (`ZUBSD_CL045` `check_ready_for_good_rcp_amb`).

Bu modda `T294-ZZSTATUS` güncellenmez; Mod 1 listesi açıldığında `CDS_024` statüsü 60 ise 80 hesaplanır.

## 5. Mal girişi statüleri (`ZUBSD_CL045` sabitleri)

| Teslimat (`ZUBSD_DM070`) | Anlamı | Ambalaj (`ZUBSD_DM071`) | Anlamı |
|------|--------|------|--------|
| 10 | Mal çıkışı | 10 | Sipariş yaratıldı |
| 20 | Fatura yaratıldı | 20 | İthalat faturası |
| 30 | İthalat faturası | 30 | Gümrük |
| 40 | Gümrük | 40 | Gelen teslimat |
| 50 | Gelen teslimat | 50 | Mal girişi |
| 60 | Mal girişi | | |

Anlamlar sabit adlarından çıkarıldı; domain metinleri ADT'den okunamadı (teyit edilecek).

## 6. Sevk emri statüsü (`T294-ZZSTATUS`, `_001` 127–133)

| Değer | Sabit | Butonun yazdığı | Liste hesabı (`check_alv_data_tab`, 1720) |
|-------|-------|-----------------|---------------------------------------------|
| 10 | `C_STATUS_ETIKET` | Sipariş silinince | BİM'de sipariş / plan numarası yok |
| 20 | `C_STATUS_SAS` | Sipariş yaratıldı, teslimat silindi | Sipariş var, teslimat yok |
| 30 | `C_STATUS_TESPLN` | Teslimat yaratıldı | Teslimatta plaka ve şoför boş |
| 50 | `C_STATUS_PLAKA` | Plaka yazıldı, çekme geri alındı | Teslimat çekme statüsü `KOSTK ≠ C` |
| 60 | `C_STATUS_PICK` | Çekme tamam, mal çıkışı ters kayıt | `WBSTK ≠ C` |
| 70 | `C_STATUS_GDS_MVM` | Mal çıkışı | `WBSTK = C`, 641/643 belgesi var |
| 80 | `C_STATUS_GDS_RCP` | Mal girişi | `ZUBSD_CL045` teslimat statüsü 60 |

40 kullanılmıyor. Ekranda görünen statü her okumada yeniden hesaplanır; tabloda saklanan değer yalnızca butonlarda belirleyici (70 / 80 satırında Aktar çalışmaz). Veri elemanı `ZUBMM_DD387`, domain `ZUBMM_DM204`.

## 7. Akış (aynı plant ve şirketler arası)

| | Aynı plant (depo → depo) | Farklı plant (şirketler arası) |
|---|---|---|
| Satın alma belgesi | `ZD06` sipariş yaratılır | Mevcut teslimat planı (`ZI_UBSD_CDS_017`) |
| Teslimat | Sevk noktası = alıcı plant, bitiş 99991231 | Sevk noktası = gönderen plant |
| Mal girişi | Mod 1 `Mal Girişi` butonu (RF'te otomatik) | Mod 2 (fatura / ithalat / gümrük / gelen teslimat sonrası) |
| Ambalaj | – | `Ambalaj Gönder` (`ZUBSD_FG046_001`), ambalaj mal girişi Mod 2 |
| Silme | Sipariş silme işareti | Teslimat planına dokunulmaz |

## 8. Lokasyona bağlı noktalar

| Nokta | Yer | Not |
|-------|-----|-----|
| Sipariş türü `ZD06` | `_004` 1279 | Yalnızca aynı plant akışı |
| Sevk noktası = plant kodu | `_004` ~673, 699 | Her plant için aynı kodlu sevk noktası olmalı |
| Satıcı = gönderen plant kodu | `_004` ~1280 | Plant numarasıyla satıcı ana verisi gerekir (teyit edilecek) |
| `ZUBSD_T287` gönderen plant kaydı | `_004` 27, 1633 | Her gönderen plant için zorunlu, şirketler arası akışta da |
| `ZUBSD_T324` rota / plaka / şoför | `ZUBSD_FG046_003` | Kayıt yoksa Aktar durur (`055`) |
| `ZUBSD_T327` palet sorusu | `ZUBSD_FG046_004` | Opsiyonel |
| `ZUBSD_T311` ambalaj depo yeri, yoksa `9002` | `ZUBSD_CL045` | Sabit depo |
| `TVARVC ZUBSD_P125_ZL30_WERKS` | `_004` ~3490 | İrsaliye çıktı tipi `ZL30` |
| `ZUBSD_T021` hat kodu → satış org. | `_004` 544 | Satış ölçü birimi |
| Teslimat türü `ZCL_SD_SALESORDER=>C_LFART` (`NLCC`, bkz. [ZUBSD_FG046](ZUBSD_FG046.md#7-ambalaj-süreci-ekran-400)) | `_004` ~1880 | Ambalaj işareti |
| Kanban yalnızca aynı ülke | `_004` ~800 | `T001W-LAND1` karşılaştırması |
| Plant `8101` varsayılanı | `_SEL` 8 | Programa bağlı olmayan include, etkisiz |

## 9. RF (ZMM246) bağlantısı

`ZUBSD_FG046` (`LZUBSD_FG046CLI`) içinden:

- `save_101` (≈1197): `PERFORM f_remote_init_rf IN PROGRAM zubsd_p125 USING i_kytno i_werks` (1205) → `f_remote_call_rf_save` → hata yoksa sonuç `ZUBSD_T294`'ten okunur; `PERFORM` başarısızsa `ZUBSD153_001 025`.
- `cancel_101` (≈1220): `f_remote_init_rf` (1223) → `f_remote_call_rf_cancel`; hata `026`.

P125 tarafı (`_003`):

| Form | Yaptığı |
|------|---------|
| `f_remote_init_rf` | Seçimi temizler, `S_KYTNO2 = BİM`, `P_GON_UY = plant`, `P_RF = X`, zaman damgası alır |
| `f_remote_call_rf_save` | `check_plant` → `get_alv_data` → `create_docs` (Aktar) → hata yoksa `good_receipt_docs` (aynı plantta 101; farklı plantta atlanır). Hata mesajı ilk E/A/X mesajıdır. |
| `f_remote_call_rf_cancel` | `reverse_goods_mvm` → `cancel_pick_docs` → `cancel_documents`, her adım arası 1 sn bekleme; ilk hatada durur |

RF'te tüm satırlar seçili sayılır (`MARK = X`). 240 saniyeyi aşan işlemlerde `ZUBSD_FG046_005` ekran 0800 çağrılır (`check_runtime_progress`, 5371; PDA'da güvenlik ve zaman aşımı önlemi, kullanıcı teyidi). Rota / palet popup'ları ZSD153 dışında tam ekran açılır.

## 10. `ZUBSD_P125_UPDATE`

Seçim ekranı olmayan tek seferlik düzeltme programı: `T294-EBELN` ve `VBELN` dolu, `T293-EBELN` boş olan BİM'lerde bu iki değeri BİM'in **tüm** `T293` satırlarına yazar.

## 11. Bulgular

| No | Gözlem | Yer |
|----|--------|-----|
| B1 | `EKPO-WABWE` ve `MKPF-ZZPLKA` standart tablolara doğrudan `UPDATE` | `_004` ~3693, `ZUBSD_CL045` |
| B2 | `ZD06` sipariş türü, `9002` ambalaj depo yeri sabit kodda | 8. bölüm |
| B3 | Şirketler arası akışta sipariş kullanılmadığı halde `ZUBSD_T287` kaydı zorunlu | `_004` 27 |
| B4 | `TP Bloke` gönderen plant'in tüm teslimat planlarını listeler, alıcı plant ya da BİM süzmesi yok | `_004` 4617 |
| B5 | Mal çıkışında kısmi başarı: başarılı teslimatlar kayıtlı kalır, statü 70'e çıkmaz, etiket blokajı kalkmaz | `_004` 2863 |
| B6 | Statü 20, teslimat yaratılmadan bellekte işaretlenir; teslimat yoksa satır kırmızı, tablo 20'de kalır | `_004` 178 |
| B7 | Mod 2 mal girişinde `T294-ZZSTATUS` güncellenmez; Mod 1'de liste hesabıyla 80 görünür | `ZUBSD_CL045` |
| B8 | `ZUBSD_P125_UPDATE` çok teslimatlı BİM'de tüm kalemlere tek teslimat yazar; seçim ekranı yok | |
| B9 | Ayrılmış `_TOP/_SEL/_CLS/_FRM/_MOD` include'ları başka programın (`ZUP_T080_UPDATE`) kopyası | |
| B10 | Çok sayıda `WAIT UP TO 1 SECONDS` ve ayrı oturum için `SUBMIT ZUBSD_P174`; yüksek hacimde süre riski | |
| B11 | `check_completed_bims` iptal belgesi eşleştirmesinde yanlış değişken (`ls_mseg2`) kullanıyor; çağrısı görülmedi | `_004` ~4000 |

## 12. Teyit edilecekler

- Program başlığı (*PGI for each Ref. No*) ile işlem kodu metni (*Shipment Order Creation Program*) farklı; güncel işlevi işlem kodu metni karşılıyor.
- Plant numarasıyla satıcı ana verisi (`ZD06` siparişi için).
- `ZUBSD_DM070/071/069`, `ZUBMM_DM204` domain metinleri.
- `ZUBSD_CL044` ambalaj statü sabitleri (ambalaj gönderimi [ZUBSD_FG046 7. bölüm](ZUBSD_FG046.md#7-ambalaj-süreci-ekran-400)'de).

Kullanıcı bilgisi (2026-12-10): fatura mal çıkışından sonra bu programın dışında kesiliyor, ileride programa alınması planlanıyor. İrsaliye Türkiye'de e-İrsaliye (GİB) nedeniyle otomatik basılmıyor; yurtdışında hem PDA kaydından sonra otomatik hem ZSD153 *İrsaliyeyi Yazdır* ile basılmalı; PDA tarafı çalışmıyor ([ZUBSD_FG046 B1](ZUBSD_FG046.md#11-bulgular-ve-riskler)).
