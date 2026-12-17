# B2. Alan Araştırması: Seçenek 2 (Elektronik, Güç Dağıtımı ve PCB)

**Senaryo:** 24 V motor sürücüleri ile 5 V / 12 V kontrol kartları aynı sistemde çalışıyor.

---

## 1. LDO ile Buck DC-DC dönüştürücü farkı ve ısı/verim hesabı

**LDO (Low Dropout, doğrusal regülatör):** Giriş ile çıkış arasına seri bağlı bir transistör, fazla gerilimi üzerinde **ısı olarak harcar**. Yük akımının tamamı bu transistörden geçer. Bu nedenle kayıp gücü şöyledir:

```
P_kayıp = (V_giriş − V_çıkış) × I_çıkış
η (yaklaşık) = V_çıkış / V_giriş
```

Avantajları: basit, ucuz, az parçalı, çıkışı çok temiz (anahtarlama gürültüsü yok). Dezavantajı: giriş ile çıkış arasındaki fark büyüdükçe verim düşer ve ısınma artar.

**Buck (düşürücü anahtarlamalı dönüştürücü):** Bir MOSFET yüksek frekansta (yüzlerce kHz) açılıp kapanır. Bobin ve kondansatör bu darbeleri düzgün bir DC gerilime çevirir. Enerji yakılmak yerine depolanıp aktarıldığı için verim genellikle **%85–95** arasındadır. Dezavantajları: daha çok parça gerektirir, anahtarlama gürültüsü (EMI) üretir, çıkışta küçük bir dalgalanma (ripple) olur ve PCB yerleşimi kritiktir.

**Örnek hesap: 24 V'tan 5 V / 0,5 A üretmek**

| | LDO | Buck (η = %90) |
|---|---|---|
| Çıkış gücü | 5 V × 0,5 A = 2,5 W | 2,5 W |
| Giriş gücü | 24 V × 0,5 A = 12 W | 2,5 / 0,9 = 2,78 W |
| Isıya giden kayıp | (24 − 5) × 0,5 = **9,5 W** | 2,78 − 2,5 = **0,28 W** |
| Verim | 5 / 24 ≈ **%21** | **%90** |

9,5 W'lık bir kayıp, büyük bir soğutucu olmadan LDO'yu birkaç saniyede termal korumaya sokar. Örneğin SOT-223 paketinde θJA ≈ 60 °C/W alınırsa sıcaklık artışı 9,5 × 60 ≈ 570 °C olur. Bu fiziksel olarak mümkün değildir. **Sonuç:** 24 V → 5 V/12 V ana dönüşüm için Buck kullanılmalıdır. LDO ise Buck çıkışından sonra (ör. 5 V → 3,3 V, düşük akım), gürültüye duyarlı sensör ya da analog devreleri temiz beslemek için ikinci kademe olarak uygundur.

## 2. Yüksek akımlı motor hattı ile kontrol hattının topraklama ve EMI ayrımı

**Sorun:** Motor akımı amperler seviyesindedir ve PWM nedeniyle çok hızlı değişir (yüksek di/dt). Bu akım kontrol kartıyla aynı toprak yolunu paylaşırsa, bakır yolun direnci ve endüktansı üzerinde gerilim düşer. Böylece kontrol kartının "0 V" referansı zıplar (ground bounce). Sonuçta mikrodenetleyici reset atar, ADC okumaları bozulur ya da haberleşme (UART/CAN) hata verir.

**Alınacak önlemler:**
- **Yıldız (star) topraklama / tek nokta bağlantı:** Güç toprağı (PGND) ile sinyal toprağı (AGND/DGND) ayrı yollarla çekilir ve yalnızca tek bir noktada birleştirilir. Bu nokta genellikle güç girişinin ya da ana bulk kondansatörün yanıdır. Motor akımı böylece kontrol devresinin toprağından geçmez.
- **PCB bölümlendirme:** Kartta güç katı (sürücü, MOSFET, akım şöntü), dijital kat ve analog kat fiziksel olarak ayrı bölgelere yerleştirilir. Hassas sinyal yolları güç bölgesinin altından ya da yanından geçirilmez.
- **Akım döngülerini küçük tutmak:** Yüksek akım yolları kısa ve geniş olur. Bulk ve seramik kondansatörler sürücünün besleme pinlerine olabildiğince yakın konur. Mümkünse kesintisiz bir toprak düzlemi (ground plane) kullanılır.
- **Kablolama:** Motor kabloları bükümlü (twisted) çekilir, mümkünse ekranlı olur ve sinyal kablolarından ayrı demetlerde taşınır. Güç girişi ile motor çıkış konnektörleri kartın farklı kenarlarına konur.
- **Filtreleme:** Kontrol kartı beslemesinin girişine ferrit boncuk ve LC filtre eklenir. Gerekirse sinyal hatları optokuplör ya da izolatörle galvanik olarak ayrılır.

