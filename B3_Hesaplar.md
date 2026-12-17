# B3. Kısa Hesap Soruları

> Bütün hesaplarda SI birimleri kullanıldı. Yer çekimi ivmesi **g = 9,81 m/s²** alındı.

---

## Soru 1: Statik tork ve motor-redüktör seçimi

**Verilenler**
- Kütle: m = 1,5 kg
- Ağırlık merkezinin dönme eksenine uzaklığı: r = 12 cm = **0,12 m** (cm → m: 12 / 100)
- g = 9,81 m/s²
- Emniyet katsayısı: SF = 2

**Formül**

Kol yatay konumdayken yer çekimi kuvveti kola dik etki eder. Tork en büyük değerini bu konumda alır:

```
F = m · g
T = F · r = m · g · r
```

**Çözüm**

```
F = 1,5 kg × 9,81 m/s² = 14,715 N
T = 14,715 N × 0,12 m = 1,7658 N·m ≈ 1,77 N·m
```

Emniyet katsayısıyla:

```
T_gerekli = SF × T = 2 × 1,7658 = 3,5316 N·m ≈ 3,53 N·m
```

**Sonuç:** Statik tork yaklaşık **1,77 N·m**. Motor-redüktör ikilisinin çıkış milinde en az **3,53 N·m** sürekli tork vermesi gerekir.

*Not:* g = 10 m/s² alınsaydı T = 1,80 N·m ve T_gerekli = 3,60 N·m olurdu. Bu hesap yalnızca statik yükü kapsar. Taret hızlanırken atalet momentinden gelen dinamik tork (T = J·α) da eklenmelidir. Emniyet katsayısının bir kısmı bu payı karşılar.

---

## Soru 2: Güç bütçesi ve güç kaynağı seçimi

**Verilenler**
- 2 adet motor, her biri 24 V ve 2,5 A
- 12 V / 2 A kontrol-sensör hattı, 24 V hattan %85 verimli bir DC-DC düşürücüyle besleniyor
- Güvenlik payı: %25

**Formüller**

```
P = V · I
P_giriş = P_çıkış / η
I = P / V
```

**Adım 1: Motor gücü**

```
P_motor = 2 × (24 V × 2,5 A) = 2 × 60 W = 120 W
```

**Adım 2: Kontrol hattının 24 V taraftan çektiği güç**

```
P_12V_çıkış = 12 V × 2 A = 24 W
P_12V_giriş = 24 W / 0,85 = 28,24 W   (DC-DC kaybı ≈ 4,24 W, ısıya dönüşür)
```

**Adım 3: Toplam güç ve 24 V hattan çekilen akım**

```
P_toplam = 120 W + 28,24 W = 148,24 W ≈ 148,2 W
I_24V   = 148,24 W / 24 V = 6,18 A
```

**Adım 4: %25 güvenlik payı**

```
P_kaynak ≥ 148,24 × 1,25 = 185,3 W
I_kaynak ≥ 6,18 × 1,25 = 7,72 A
```

**Sonuç ve seçim**
- Tam yükte toplam güç: **≈ 148,2 W**
- 24 V hattan çekilen akım: **≈ 6,18 A**
- Gereken kaynak: **en az 185 W / 7,7 A**. Piyasada yaygın olan standart değer **24 V, 200 W (≈ 8,3–8,8 A)** ya da bir üst seviye olan **24 V, 240 W (10 A)** bir AC-DC SMPS seçilir.

**Gerekçe:** 200 W'lık kaynak hesaplanan 185 W'ın üstünde kalıyor. Ancak motorlar kalkış anında nominal akımlarının birkaç katını çekebilir. Bu yüzden ya kaynağın tepe akım (peak) kapasitesine bakılmalı ya da 240 W seçilmelidir. Sahada 220 VAC verildiği için kaynağın girişi 220–240 VAC olmalıdır. Kaynakta kısa devre ve aşırı akım koruması bulunmalıdır.

---

## Soru 3: Backlash kaynaklı sapma

**Verilenler**
- Boşluk açısı: θ = 0,5°
- Hedef mesafesi: L = 15 m

**Formül**

Derece radyana çevrilir:

```
θ(rad) = θ(°) × π / 180 = 0,5 × 3,1416 / 180 = 0,008727 rad
```

Hedefteki sapma:

```
s = L · tan(θ) ≈ L · θ   (küçük açılarda tan θ ≈ θ)
```

**Çözüm**

```
s = 15 m × 0,008727 = 0,1309 m ≈ 13,1 cm
```

(tan ile hesaplanınca 0,13090 m çıkıyor, aradaki fark ihmal edilebilir.)

**Sonuç:** 0,5° boşluk, 15 m mesafede yaklaşık **13 cm** sapma yaratır.

**Balon hedefler için kritik mi?** **Evet, kritik.** Tipik bir parti balonunun çapı yaklaşık 20–30 cm'dir. 13 cm sapma, balonun yarıçapı kadar ya da ondan büyüktür. Üstüne nişan hatası, mermi dağılımı ve hareketli hedef gecikmesi eklendiğinde isabet ihtimali belirgin şekilde düşer. Ayrıca boşluk her yön değiştirmede ortaya çıktığı için hata sabit değildir, kalibrasyonla sıfırlanamaz. Çözüm olarak düşük boşluklu redüktör (ör. harmonik dişli ya da planet), anti-backlash dişli, kayış-kasnak aktarımı veya namlu tarafına konan bir enkoderle kapalı çevrim kontrol kullanılabilir.

*Not:* 15 m, şartnamedeki en uzak atış mesafesidir **[4.1], [6.1]**. Video Yetenek 2'de de 15 m'deki balon isteniyor **[2.4.4.1]**. Ancak **balon çapı şartnamede belirtilmemiş**. Burada kullanılan 20–30 cm, standart parti balonları için tipik bir değerdir ve netleştirilmesi gerekir (bkz. A1, Bölüm 7).

---

### Kaynaklar
- Hesaplar temel mekanik ve elektrik formüllerine dayanıyor (T = F·r, P = V·I, η = P_çıkış/P_giriş, s = L·tanθ).
- Analog Devices, *AN-140: Basic Concepts of Linear Regulator and Switching Mode Power Supplies*: https://www.analog.com/en/resources/app-notes/an-140.html (Erişim: 16.12.2026)
