# SPEC-4: PDA kaydından sonra yurtdışı lokasyonlarda irsaliyenin otomatik basılması

| Alan | Değer |
|---|---|
| Modül | SD |
| Talep eden | Sufi Yıldız |
| Danışman | sozdogan |
| Kapsam | Geliştirici (`SAPLZUBSD_FG046` fonksiyon grubu; sınıflama onaycı tarafından doğrulanacak) |
| Geliştirici | Atanacak |
| Öncelik ve istenen tarih | Yüksek · 14.12.2026 |
| Durum | Taslak |

## İş ihtiyacı

Şirketler arası sevkiyatta gönderen depo operatörü sevk emrini (BİM No) PDA'da `ZMM246` ile okutup **Kaydet**'e basar. Sistem teslimatı yaratır, çekmeyi ve mal çıkışını yapar.

- **Yurtdışı lokasyonları:** malla birlikte kağıt irsaliye gider. İrsaliye PDA kaydından hemen sonra, teslimat başına bir adet, operatörün yazıcısından otomatik basılmalı. `ZSD153` *İrsaliyeyi Yazdır* butonu da kullanılmaya devam eder.
- **Türkiye lokasyonları:** irsaliye GİB e-İrsaliye ile düzenlenir; sistemden basılmaz.

**Bugün:** PDA'dan otomatik baskı çalışmıyor (bilgi tabanı R2). Sevkiyat sorumlusu her teslimat için irsaliyeyi kokpitten elle basıyor. Araç irsaliyesiz çıkma riski var.

## Kullanıcılar ve sıklık

| Kullanıcı | Kullanım | Sıklık |
|-----------|----------|--------|
| Gönderen depo operatörü (PDA, `ZMM246`) | Kaydet sonrası irsaliyeyi yazıcıdan alır | Her sevk emri kaydı |
| Sevkiyat sorumlusu (`ZSD153`) | Gerekirse butonla tekrar basar | Gerektiğinde |

## Veri kaynağı

| Kaynak | Ne tutar | Doğrulama |
|--------|----------|-----------|
| `ZUBSD_T293` / `ZUBSD_T294` | BİM etiketleri ve başlığı; BİM'in teslimatları ve gönderen plant | SE11'den okundu |
| `T001W-LAND1` | Gönderen plant'in ülke kodu; `TR` ise Türkiye | Standart tablo; ölçüt kullanıcı teyitli |
| `NAST` | Teslimatın çıktı kayıtları (WE partner, çıktı tipi) | Koddan |
| `TVARVC ZUBSD_P125_ZL30_WERKS` | `ZL30` çıktı tipiyle basılacak plant listesi | Koddan; değerler doğrulanacak |
| `ZUBWM_T001`, `ZUBPP_T034` | PDA kullanıcısı → plant / depo → yazıcı (`RZYZC`) | Koddan |

## Seçim kriterleri

Yok. Baskı PDA *Kaydet* başarıyla bittiğinde kendiliğinden çalışır; kullanıcı seçim yapmaz, ekran açılmaz.

## Çıktı

- BİM'in her teslimatı için bir irsaliye, kullanıcının `ZUBPP_T034` yazıcısına.
- Form ve içerik `ZSD153` *İrsaliyeyi Yazdır* ile basılanla aynı.
- Baskı yapılamazsa PDA'da teslimat numaralı mesaj.

## Hesaplamalar ve kurallar

| Kural | Açıklama |
|-------|----------|
| Ülke | Gönderen plant `T001W-LAND1 = 'TR'` → baskı yok, mesaj yok. Diğer ülkeler → baskı. |
| Çıktı tipi | Gönderen plant `TVARVC ZUBSD_P125_ZL30_WERKS`'te → `ZL30`; değilse teslimatın WE partnerli NAST kaydı. Kokpitteki kuralla aynı. |
| Yazıcı | `ZUBWM_T001` (kullanıcı) → `ZUBPP_T034-RZYZC`. Yoksa mesaj. |
| Hata | Baskı hatası kaydı, statüyü ve sonraki ekranları etkilemez. |

