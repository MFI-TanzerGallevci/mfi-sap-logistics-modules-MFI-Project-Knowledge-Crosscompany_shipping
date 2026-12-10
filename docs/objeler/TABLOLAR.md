# Şirketler arası sevkiyat tabloları ve bakımları

> Durum: **Tamamlandı** (10.12.2026). Kaynak: `UED_500_11000_EN`, aktif versiyon, 2026-12-10 tarihinde okundu. Paket `ZUBSD`. Alan yapıları SE11 tanımından; kullanım [ZUBSD_P125](ZUBSD_P125.md) ve [ZUBSD_FG046](ZUBSD_FG046.md) kodundan. Bakım view'larının işlem kodları teyit edilecek.

## 1. Özet

| Tablo | Açıklama (SE11) | Tür | Bakım |
|-------|-----------------|-----|-------|
| `ZUBSD_T294` | Sevk Emri Kaynak Tablosu | Hareket | ZMM246 (PDA), ZSD153 |
| `ZUBSD_T293` | Etiket Referans No Tablosu | Hareket | ZMM246 (PDA), ZSD153 |
| `ZUBSD_T287` | Teslimat Yaratma İşlemleri Alan Bakımları | Ayar | `ZSD230` (`SAPLZUBSD_V287`, view `ZUBSD_V287`) |
| `ZUBSD_T324` | Delivery Cockpit (ZSD153) Route Maintenance | Ayar | `ZUBSD_V324` |
| `ZUBSD_T327` | Delivery Transfer Cockpit Pallet Count | Ayar | `ZUBSD_V327` |
| `ZUBSD_T315` | Sanal Depo | Ayar | `ZUBSD_V315` |
| `ZUBSD_T309` | Ambalaj depo yeri (gönderen taraf) | Ayar | `ZUBSD_V309` |
| `ZUBSD_T311` | Ambalaj malzemesi mal girişi depo yeri (alıcı taraf) | Ayar | `ZUBSD_V311` |
| `ZUBSD_T308` | Paketleme OK | Hareket | PDA ekran 400, ZSD153 *Ambalaj Gönder* |
| `ZUBSD_T088` | Şoför | Ayar | Teyit edilecek |
| `ZUBSD_T328` | Teslimat değişiklik yetkisi | Ayar | `ZUBSD_V328` |

## 2. `ZUBSD_T294` – Sevk emri başlığı (BİM)

Anahtar `KYTNO` (BİM No). Numara PDA'da *Yeni* ile `ZUBMM001` / `01` aralığından alınır. Kilit nesnesi `EZUBSD_T294`.

