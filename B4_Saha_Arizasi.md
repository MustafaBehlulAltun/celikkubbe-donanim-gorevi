# B4. Saha Arızası Senaryosu

İlk prototip: 60 cm sınırına uyan, 2 eksenli, masa üstü test.

---

## Sorun 1: Taret hızlı yön değiştirince kamera titriyor ve hedefi birkaç saniye kaçırıyor

**Olası nedenler**
1. **Mekanik rijitlik eksikliği ya da boşluk:** Kamera braketi ince veya uzun, ya da redüktörde backlash var. Ani yön değişiminde braket yay gibi salınır ve boşluk kapanırken bir darbe oluşur.
2. **Kontrol ayarı ve atalet uyumsuzluğu:** Hızlanma çok sert veriliyor (rampa yok) ya da PID kazançları yüksek. Ağır yük eksenden uzakta olduğu için atalet de büyük. Sonuçta motor hedefi aşar (overshoot) ve sistem salınım yapar.

**Ayırt etmek için ölçüm/kontrol**
Kameraya ya da brakete bir IMU (ivmeölçer/jiroskop) bağlanır ve aynı anda motorun enkoder açısı kaydedilir. Motor açısı düzgünken kamera titriyorsa sorun mekaniktir (braket ya da boşluk). Motor açısının kendisi de hedefin etrafında salınıyorsa sorun kontrol ayarındadır.

**Çözüm fikri**
Braketi kısaltıp kalınlaştırmak, üçgen destek eklemek ve kamerayı dönme eksenine yaklaştırmak. Yazılımda yamuk (trapezoid) ya da S-eğrisi hız profiliyle ivmeyi sınırlamak ve PID'yi yeniden ayarlamak.

---

## Sorun 2: İki motor aynı anda kalkış yapınca kontrol kartı resetleniyor

**Olası nedenler**
1. **Gerilim çökmesi (brown-out):** Motorların kalkış (inrush) akımı güç kaynağının ya da kabloların kapasitesini aşıyor. 24 V hat çöküyor, buna bağlı olarak DC-DC çıkışı da düşüyor ve mikrodenetleyicinin brown-out reset eşiğinin altına iniyor.
2. **Ortak toprak ve EMI kaynaklı ground bounce:** Motor akımı kontrol kartıyla aynı toprak yolunu paylaşıyor. Ani akım değişimi kartın 0 V referansını oynatıyor ya da reset pinine gürültü biniyor.

**Ayırt etmek için ölçüm/kontrol**
Osiloskopla kalkış anında iki kanal aynı anda izlenir: kontrol kartının besleme pini (5 V/3,3 V) ve 24 V hattı. Tetikleme düşen kenara ayarlanır. Besleme gerçekten eşiğin altına düşüyorsa neden 1'dir. Besleme ortalaması düzgün ama üzerinde keskin sıçramalar varsa ya da reset pininde gürültü görülüyorsa neden 2'dir.

**Çözüm fikri**
Motorlara yazılımla yumuşak kalkış (soft-start/rampa) vermek ve iki motoru birkaç yüz ms arayla kaldırmak. Motor sürücü girişine büyük bir bulk kondansatör eklemek (ör. 470–1000 µF). Kontrol kartını ayrı bir DC-DC'den beslemek ve yıldız topraklamaya geçmek.

---

## Sorun 3: E-Stop'a basılınca yazılım duruyor ama motorlar bir an daha hareket ediyor

**Olası nedenler**
1. **E-Stop yalnızca yazılıma bağlı:** Buton motor gücünü fiziksel olarak kesmiyor, sadece mikrodenetleyiciye sinyal veriyor. Yazılım durduğunda sürücü son aldığı PWM/STEP komutunu bir süre daha uyguluyor ya da sürücüdeki tampondaki komutlar bitene kadar hareket sürüyor.
2. **Kalan enerji ve atalet:** E-Stop gücü kesse bile sürücünün giriş kondansatörlerinde depolanan enerji motoru kısa bir süre besliyor. Ayrıca dönen kütlenin ataleti nedeniyle motor serbest dönüyor, frenleme yok.

**Ayırt etmek için ölçüm/kontrol**
E-Stop'a basıldığı an osiloskopla iki sinyal izlenir: motor sürücüsünün 24 V giriş pini ve motor faz gerilimi/akımı. 24 V hiç kesilmiyorsa sorun 1'dir (donanımsal kesme yok). 24 V düşüyor ama kondansatör deşarjı boyunca motor akımı sürüyorsa ya da akım sıfırken mil dönmeye devam ediyorsa sorun 2'dir (kalan enerji ya da atalet).

**Çözüm fikri**
E-Stop'u motor güç hattındaki NC kontaklı bir kontaktör/röle zincirine bağlamak (donanımsal Kategori 0 kesme). Aynı anda sürücülerin ENABLE pinini de donanımsal olarak pasif yapmak. Atalet sorununu çözmek için dinamik frenleme (motor sargılarını kısa devre ederek frenlemek) ya da mekanik fren eklemek.

---

### Kaynaklar
- Texas Instruments, *Best Practices for Board Layout of Motor Drivers (SLVA959)*: https://ti.com/lit/SLVA959 (Erişim: 16.12.2026)
- Schneider Electric, *Stop Category 0, 1, 2 farkı*: https://www.se.com/ng/en/faqs/FA225420 (Erişim: 16.12.2026)
- Kollmorgen, *Stop / Emergency Stop / Emergency Off*: https://webhelp.kollmorgen.com/kas4.02/Content/UsersManual/Emergency%20Stop.htm (Erişim: 16.12.2026)
