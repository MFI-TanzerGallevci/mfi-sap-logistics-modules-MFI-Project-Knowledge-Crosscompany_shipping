# Devir paketi – PDA kaydından sonra irsaliye otomatik basılmıyor (R2)

**İster kimliği:** `SPEC-4` ([ister](../specs/SPEC-4-pda-irsaliye-baskisi.md), onay bekliyor) · **Talep eden:** Sufi Yıldız · **Danışman:** sozdogan · **Geliştirici:** atanacak · **İstenen tarih:** 14.12.2026 · **Hazırlayan:** modül danışmanı · **Tarih:** 10.12.2026 · **Sistem:** `UED` (`UED_500_11000_EN`), aktif versiyon okundu

## 1. İş ihtiyacı

Şirketler arası sevkiyatta gönderen depo operatörü sevk emrini (BİM No) PDA'da `ZMM246` ile okutup **Kaydet**'e bastığında teslimat, çekme ve mal çıkışı yapılır. Malla birlikte kağıt irsaliye gitmelidir.

- **Yurtdışı lokasyonları:** irsaliye PDA *Kaydet*'ten hemen sonra, operatörün tanımlı yazıcısından **otomatik** basılmalı. Ayrıca `ZSD153` *İrsaliyeyi Yazdır* butonuyla da basılabilmeli (iki yol birlikte kullanılır, kullanıcı teyidi).
- **Türkiye lokasyonları:** irsaliye GİB e-İrsaliye ile düzenlenir; sistemden **basılmamalı**.
- **Kim kullanır:** gönderen depo operatörü (PDA), sevkiyat sorumlusu.
- **Sıklık:** her sevk emri kaydında, teslimat başına bir irsaliye.

Bugün yurtdışında PDA kaydından sonra irsaliye çıkmıyor. Sevkiyat sorumlusu her teslimat için kokpitten elle basıyor; araç irsaliyesiz çıkma riski var.

## 2. Mevcut durum ve doğrulanan nesneler

| Nesne | Tip | Rol | Doğrulama |
|-------|-----|-----|-----------|
| `ZMM246` → `SAPLZUBSD_FG046` | TRAN / FUGR | PDA sevk emri ekranları | Okundu, kullanıcı teyitli |
| `LZUBSD_FG046PAI` › `USER_COMMAND_0100`, `WHEN 'SAVE'` | Include | Kayıttan sonra teslimat başına `lcl_helper=>print_documents( i_vbeln )` çağırır; dönen `e_message` / `e_error` kullanılmaz | Okundu |
| `LZUBSD_FG046CLI` › `lcl_helper=>print_documents` (1237–1428) | Include, yerel sınıf | Otomatik irsaliye baskısı | Okundu |
| `LZUBSD_FG046CLI` › `lcl_helper=>print_form` (1429–1619) | Include, yerel sınıf | Çıktı tipine göre form FM çağrısı | Okundu |
| `ZUBSD_P125_004` › `print_delivery` (~3473–3530) | Include | `ZSD153` *İrsaliyeyi Yazdır*; **çalışan** referans | Okundu |
| `ZUBWM_T001`, `ZUBPP_T034` | Tablo | Kullanıcı → plant / depo → yazıcı (`RZYZC`) | Okundu (alan adı koddan) |
| `TVARVC ZUBSD_P125_ZL30_WERKS` | Parametre | `ZL30` kullanılacak plant listesi | Koddan; değerler okunmadı |
| `SD70AV2A` | Standart rapor | NAST işleme | Standart |

### Mevcut davranış (`print_documents`)

1. `ZUBWM_T001` (`sy-uname`) ve `ZUBPP_T034` ile kullanıcının yazıcısı bulunur. Yazıcı yoksa hiçbir şey yapılmaz, mesaj da verilmez.
2. `LIKP` ve `LE_SHP_DLV_OUTP_READ_PRTDATA` ile irsaliye verisi okunur.
3. NAST kaydı aranır: gönderen plant `'7801'` ise `ZL30`, değilse WE partnerli herhangi bir kayıt (1328).
4. **Baskı bloğu hiç çalışmaz:** `IF lv_fm_name IS NOT INITIAL.` (1343). `lv_fm_name` tanımlı ama hiçbir yerde doldurulmuyor; Smart Form FM'i (`TNAPR` / `SSF_FUNCTION_MODULE_NAME`) belirlenmiyor.
5. Blok çalışsaydı bile:
   - `getotf = 'X'` (1377): çıktı yazıcıya değil OTF olarak belleğe döner; `device = ls_ppt034-rzyzc` etkisiz kalır.
   - `print_form( pv_vbeln = i_ebeln … )` (1397): çağıran yalnızca `i_vbeln` veriyor; `i_ebeln` boş. `ZI01` / `ZI02` / `ZI03` dalları boş teslimatla çalışır.
   - `ZI02` dalında kullanıcıya özel `BREAK tbasaraner.` (1551).
   - `SSF_OPEN` / `SSF_CLOSE` hatasında sessiz `EXIT`.
