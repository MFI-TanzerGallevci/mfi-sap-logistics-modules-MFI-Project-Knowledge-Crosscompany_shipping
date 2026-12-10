# Şirketler Arası Sevkiyat (Cross-Company Shipping) – Bilgi Tabanı

Etiketli stoğun sevk emri (BİM No) ile bir üretim yerinden diğerine gönderilmesine ait süreç ve SAP obje bilgisi: PDA'da etiket okutma (`ZMM246`), kokpitte belge zinciri ve mal girişi (`ZSD153`). Kapsam yalnızca farklı plant'ler arası (şirketler arası) akıştır: teslimat planına bağlı teslimat, ambalaj ve dış ticaret adımlarından sonra mal girişi. Aynı programların aynı plant içi depo → depo dalı kapsam dışıdır.

## Rehberler

| Doküman | Okuyucu | Markdown | PDF |
|---------|---------|----------|-----|
| Modül Danışmanı Rehberi | SAP SD / MM danışmanları | [docs/danisman/CrossCompany-Danisman-Rehberi.md](docs/danisman/CrossCompany-Danisman-Rehberi.md) | [docs/pdf/CrossCompany-Danisman-Rehberi.pdf](docs/pdf/CrossCompany-Danisman-Rehberi.pdf) |
| Kullanım Kılavuzu | Son kullanıcılar (rol bazlı) | [docs/kullanici/CrossCompany-Kullanici-Kilavuzu.md](docs/kullanici/CrossCompany-Kullanici-Kilavuzu.md) | [docs/pdf/CrossCompany-Kullanici-Kilavuzu.pdf](docs/pdf/CrossCompany-Kullanici-Kilavuzu.pdf) |
| Module Consultant Guide (EN) | SAP SD / MM consultants | [docs/en/CrossCompany-Consultant-Guide.md](docs/en/CrossCompany-Consultant-Guide.md) | [docs/pdf/CrossCompany-Consultant-Guide-EN.pdf](docs/pdf/CrossCompany-Consultant-Guide-EN.pdf) |
| User Guide (EN) | End users (by role) | [docs/en/CrossCompany-User-Guide.md](docs/en/CrossCompany-User-Guide.md) | [docs/pdf/CrossCompany-User-Guide-EN.pdf](docs/pdf/CrossCompany-User-Guide-EN.pdf) |

Ekran görüntüleri `docs/img/` altında, kaynak sunumdan slayt numarasıyla (`sNN-k.png`) alınır.

## Teknik dokümanlar

- [docs/01-kurgu.md](docs/01-kurgu.md) – Sürecin genel kurgusu, statüler, yeni lokasyonda devreye alma, koddaki engeller, riskler ve inceleme durumu.
- [docs/objeler/](docs/objeler/) – SAP objelerinin tek tek dokümanları:

| Doküman | Obje | İşlem kodu |
|---------|------|------------|
| [ZUBSD_P125.md](docs/objeler/ZUBSD_P125.md) | Sevk emri kokpiti (belge zinciri, geri alma, mal girişi) | `ZSD153` |
| [ZUBSD_FG046.md](docs/objeler/ZUBSD_FG046.md) | Sevk emri RF ekranları (`SAPLZUBSD_FG046`) | `ZMM246` |
| [TABLOLAR.md](docs/objeler/TABLOLAR.md) | Sevk emri tabloları ve bakımları | `ZSD230` |

Kaynak sistem: `UED`. Dokümanlar 10.12.2026 itibarıyla tamamlandı. Açık konular: kurgudaki teyit listesi (T1–T2: domain metinleri, bakım view'larının işlem kodları) ve riskler (R1–R14); PDA'dan yurtdışı irsaliye baskısı teyitli hatadır (R2), kod düzeltmesi gerekir: ister [specs/SPEC-4-pda-irsaliye-baskisi.md](specs/SPEC-4-pda-irsaliye-baskisi.md), geliştirici devir paketi [handoff/2026-12-10-pda-irsaliye-baskisi.md](handoff/2026-12-10-pda-irsaliye-baskisi.md).

## PDF'leri yeniden üretmek

PDF'ler Markdown kaynaklarından Microsoft Edge ile üretilir. Araçlar repo dışındadır (`C:\workspace\_tools\mdpdf`: `deps` altında `marked@15` ve `mermaid@11` npm paketleri, `scripts/build.js`).

```
node C:/workspace/_tools/mdpdf/scripts/build.js C:/workspace/_tools/mdpdf/deps docs/danisman/CrossCompany-Danisman-Rehberi.md docs/pdf/CrossCompany-Danisman-Rehberi.pdf
node C:/workspace/_tools/mdpdf/scripts/build.js C:/workspace/_tools/mdpdf/deps docs/kullanici/CrossCompany-Kullanici-Kilavuzu.md docs/pdf/CrossCompany-Kullanici-Kilavuzu.pdf
MDPDF_LANG=en node C:/workspace/_tools/mdpdf/scripts/build.js C:/workspace/_tools/mdpdf/deps docs/en/CrossCompany-Consultant-Guide.md docs/pdf/CrossCompany-Consultant-Guide-EN.pdf
MDPDF_LANG=en node C:/workspace/_tools/mdpdf/scripts/build.js C:/workspace/_tools/mdpdf/deps docs/en/CrossCompany-User-Guide.md docs/pdf/CrossCompany-User-Guide-EN.pdf
```

İngilizce sürümler (`docs/en/`) Türkçe rehberlerin çevirisidir; Türkçe rehber değiştiğinde İngilizcesi de güncellenmelidir.

Rehberleri güncellerken önce Markdown'ı düzenleyin, sonra PDF'leri yeniden üretin. Betik Edge'in eski headless modunu kullanır ve PDF dosyası yazılana kadar bekler; Edge farklı bir yoldaysa `EDGE_PATH` ile belirtin.