Örnek: yurtdışı plant'ten iki teslimatlı BİM kaydedilir → iki irsaliye basılır. TR plant'ten aynı BİM → baskı yok.

## Yetki

Yeni yetki gerekmez. Mevcut `ZMM246` ve `ZUBSD001` (`WERKS`) yetkileri geçerli. Kişisel veri içeren yeni çıktı yok; irsaliyede mevcut şoför / plaka bilgisi zaten var.

## Geliştirici kapsamı

Tamamı geliştirici kapsamında. Değişiklik `SAPLZUBSD_FG046` › `LZUBSD_FG046CLI` (`lcl_helper=>print_documents`, `print_form`) ve `LZUBSD_FG046PAI` (`USER_COMMAND_0100`) içinde. Bu tip `functional.yaml` izinli tipleri arasında değil.

- Mevcut hataların listesi, önerilen çözüm ve nesne ayrıntısı: [devir paketi](../handoff/2026-12-10-pda-irsaliye-baskisi.md).
- Danışman kısmı: çıktı belirlemesi ve `TVARVC` bakımı, kullanıcı yazıcı tanımları, gerekirse mesaj metni, test.

## Kabul kriterleri

| No | Kriter |
|----|--------|
| K1 | Yurtdışı gönderen plant: PDA *Kaydet* sonrası BİM'in her teslimatı için bir irsaliye kullanıcının yazıcısında basılır (SP01'de spool). |
| K2 | `T001W-LAND1 = 'TR'` gönderen plant: spool oluşmaz, hata mesajı çıkmaz. |
| K3 | `TVARVC ZUBSD_P125_ZL30_WERKS`'teki plant'te `ZL30`, diğerlerinde WE partnerli NAST çıktı tipi; kodda plant numarası sabiti kalmaz. |
| K4 | PDA'dan ve `ZSD153` butonundan basılan irsaliye aynı form ve içerikte. |
| K5 | NAST kaydı ya da yazıcı yoksa PDA'da teslimat numaralı mesaj; kayıt ve statü etkilenmez. |
| K6 | Kullanıcıya özel `BREAK` kalmaz; ATC temiz. |
| K7 | Seçim ekranı / diyalog açılmaz; 240 sn *Devam* ekranı davranışı değişmez. |
| K8 | `ZSD153` *İrsaliyeyi Yazdır* önceki gibi çalışır. |

## Test verisi

Test plant'i `5101`, PDA kullanıcısı `10497`. Plant'in ülke kodu ve kullanıcının `ZUBWM_T001` / `ZUBPP_T034` yazıcı kaydı testten önce kontrol edilir. `5101` yurtdışıysa S1–S3, S5–S7 bu plant'te; S4 için bir TR plant'i gerekir (ya da tersi). `5101`'de elle girilen şoför `ZUBSD_T088`'de olmalı.

| No | Senaryo | Beklenen |
|----|---------|----------|
| S1 | Yurtdışı plant, tek teslimatlı BİM, yazıcısı tanımlı kullanıcı | Bir irsaliye basılır |
| S2 | Yurtdışı plant, iki teslimat planına düşen BİM | İki irsaliye |
| S3 | `ZL30` listesindeki plant | `ZL30` çıktısı |
| S4 | TR plant | Baskı yok, mesaj yok |
| S5 | Yazıcısı tanımlı olmayan kullanıcı | Mesaj; BİM statüsü 70 |
| S6 | NAST kaydı olmayan teslimat | Mesaj; kayıt tamam |
| S7 | S1 teslimatı `ZSD153`'ten | Aynı irsaliye |

## Onay

| Onaycı | Tarih | PR |
|--------|-------|----|
| | | |

Boş olduğu sürece ister onaylı değildir.