6. Türkiye / yurtdışı ayrımı yok.
7. Eski çözüm (`SUBMIT sd70av2a` ile `ZUB1`) yorum satırında.

Kodda mevcut durumu gösteren kısa alıntı:

```abap
" LZUBSD_FG046CLI, print_documents
IF lv_fm_name IS NOT INITIAL.        " 1343 – lv_fm_name hiç doldurulmuyor
  ...
  ls_control_param-getotf = 'X'.     " 1377 – yazıcıya değil OTF'e
  ...
  print_form( EXPORTING pv_vbeln = i_ebeln   " 1397 – i_vbeln olmalı
```

### Çalışan referans (`ZSD153` *İrsaliyeyi Yazdır*)

`ZUBSD_P125_004` › `print_delivery`: teslimat başına `LIKP-KUNNR` alınır. Gönderen plant `TVARVC ZUBSD_P125_ZL30_WERKS` listesindeyse `ZL30` NAST kaydı, değilse WE partnerli NAST kaydı aranır. Kayıt yoksa `ZUBSD153_001 069`. Bulunursa `SUBMIT sd70av2a` (`RG_KSCHL`, `RG_VBELN`) `VIA SELECTION-SCREEN`. Seçim ekranı açtığı için PDA'da aynen kullanılamaz.

## 3. Neden danışman kapsamı dışında

Düzeltme `SAPLZUBSD_FG046` fonksiyon grubunun `LZUBSD_FG046CLI` include'unda yapılacak. Bu tip `functional.yaml` `allowed_types` listesinde yok. Liste yalnızca Z raporları ve mesaj sınıflarını kapsıyor: `PROG`, `REPS`, `REPT`, `DYNP`, `CUAD`, `VARI`, `MSAG`, `MESS`. Bu bir tasarım sınırı; iş geliştirici üzerinden ilerler, danışman ihtiyacı, testi ve parametre bakımını üstlenir.

## 4. Önerilen çözüm

Yeni nesne gerekmiyor; mevcut `lcl_helper=>print_documents` düzeltilir. Geliştiricinin yapacağı işler:

1. **Ülke kuralı.** Gönderen plant'in ülke kodu `TR` ise (`T001W-LAND1 = 'TR'`) baskı yapılmaz, mesaj da verilmez; diğer tüm ülkelerde basılır. Ölçüt kullanıcı tarafından teyit edildi (10.12.2026). Yeni lokasyonda bakım gerekmez.
2. **Çıktı tipi seçimi.** Sabit `'7801'` kaldırılır; `ZSD153` ile aynı kural kullanılır: gönderen plant `TVARVC ZUBSD_P125_ZL30_WERKS`'teyse `ZL30`, değilse teslimatın WE partnerli NAST kaydı. İki kanalın aynı irsaliyeyi basması için kural tek yerde tutulmalı; ortak kullanım biçimine geliştirici karar verir.
3. **Baskı yöntemi.** Bulunan NAST kaydı **seçim ekranı açmadan**, kullanıcının `ZUBPP_T034-RZYZC` yazıcısına spool'lanır. İki yol var:
   - **(a) Standart NAST işleme (önerilen):** form, `TNAPR`'deki çıktı programı ve form tanımından alınır. `ZSD153` ile aynı çıktıyı verir ve NAST işlem kaydı (işlendi / hata) oluşur.
   - **(b) Mevcut Smart Form yolu:** form FM adı `TNAPR`-`SSF_FUNCTION_MODULE_NAME` ile belirlenir, `getotf` kapatılır, `print_form`'a `i_vbeln` verilir.
4. **Temizlik.** `BREAK tbasaraner` (1551) kaldırılır. (b) seçilirse yorumdaki `ZUB1` `SUBMIT` kalıntısı da temizlenir.
5. **Hata görünürlüğü.** Yazıcı tanımı yok, NAST kaydı yok ya da baskı hatası olursa PDA'da teslimat numarasıyla mesaj gösterilir.
   - `USER_COMMAND_0100` `e_message` / `e_error`'u şu an yok sayıyor.
   - Baskı hatası kaydı geri almamalı; ekran 300'e geçiş sürmeli.
   - Mevcut mesaj sınıfı `ZUBSD153_001` kullanılabilir; `069` "kayıt bulunamadı" zaten var. Yeni mesaj gerekiyorsa metnini danışman `sap-message-class` ile ekleyebilir; numarayı geliştirici bildirir.
6. **Kapsam sınırı.** `ZSD153` *İrsaliyeyi Yazdır* davranışı değişmez; 2. adım ortak bir kurala taşınırsa butonun sonucu aynı kalmalı.

Transport request'i geliştirici açar; request kısa metnine `SPEC-4` yazılır.

## 5. Kabul kriterleri