| Alan grubu | Alanlar | Not |
|------------|---------|-----|
| Lokasyon (`ZUBMM_S211`) | `GONDEREN_UY`, `ALICI_UY`, `GONDEREN_DEPO`, `ALICI_DEPO` | PDA ekran 200'den |
| Belgeler | `EBELN` (sipariş / teslimat planı), `VBELN` (teslimat), `MBLNR` / `MJAHR` (mal çıkışı) | |
| Ek alanlar (`ZUBMM_S212`) | `ZZSTATUS`, `ZZMBLNR_GOODREC` / `ZZMJAHR_GOODREC` (mal girişi) | Statü [kurgu 5](../01-kurgu.md#5-statüler) |
| Rota (`ZUBSD_S203`) | `PLATE`, `DRIVER`, `ROUTE` | `ZUBSD_T324`'ten seçilir ya da elle girilir |
| Diğer | `PALLET_COUNT`, `XUBNAME`, `CPUDT`, `CPUTM`, `TCODE` | |

## 3. `ZUBSD_T293` – BİM etiketleri

Anahtar `KYTNO` + `ETKNO`. Okutulan her etiket bir satırdır; palet okutulursa palet numarası yazılır.

| Alan | Not |
|------|-----|
| `MATNR`, `CHARG` | Palet başlığından; karışık palette boş |
| `CREATING_*` | Okutan kullanıcı, tarih, saat |
| `EBELN`, `VBELN`, `MBLNR` / `MJAHR` | Başlıkla aynı belgeler |
| `ZZMBLNR_GOODREC` / `ZZMJAHR_GOODREC` | Mal girişi belgesi |

## 4. `ZUBSD_T287` – Gönderen plant ayarı

Anahtar `GONDEREN_UY`. Alanlar: `PURCH_ORG`, `PUR_GROUP`, `SHIPTYPE`, `PLAKA` (siparişte `COLLECT_NO`), `SOFOR`. ZSD153 *Aktar*'ın ilk adımında her gönderen plant için zorunludur; şirketler arası akışta sipariş yaratılmasa da aranır ([ZUBSD_P125 B3](ZUBSD_P125.md#11-bulgular)).

## 5. `ZUBSD_T324` – Rota, plaka, şoför

Anahtar `SND_WERKS` + `RCV_WERKS` + `SND_LGORT` + `RCV_LGORT` + `COUNTER`. Alanlar `PLAKA`, `DRIVER` (→ `ZUBSD_T088`), `ROUTE` (→ `TVRO`). Önce dört lokasyon alanıyla, bulunamazsa depo yerleri boş kayıtla okunur. Kayıt yoksa ve elle giriş yapılmazsa *Aktar* durur (`ZUBSD153_001 055`).

## 6. `ZUBSD_T327` – Palet sayısı ve FIFO

Anahtar `SND_WERKS` + `SND_LGORT`.

| Alan | Etki |
|------|------|
| `GET_PALLET` | Kayıtta palet sayısı sorulur (PDA ekran 700); teslimatlara miktar oranıyla dağıtılır |
| `CHECK_FIFO` | PDA'da etiket okutulurken FIFO kontrolü |

## 7. `ZUBSD_T315` – Sanal depo

Anahtar `WERKS` + `LGORT` (gönderen). `DIGITAL_STLOC`: okutulan etiketin stoğu buraya 311 ile taşınır. Kayıt yoksa taşıma sessizce atlanır ([ZUBSD_FG046 B5](ZUBSD_FG046.md#11-bulgular-ve-riskler)).

## 8. Ambalaj tabloları

| Tablo | Anahtar | Alan | Kullanım |
|-------|---------|------|----------|
| `ZUBSD_T309` | `SENDER_PLANT`, `RECEIVER_STLOC` (kodda gönderen depo ile eşleştiriliyor) | `PACMAT_STORAGE_LOC` | Ambalaj çıkış teslimatının depo yeri (`ZUBSD_CL044`); kayıt yoksa sabit `9002` |
| `ZUBSD_T311` | `RECEIVER_PLANT`, `RECEIVER_STLOC` | `PACMAT_STORAGE_LOC` | Ambalaj mal girişi depo yeri (`ZUBSD_CL045`); kayıt yoksa sabit `9002` |
| `ZUBSD_T308` | `DELIVERY`, `DELIVERY_MATERIAL`, `PACK_MATERIAL` | `QUANTITY`, `QUAN_UNIT` | Ekran 400'de onaylanan ambalaj miktarları |

`T309` anahtar alanının adı (`RECEIVER_STLOC`) ile kodda kullanılan değer (gönderen depo) uyuşmuyor; teyit edilecek.

## 9. Diğer

| Tablo / obje | Kullanım |
|--------------|----------|
| `ZUBSD_T088` | Şoför listesi (`ZZEXTI1`, `ZZEXTI2`–`4`). Gönderen plant **5101** ise elle girilen şoför burada olmalı. |
| `ZUBSD_T328` | `USERNAME`, `DLV_AUTH`: BİM'e bağlı teslimatta elle değişiklik yetkisi (`ZUBSD_CL046`). |
| `ZUBSD_T021` | Hat kodu → satış organizasyonu; teslimatta satış ölçü birimi için. |
| `ZUBMM_T001` | Etiket ana tablosu: `PALET`, `PLTETK` (palet bağı), `BLKAJ` (blokaj), `LIFNR`. Alan yapısı bu repoda çıkarılmadı. |
| `ZUBWM_T002` | Çekilen etiketler (`CEKME = X`). |
| `ZUBWM_T001`, `ZUBPP_T034`, `LRF_WKQU` | Kullanıcı / yazıcı / WM depo no; FIFO kontrolü `LRF_WKQU` kaydı ister. |
| `TVARVC ZUBSD_P125_ZL30_WERKS` | Bu plant'lerde irsaliye çıktısı yalnızca `ZL30` ile aranır. |
