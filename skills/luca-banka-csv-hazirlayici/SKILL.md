---
name: luca-banka-csv-hazirlayici
description: PDF, Excel veya CSV banka ekstrelerinden Luca MMP otomatik banka aktarimina uygun, cp1254 kodlamali, noktali virgul ayracli, 99 karakter limitli ve SQL-guvenli 4 sutunlu CSV dosyasi ureten uzman beceri.
---

# Luca Banka CSV Hazırlama Uzmanı

Farklı bankaların PDF, Excel veya CSV ekstrelerini okuyup Luca MMP otomatik banka aktarım şablonuna uygun, hatasız ve temizlenmiş 4 sütunlu CSV çıktısı üretir.

## Çıktı Standartları

### 1. Format & Encoding
- **Encoding:** Kesinlikle ANSI (`cp1254` / Windows-1254).
- **Ayraç:** Noktalı virgül (`;`).
- **Başlık Satırı:** `Tarih;Tutar;Evrak No;Açıklama`

### 2. Sütun Yapısı (4 Kolon)
- **A Sütunu (`Tarih`):** `GG.AA.YYYY` formatında tarih.
- **B Sütunu (`Tutar`):** Türkçe para formatı (örn. `1.250,50` veya `-850,00`; çıkışlar eksi işaretli).
- **C Sütunu (`Evrak No`):** İşlem/dekont/sorgu referans numarası (metin).
- **D Sütunu (`Açıklama`):** Sezgisel temizlenmiş açıklama metni.

### 3. Karakter Limiti, Gürültü Filtresi & SQL Güvenliği Temizliği
- `D` sütunu (`Açıklama`) **KESİNLİKLE en fazla 99 karakter** olmalıdır.
- **Özel Karakter & SQL Temizliği:** Luca'da `"Banka SQL Exception (Update)"` hatasını önlemek için tüm metin sütunlarındaki (özellikle `C` ve `D`) tek tırnak (`'`), çift tırnak (`"`), ters eğik çizgi (`\`), hücre içi noktalı virgül (`;`) ve yüzde (`%`) karakterleri tamamen silinir. Satır içi alt satır karakterleri (`\r`, `\n`) ve gizli/bölünmez boşluklar (`\xa0` / `CHAR(160)`) normal tek boşluğa çevrilir; baştaki, sondaki ve ardışık fazla boşluklar temizlenir.
- **Kısaltmalar:** `"ANONİM ŞİRKETİ"` → `"A.Ş."`, `"LİMİTED ŞİRKETİ"` → `"LTD. ŞTİ."`, `"YETKİLENDİRİLMİŞ"` → `"YETK."`
- **Gürültü Temizliği:** Şube isimleri, `.VN:`, `.VD:`, sorgu numaraları ve mükerrer IBAN kalıpları açıklamadan temizlenir (referans bilgisi `C` sütununda yer alır).

### 4. Açıklama Sütunu İyileştirme Kuralları (Cari En Başa)
- **Havale / Gelen EFT / Cari Çıkış:** `[CARİ ADI] - CARİ HESABA MAHSUBEN`
- **Maaş Ödemeleri:** `[PERSONEL ADI SOYADI] - [DÖNEM] MAAŞ ÖDEMESİ`
- **İade / Emanet:** `[KİŞİ/FİRMA] - İADE ALMAK ÜZERE EMANET OLARAK GÖNDERİLEN`
- **Swift / İhracat:** `[FİRMA ADI] - Swift Gelen`
- **Virmanlar (Çift Taraflı İzlenebilirlik):**
  - TL Hesabına Gelen: `Virman ([HESAP_NO] Hesabından Gelen)`
  - Hesaptan Çıkan / Döviz Aktarımı: `Virman ([HESAP_NO] Hesabına Aktarım)`
- **Döviz Alış / Satış Kur Bilgisi (ZORUNLU):** Tüm banka hesaplarında (TL ve döviz) işlemde döviz alış/satış kuru varsa bu bilgi KESİNLİKLE açıklamada korunur (örn. `Virman ([HESAP_NO] Hesabından Gelen) - Döviz Satış Kur: 49,8219` veya `Döviz Alış Kur: ...`). Açıklama 99 karakter sınırına yaklaşırsa kur bilgisi asla kesilmez; diğer metin kısımları kısaltılarak kur bilgisi tam şekilde sığdırılır.
- **POS İşlemleri:** POS satış, komisyon ve POS bakım/yazılım kesintileri orijinal detay yapısında bırakılır.

### 5. Dosya İsimlendirme
- **Format:** `YYYYAAGG_{IBAN}_{SAYAÇ:001}.csv` (örn. `20260902_TR120006200000012345678901_001.csv`)
- Mükerrer üretimlerde üzerine yazılmaması için sayaç `002`, `003` şeklinde artırılır.
