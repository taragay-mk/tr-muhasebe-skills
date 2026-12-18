---
name: luca-fis-aktarim
description: Luca MMP Excel'den Fiş Aktarımı için standart 14 sütunlu (A:N) Fiş Aktarım Şablon sözleşmesi, zorunlu muhasebe değişmezleri ve dışa aktarım uyumluluk kuralları.
---

# Luca Fiş Aktarım Şablonu (14 Sütun, `A:N`)

Luca MMP *"Fiş İşlemleri > Fiş Aktar (Excel)"* ekranına aktarılmak üzere üretilen tüm mahsup fişi Excel (`.xlsx`) dosyaları için kanonik 14 sütunlu şema ve doğrulama kuralları.

## 1. Sekme ve Sütun Yapısı (`A:N`)

- **Sekme Adı:** `Fiş Aktarım Şablon`
- **Sütun Sayısı:** Kesinlikle **14 sütun (`A:N`)**.

| Sütun | Başlık | Kural / Not |
|---|---|---|
| `A` | `Fiş No` | Fiş numarası |
| `B` | `Fiş Tarihi` | `Evrak Tarihi` ile birebir aynı olmalıdır |
| `C` | `Fiş Açıklama` | Genel fiş açıklaması |
| `D` | `Hesap Kodu` | Tekdüzen Hesap Planı (THP) yaprak hesap kodu |
| `E` | `Evrak No` | **Tek fişte tek `Evrak No`** (tüm satırlarda aynı değer) |
| `F` | `Evrak Tarihi` | `Fiş Tarihi` ile birebir aynı olmalıdır |
| `G` | `Detay Açıklama` | Satır detayı |
| `H` | `Borç` | Sayısal borç tutarı (TL) |
| `I` | `Alacak` | Sayısal alacak tutarı (TL) |
| `J` | `Miktar` | Miktar (yoksa boş) |
| `K` | `Belge Türü` | Tüm satırlarda **`"MF"`** (Mahsup Fişi) |
| `L` | `Para Birimi` | **Kur değerleme fişlerinde boş bırakılır** |
| `M` | `Kur` | **Kur değerleme fişlerinde boş bırakılır** |
| `N` | `Döviz Tutar` | **Kur değerleme fişlerinde boş bırakılır** |

## 2. Zorunlu Değişmezler

- **`Belge Türü`:** Tüm satırlarda `"MF"`.
- **Tek Evrak Numarası:** Bir fiş içindeki tüm satırlar tek ve aynı `Evrak No` değerini taşır.
- **Tarih Eşitliği:** Her satırda `Fiş Tarihi == Evrak Tarihi`.
- **Denge Kontrolü:** `Decimal` hassasiyetiyle `toplam(Borç) == toplam(Alacak)` doğrulanmadan dosya üretilmez / aktarılmaz.
- **Kur Farkı Hesapları (VUK md. 280):** Kambiyo Kârları **`646.01.0001`**, Kambiyo Zararları **`656.01.0001`**.
- **Kur Değerleme Fişleri (`L:N`):** `Para Birimi`, `Kur` ve `Döviz Tutar` hücreleri boş bırakılır.

## 3. `.xlsx` Uyumluluk Notu

- Hücre biçimlendirme tercihleri (`0.0` ile boş hücre, `datetime.date` ile `GG/AA/YYYY` metin tarihi) hedef dışa aktarıcı / Luca içe aktarım şablonu beklentisiyle eşleşecek şekilde korunmalıdır.
- Araçlar arası çıktı tutarlılığını bozmamak için ilgili dışa aktarıcının mevcut tarih/sayı biçimi doğrulama testleri olmadan değiştirilmemelidir.
