# Ek-1: Yapay Zekâ Kullanım Beyanı

| Bölüm | Kullandığım araç | Ne için kullandım | Nasıl kontrol ettim | Neyi değiştirdim / yanlış buldum |
|---|---|---|---|---|
| A1 | Claude (Anthropic) | Şartnamedeki ilgili maddeleri bulup başlıklara göre özetlemek | Her maddeyi şartname PDF'indeki (v1.5) madde numarasıyla tek tek karşılaştırdım | Değişiklik yapmadım |
| A2 | - | README'yi ve commit'leri kendim yaptım | - | - |
| B1 | Claude (Anthropic) | Kavram açıklamalarının ve taret örneklerinin taslağı | Oriental Motor, Schneider Electric ve Engineering ToolBox kaynaklarıyla karşılaştırdım | Değişiklik yapmadım |
| B2 | Claude (Anthropic) | LDO/Buck, topraklama ve E-Stop araştırmasının taslağı ve karşılaştırma tablosu | TI SLVA959, ADI AN-140 ve Schneider stop kategorisi sayfalarından kontrol ettim; LDO kayıp hesabını kendim yeniden yaptım | Değişiklik yapmadım |
| B3 | Claude (Anthropic) | Hesap adımlarının yazımı | Üç hesabı hesap makinesiyle bağımsız olarak tekrar yaptım (1,77 N·m / 3,53 N·m; 148,2 W / 6,18 A; 13,1 cm) | Değişiklik yapmadım |
| B4 | Claude (Anthropic) | Arıza nedenleri ve ölçüm önerileri için taslak | B1/B2'deki kaynaklarla tutarlılığını kontrol ettim | Değişiklik yapmadım |
| A3 / Ek çizim | Claude (Anthropic) + Graphviz | Blok şemaların çizimi | E-Stop'un motor hattını kestiğini ve kontrol hattının bağımsız olduğunu şemada doğruladım | Değişiklik yapmadım |

## Doğrulanan / düzeltilen bilgi

**Doğrulanan bilgi:** B2'de geçen "IEC 60204-1'e göre Kategori 0 durdurma, aktüatörlerin enerjisinin anında kesilmesidir; Kategori 1'de önce kontrollü yavaşlanır, sonra enerji kesilir" bilgisini Schneider Electric'in sayfasından doğruladım: https://www.se.com/ca/en/faqs/FA122781 (Erişim: 16.12.2026).

**Yanlış/eksik bulunan nokta:** B3-Soru 3'ün ilk taslağında yapay zekâ, balon çapını 20–30 cm kabul edip "balon çapı şartnameden kontrol edilmeli" notu düşmüştü. Şartnameyi (2026 TR v1.5, Bölüm 5.4 ve 6) kontrol ettiğimde **balon çapının hiç belirtilmediğini** gördüm. Notu "şartnamede belirtilmemiş, tipik değer kullanıldı" olarak düzelttim ve bu konuyu A1'deki netleştirilmesi gereken noktalara ekledim. Kaynak: https://cdn.teknofest.org/media/upload/userFormUpload/2026_%C5%9Eartname_TR_v1.5_Y0WSf.pdf (Erişim: 16.12.2026).

**Bir başka kontrol:** Yapay zekâ şartnamenin sürümünü dosya adına bakarak "v1.5" diye verdi. Belgenin içindeki Versiyonlar Tablosu ise V1.4'te (23.06.2026) bitiyor. Bu tutarsızlığı A1'de belirttim.
