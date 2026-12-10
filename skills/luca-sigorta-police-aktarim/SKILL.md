---
name: luca-sigorta-police-aktarim
description: Turk Vergi Mevzuati, Tekduzen Hesap Plani ve Luca MMP formatinda sigorta policelerini analiz edip gun esasli donemsellik tablosu ve 14 sutunlu Excel fis aktarim sablonu ureten uzman beceri. Policeler, DASK, kasko, trafik ve isyeri policesi aktarimlarinda tetiklenir.
---

# Luca MMP Sigorta Poliçe & Fiş Aktarımı

Sigorta poliçelerini (PDF, taranmış metin, Markdown) analiz ederek prim, vergi ve gün esaslı dönemsellik hesaplarını çıkarır; `uv` ortamına uyumlu, Luca MMP 14 sütunlu standart fiş aktarım Excel dosyasını üretir.

## Temel Kurallar ve Hesap Kodları

### 1. Gider Hesapları (Örnek TDHP Kırılımı)
Firma hesap planında farklı kodlar varsa öncelikle firmanın kendi alt hesap kodlarını kullan; belirtilmemişse aşağıdaki varsayılanları uygula:
- Antrepo / Depo Sigortaları: `740.02.0016` (veya ilgili 740 alt hesabı)
- Araç Trafik Sigortaları: `740.03.0007` (Lojistik/Nakliye için 740, yönetim için 770)
- Araç Kasko Sigortaları: `740.03.0008`
- Ofis / Büro / DASK Sigortaları: `770.02.0024`
- Binek Araç Sigortaları: `770.02.0021`

### 2. Dönemsellik (180 ve 280)
- Ay bazlı takip esastır: `180.AY.XXXX` (Cari yıl ayları) ve `280.AY.XXXX` (Gelecek yıl ayları).
- Alt kırılımlar:
  - `...0001` : Araç Sigorta Giderleri (Trafik ve Kasko)
  - `...0002` : Ofis Sigorta Giderleri (DASK ve KOBİ Ofis)
  - `...0003` : Kapsamlı İşyeri / Depo Sigorta Giderleri
- Yıl sonu (31/12): `280` hesapta kalan tüm bakiyeler `180` hesaba virmanlanır.

### 3. Cari Hesap ve Vergiler
- Acente Cari Hesabı: `320.01.XXXX` (Poliçedeki sigorta acentesi/şirketi cari alt hesabı).
- KDVK 17/4-e gereği sigorta işlemleri KDV'den istisnadır, KDV hesaplanmaz.

### 4. Kod ve Ortam Kuralları
- Üretilen Python scriptleri `uv run --with openpyxl python -` mantığıyla taşınabilir ve çalıştırılabilir biçimde sunulur.
- Excel çıktılarında tüm sekmelerde sütun genişlikleri okunabilirlik için otomatik ayarlanır (Auto-fit).
