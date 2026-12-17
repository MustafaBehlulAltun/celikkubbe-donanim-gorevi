# A3. Güç ve Emniyet Blok Şeması (isteğe bağlı)

![A3 güç ve emniyet blok şeması](gorseller/A3_guc_emniyet_semasi.png)

## Kutuların açıklaması

- **Şebeke 220 VAC:** Yarışma alanında verilen priz. Bütün sistemin enerjisi buradan gelir.
- **Ana şalter + sigorta:** Sistemi elle tamamen kapatmayı sağlar ve AC tarafındaki kısa devrelere karşı korur.
- **AC-DC güç kaynağı (24 V / 240 W):** Şebeke gerilimini motorların ve kontrol hattının kullanacağı 24 V DC'ye çevirir.
- **Harici E-Stop butonu (NC, kilitlemeli):** Normalde kapalı kontağı kontaktör bobinine seri bağlıdır. Basıldığında bobinin enerjisi kesilir. Kilitlemeli olduğu için bırakılınca sistem kendi kendine yeniden başlamaz.
- **Kontaktör / güç rölesi:** 24 V motor hattını açıp kapatan güç anahtarıdır. **E-Stop'a basıldığında enerji tam olarak bu noktada (kontaktör ile motor sürücüleri arasında) kesilir.**
- **Motor sürücüleri (x2):** Kontrol biriminden gelen PWM/yön sinyallerine göre motorlara akım verir. E-Stop sonrası girişlerinde gerilim kalmaz.
- **Pan + Tilt motorları:** Taretin yatay ve dikey eksenlerini döndüren aktüatörlerdir.
- **DC-DC düşürücü (24 → 12 V / 5 V):** Kontrol kartını, kamerayı ve sensörleri besler. E-Stop'tan bağımsız bir hatta olduğu için E-Stop sonrasında da çalışmaya devam eder.
- **Kontrol birimi:** E-Stop durumunu ayrı bir girişten okur ve yazılımı da "durdu" durumuna alır. Kayıt ve telemetri kesilmez.

**Tasarım notu:** E-Stop kontrol birimini değil, **motor güç hattını** keser. Yazılım donsa bile motorlar durur. Kablo koparsa NC kontak açılmış gibi davranır ve sistem güvenli tarafta kalır (fail-safe).

### Kaynaklar
- Schneider Electric, *EN 60204-1 durdurma kategorileri*: https://www.se.com/ca/en/faqs/FA122781 (Erişim: 16.12.2026)
- Kollmorgen, *Stop / Emergency Stop / Emergency Off*: https://webhelp.kollmorgen.com/kas4.02/Content/UsersManual/Emergency%20Stop.htm (Erişim: 16.12.2026)