## 3. Donanımsal E-Stop ile yazılımsal durdurma arasındaki güvenlik farkı

**Yazılımsal durdurma:** Butona basıldığında mikrodenetleyici bunu bir giriş olarak okur ve motor sürücülere "dur" komutu (PWM = 0) gönderir. Bu yöntem **zincirdeki her halkanın çalışmasına bağlıdır**. Yazılım donarsa, döngü gecikirse, bir sürücü arızalanırsa (ör. MOSFET kısa devre olursa) ya da kablo koparsa motor durmayabilir. Ayrıca komutun işlenmesi milisaniyeler sürer ve o sırada motorlar hareket etmeye devam eder.

**Donanımsal E-Stop:** Buton, motor güç hattındaki bir **röle ya da kontaktörün bobin devresine seri** bağlanır. Basıldığında bobinin enerjisi kesilir, kontaklar açılır ve motor sürücülerine giden 24 V **fiziksel olarak** kesilir. Yazılım tamamen çökmüş olsa bile bu çalışır.

İyi tasarım için temel ilkeler:
- **Normalde kapalı (NC) kontak ve fail-safe mantık:** Kablo koparsa ya da bağlantı gevşerse sistem durmalıdır, çalışmaya devam etmemelidir.
- **Kilitlemeli buton:** Bırakıldığında sistem kendiliğinden yeniden başlamamalıdır. Tekrar başlatmak ayrı bir "reset/başlat" adımı gerektirmelidir.
- **Kontrol kartının açık kalması:** Kontrol kartı genellikle enerjili bırakılır. Böylece durum kaydı ve telemetri sürer ve yazılım E-Stop durumunu ayrı bir girişten okuyarak kendini de "durdu" durumuna alır.
- **Durdurma kategorileri:** IEC 60204-1'e göre **Kategori 0**, aktüatörlerin enerjisinin anında kesilmesidir (kontrolsüz duruş). **Kategori 1**'de önce kontrollü olarak yavaşlanır, sonra enerji kesilir. **Kategori 2**'de ise enerji kesilmez. Küçük bir taret için donanımsal kontaktörle yapılan Kategori 0 en basit ve en güvenilir çözümdür.
- **Kalan enerji:** Sürücülerin giriş kondansatörleri, enerji kesildikten sonra kısa bir süre motoru besleyebilir. Ayrıca dönen kütlenin ataleti vardır. Bu yüzden E-Stop sonrasında "bir an daha hareket" görülebilir (bkz. B4). Gerekirse fren direnci, dinamik frenleme ya da mekanik fren eklenir.

---

## Karşılaştırma tablosu

| Konu | Seçenek A | Seçenek B | Taret için tercih |
|---|---|---|---|
| **Gerilim düşürme** | LDO: basit, temiz çıkış, 24 → 5 V'ta verim ≈ %21, büyük ısı | Buck: verim %85–95, az ısı, gürültü üretir, yerleşimi kritik | **Ana hatta Buck**, hassas sensöre ikinci kademe LDO |
| **Topraklama** | Ortak, tek toprak yolu: kolay ama ground bounce ve reset riski | Yıldız toprak ve bölümlendirilmiş PCB: biraz daha fazla tasarım emeği, düşük gürültü | **Yıldız toprak + ayrı güç/sinyal bölgeleri** |
| **Durdurma** | Yazılımsal: esnek, kontrollü yavaşlama, ancak yazılım/sürücü arızasında çalışmaz | Donanımsal (röle/kontaktör): yazılımdan bağımsız, fail-safe, Kategori 0 | **Donanımsal E-Stop zorunlu**, yazılım ek olarak durumu izler |

---

### Kaynaklar
- Analog Devices, *AN-140: Basic Concepts of Linear Regulator and Switching Mode Power Supplies*: https://www.analog.com/en/resources/app-notes/an-140.html (Erişim: 16.12.2026)
- Texas Instruments, *LDO Basics / Tips and tricks (SLUP415)*: https://ti.com/lit/pdf/slup415 (Erişim: 16.12.2026)
- Texas Instruments, *Best Practices for Board Layout of Motor Drivers (SLVA959)*: https://ti.com/lit/SLVA959 (Erişim: 16.12.2026)
- Texas Instruments, *DRV8316 veri sayfası, yerleşim önerileri (PGND/AGND ayrımı)*: https://ti.com/document-viewer/lit/html/SLVSF16B (Erişim: 16.12.2026)
- Schneider Electric, *Stop Category 0, 1, 2 farkı (EN/ISO 13850, EN 60204-1)*: https://www.se.com/ng/en/faqs/FA225420 (Erişim: 16.12.2026)
- Kollmorgen, *Stop / Emergency Stop / Emergency Off (IEC 60204, ISO 13850)*: https://webhelp.kollmorgen.com/kas4.02/Content/UsersManual/Emergency%20Stop.htm (Erişim: 16.12.2026)