| No | Kriter |
|----|--------|
| K1 | Yurtdışı gönderen plant: PDA *Kaydet* başarılı olunca BİM'in **her teslimatı için bir** irsaliye kullanıcının `ZUBPP_T034` yazıcısında basılır (SP01'de spool, durum "yazdırıldı"). |
| K2 | Türkiye gönderen plant (`T001W-LAND1 = 'TR'`): PDA *Kaydet*'ten sonra spool oluşmaz, hata mesajı çıkmaz. |
| K3 | Gönderen plant `TVARVC ZUBSD_P125_ZL30_WERKS`'teyse `ZL30`, değilse WE partnerli NAST çıktı tipi kullanılır; kod içinde plant numarası sabiti kalmaz. |
| K4 | Aynı teslimat için PDA'dan ve `ZSD153` *İrsaliyeyi Yazdır*'dan basılan irsaliye aynı form ve içerikte. |
| K5 | NAST kaydı yoksa ya da kullanıcının yazıcısı tanımlı değilse PDA'da teslimat numaralı anlaşılır mesaj görünür; kayıt, statü ve sonraki ekranlar etkilenmez. |
| K6 | Kodda kullanıcıya özel `BREAK` kalmaz; ATC temiz. |
| K7 | Seçim ekranı ya da diyalog açılmaz; 240 sn *Devam* ekranı (800) davranışı değişmez. |
| K8 | `ZSD153` *İrsaliyeyi Yazdır* butonu önceki gibi çalışır. |

## 6. Test verisi ve senaryo

Test plant'i `5101`, PDA kullanıcısı `10497`. Plant'in ülke kodu ve kullanıcının yazıcı kaydı (`ZUBWM_T001` / `ZUBPP_T034`) testten önce kontrol edilir; S4 (veya `5101` TR ise S1) için karşı ülkeden bir plant gerekir. `5101`'de elle girilen şoför `ZUBSD_T088`'de olmalı (screen 600).

| No | Senaryo | Veri | Beklenen |
|----|---------|------|----------|
| S1 | Yurtdışı plant, tek malzeme BİM | Yurtdışı gönderen → alıcı plant, teslimat planı var, kullanıcıda `ZUBPP_T034` yazıcısı var | K1: bir teslimat, bir spool |
| S2 | Yurtdışı plant, birden çok teslimat planına düşen BİM | Farklı teslimat planlarında iki malzeme | Her teslimat için ayrı irsaliye |
| S3 | `ZL30` plant'i | `TVARVC ZUBSD_P125_ZL30_WERKS`'teki plant | Spool'da `ZL30` çıktısı (NAST işlem kaydı) |
| S4 | Türkiye plant | TR gönderen plant | K2: spool yok, mesaj yok |
| S5 | Yazıcısı olmayan kullanıcı | `ZUBPP_T034` kaydı olmayan PDA kullanıcısı | K5: mesaj, BİM statüsü 70 |
| S6 | NAST kaydı olmayan teslimat | Çıktı belirlemesi yapılmamış teslimat türü / müşteri | K5: mesaj, kayıt tamam |
| S7 | Regresyon | S1'deki teslimat | `ZSD153` *İrsaliyeyi Yazdır* aynı irsaliyeyi açar (K4, K8) |

Kanıt: SP01 spool listesi, NAST işlem kaydı (VL03N › Çıktı), PDA ekran görüntüsü, `ZSD153` statü.

## 7. Öncelik ve istenen tarih

- **Talep eden:** Sufi Yıldız
- **Geliştirici:** atanacak
- **İstenen tarih:** 14.12.2026
- **Öncelik:** **yüksek**; yurtdışı sevkiyatlarda araç irsaliyesiz çıkma riski var, geçici çözüm elle baskı.

## 8. Danışmanın üstlendiği kısım

- İster `SPEC-4` yazıldı; onaya sunulması ve onay bilgisinin işlenmesi.
- Çıktı belirlemesinin (NAST koşulları, `TNAPR`) ve `TVARVC ZUBSD_P125_ZL30_WERKS` / gerekirse yeni listenin bakımı.
- Her PDA kullanıcısı için `ZUBWM_T001` / `ZUBPP_T034` yazıcı tanımının kontrolü.
- Gerekirse mesaj metni (`sap-message-class`).
- S1–S7 testleri ve kanıt dosyası (`test-scenario`).
- Düzeltme sonrası bilgi tabanının güncellenmesi:
  - `docs/01-kurgu.md` R2 ve 4.7, 8. bölüm `7801` satırı.
  - `docs/objeler/ZUBSD_FG046.md` B1.
  - Danışman / kullanıcı kılavuzları (TR / EN) ve PDF'ler.

## Kaynak

- Bulgu: [docs/01-kurgu.md R2](../docs/01-kurgu.md#9-riskler-ve-bulgular), [ZUBSD_FG046 B1](../docs/objeler/ZUBSD_FG046.md#11-bulgular-ve-riskler)
- Kullanıcı teyidi (10.12.2026): Türkiye'de e-İrsaliye nedeniyle basılmaz; yurtdışında hem PDA kaydından sonra otomatik hem `ZSD153` butonuyla basılmalı.
