# Şirketler Arası Sevkiyat (Cross-Company Shipping) – Bilgi Tabanı

> Kapsam, lokasyonlar ve kaynak dokümanlar henüz eklenmedi.

## Rehberler

| Doküman | Okuyucu | Markdown | PDF |
|---------|---------|----------|-----|
| – | – | – | – |

## Teknik dokümanlar

- [docs/01-kurgu.md](docs/01-kurgu.md) – Kurgu, devreye alma, lokasyona bağlı noktalar, riskler ve inceleme durumu.
- `docs/objeler/` – Obje dokümanları (henüz yok).

Kaynak dokümanlar (sunum vb.) `_kaynak/` altında tutulur ve repoya alınmaz.

## PDF'leri yeniden üretmek

PDF'ler Markdown kaynaklarından Microsoft Edge ile üretilir. Araçlar repo dışındadır (`C:\workspace\_tools\mdpdf`: `deps` altında `marked@15` ve `mermaid@11`, `scripts/build.js`).

```
node C:/workspace/_tools/mdpdf/scripts/build.js C:/workspace/_tools/mdpdf/deps <girdi.md> <cikti.pdf>
MDPDF_LANG=en node C:/workspace/_tools/mdpdf/scripts/build.js C:/workspace/_tools/mdpdf/deps <input.md> <output.pdf>
```
