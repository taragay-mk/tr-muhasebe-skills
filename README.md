# tr-muhasebe-skills

Türk Vergi Mevzuatı, Tekdüzen Hesap Planı (TDHP) ve **Luca MMP** iş akışları için hazırlanmış, yapısal olmayan belgeleri (sigorta poliçesi PDF'leri, farklı banka ekstreleri) işleyen açık kaynaklı **LLM Agent Skill** koleksiyonu.

---

## İçerik

| Skill | Klasör | Amaç |
|---|---|---|
| **Luca Sigorta Poliçe Aktarım** | `skills/luca-sigorta-police-aktarim/SKILL.md` | Sigorta poliçelerinden (DASK, kasko, trafik, işyeri) gün esaslı `180/280` dönemsellik tablosu ve Luca MMP 14 sütunlu fiş aktarım Excel şablonu üretir. |
| **Luca Banka CSV Hazırlayıcı** | `skills/luca-banka-csv-hazirlayici/SKILL.md` | Farklı banka ekstrelerinden (PDF, Excel, CSV) `cp1254` kodlamalı, `;` ayraçlı, 99 karakter limitli ve SQL-güvenli 4 sütunlu Luca banka aktarım CSV'si üretir. |

---

## Kullanım

* **Gemini / Claude / Codex / Agent Ortamları:** İlgili `skills/<skill-adi>/SKILL.md` dosyasını agent skill klasörünüze kopyalayın veya sistem/proje talimatı olarak ekleyin.
* **Deterministik CLI Araçları:** Kuruşu kuruşuna deterministik işlemler için aynı ekosistemdeki Python CLI araçlarını kullanabilirsiniz:
  * `ubl-fatura-pdf` — GİB UBL-TR e-Fatura/e-Arşiv XML/ZIP → çevrimdışı PDF
  * `edefter-muavin` — GİB e-Defter Yevmiye ZIP/XML → birleşik Muavin Excel
  * `luca-yansitma` — 7'li gider muavininden Luca 15 sütunlu aylık yansıtma fişi
  * `luca-okc` — İVD ÖKC bildiriminden Luca 14 sütunlu mahsup fişi
  * `mizan-analiz` — YMM analitik kusur taraması, Bilanço/Gelir Tablosu/TTK 376 ve LLM YMM özeti
  * `bordro-bol` — Luca toplu bordro PDF → şirket klasörü altında tek sayfalık bireysel PDF

## Lisans

MIT
