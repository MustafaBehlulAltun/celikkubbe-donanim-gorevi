# B1. Ortak Kavramlar

Her başlıkta önce kavramın kısa açıklaması, ardından 2 eksenli (yatay = pan, dikey = tilt) bir taret sisteminden bir örnek var.

---

## 1. Tork ve açısal hız

**Açıklama:** Tork, bir kuvvetin bir cismi eksen etrafında döndürme etkisidir. Birimi N·m'dir ve kuvvet × moment kolu (T = F·r) olarak hesaplanır. Açısal hız (ω) ise cismin birim zamanda ne kadar döndüğünü gösterir. Birimi rad/s ya da dev/dk'dır (rpm). Mekanik güç bu ikisinin çarpımıdır: P = T·ω. Aynı güçte tork arttıkça elde edilebilecek hız azalır.

**Taret örneği:** Tilt ekseni namluyu ve kamerayı yer çekimine karşı yukarı kaldırırken yüksek tork ister. Pan ekseni ise hedefi hızlı takip etmek için yüksek açısal hız ister (ör. 90°/s). Motor seçerken iki eksenin ihtiyacı ayrı ayrı hesaplanır.

## 2. Dişli oranı (redüksiyon) ve boşluk (backlash)

**Açıklama:** Dişli oranı, giriş milinin kaç tur attığında çıkış milinin bir tur attığını gösterir. Örneğin 1:10 bir redüksiyon, çıkıştaki torku yaklaşık 10 kat artırır (kayıplar hariç), hızı ise 10 kat düşürür. Boşluk (backlash), dişliler arasındaki küçük açıklık nedeniyle yön değiştirilince çıkış milinin bir süre boşta kalmasıdır. Yön değişiminde ölü bir bölge oluşur.

**Taret örneği:** Küçük bir motor 1:20 redüktörle taretin yatay gövdesini rahatça döndürebilir. Ancak redüktörde 0,5° boşluk varsa, taret sağdan sola dönerken namlu kısa bir an hareket etmez. 15 m'de bu yaklaşık 13 cm nişan hatası demektir (bkz. B3-Soru 3).

## 3. Step motor ve servo motor farkı

**Açıklama:** Step motor, her darbe (pulse) sinyalinde sabit bir açı kadar döner (ör. 1,8°/adım). Genellikle açık çevrim çalışır, konumu adım sayarak bilir ve geri besleme kullanmaz. Düşük hızda yüksek tork verir ama hız arttıkça torku düşer. Aşırı yükte adım kaçırabilir ve sistem bunu fark etmez. Servo motor ise bir enkoderle konumunu sürekli ölçer ve hatayı düzelten kapalı çevrim bir sürücüyle çalışır. Yüksek hızda daha fazla tork verir ve yüke tepki verebilir. Buna karşılık daha pahalıdır ve ayar (tuning) gerektirir.

**Taret örneği:** Bütçesi kısıtlı bir takım tilt ekseninde step motor kullanabilir, çünkü düşük hız ve yüksek tutma torku yeterlidir. Hızlı hedef takibi yapacak pan ekseninde ise servo motor (ya da enkoderli kapalı çevrim step motor) adım kaçırma riskini ortadan kaldırır.

## 4. Motor sürücü ve PWM sinyali

**Açıklama:** Mikrodenetleyicinin pini motoru doğrudan süremeyecek kadar az akım verir. Motor sürücü, kontrol kartından gelen düşük güçlü komutu motorun ihtiyaç duyduğu yüksek akım ve gerilime çeviren güç devresidir (H-köprüsü, MOSFET'ler). PWM (darbe genişlik modülasyonu) ise sinyali çok hızlı açıp kapatarak ortalama gücü ayarlama yöntemidir. Doluluk oranı (duty cycle) %50 ise motor, kaynak geriliminin yaklaşık yarısını ortalama gerilim olarak görür.

**Taret örneği:** Kontrol kartı 3,3 V'luk PWM ve yön sinyali üretir. 24 V'luk motor sürücü bu sinyale göre motora 0–24 V arası etkin gerilim uygular. Doluluk oranı artırıldığında taret daha hızlı döner.

## 5. Limit anahtarı ve acil durdurma (E-Stop)

**Açıklama:** Limit anahtarı, hareketli bir parça belirli bir konuma ulaştığında tetiklenen mekanik ya da optik bir sensördür. Sistemin hareket sınırını aşmasını önler ve sıfır noktası (homing) bulmak için kullanılır. E-Stop ise operatörün tehlike anında bastığı kilitlemeli kırmızı butondur. Doğru tasarlanmış bir E-Stop, yazılımdan bağımsız olarak motorlara giden enerjiyi fiziksel olarak keser.

**Taret örneği:** Tilt ekseninin üst ve alt uçlarındaki limit anahtarları, namlunun kendi gövdesine ya da yere çarpmasını engeller. Ayrıca namlunun atışa yasak alana yönelmesini de önleyebilir. E-Stop'a basıldığında röle ya da kontaktör 24 V motor hattını açar ve iki eksen birden durur.

## 6. Güç bütçesi (V-A-W)

**Açıklama:** Güç bütçesi, sistemdeki her bileşenin çektiği gerilim (V), akım (A) ve gücün (W = V × A) listelenip toplanmasıdır. Bunun amacı güç kaynağını, kabloları ve sigortaları doğru boyutlandırmaktır. Dönüştürücülerin verimi (η) hesaba katılır ve sonuca bir güvenlik payı eklenir.

**Taret örneği:** İki motor 24 V'ta 2,5'er A çekiyorsa 120 W eder. %85 verimli DC-DC dönüştürücüden beslenen 12 V/2 A kontrol hattı da 24 V tarafından yaklaşık 28 W çeker. Toplam yaklaşık 148 W olur. %25 payla en az 185 W'lık bir kaynak gerekir (bkz. B3-Soru 2).

## 7. Kablo kesiti ve sigorta seçimi

**Açıklama:** Kablo kesiti (mm² ya da AWG) taşıyabileceği akımı belirler. İnce kablo fazla akımda ısınır, yalıtımı eriyebilir ve gerilim düşümü yaratır. Uzun kablolarda gerilim düşümü de hesaba katılmalıdır. Sigorta, kablonun taşıyabileceği akımın **altında**, normal çalışma akımının ise **üstünde** seçilir. Böylece aşırı akımda kablo zarar görmeden önce devre kesilir. Burada amaç cihazdan çok kabloyu korumaktır.

**Taret örneği:** 24 V ana hat yaklaşık 6,2 A taşıyor (kalkış akımları bunun üstünde). Bu hat için en az 1,0–1,5 mm² (≈ 16–18 AWG) kablo ve 10 A gecikmeli (slow-blow) sigorta uygundur. Her motor koluna 4–5 A'lik ayrı sigortalar konursa, bir motordaki kısa devre diğer sistemleri kapatmaz.

## 8. Ağırlık merkezi ve atalet momenti

**Açıklama:** Ağırlık merkezi, cismin tüm ağırlığının etki ettiği varsayılan noktadır. Dönme ekseninden ne kadar uzaktaysa motorun yer çekimine karşı harcaması gereken statik tork o kadar büyür. Atalet momenti (J), bir cismin dönme hızındaki değişime gösterdiği dirençtir. Kütle eksenden uzaklaştıkça karesiyle artar (J = Σ m·r²). Hızlanma için gereken tork T = J·α ile bulunur.

**Taret örneği:** Namlu ve kamera tilt ekseninin önüne yığılırsa ağırlık merkezi eksenden uzaklaşır. Bu durumda motor sürekli yük altında kalır. Bunu önlemek için arkaya karşı ağırlık konabilir ya da eksen ağırlık merkezinden geçirilebilir. Pan ekseninde ağır parçalar merkeze yakın tutulursa atalet azalır ve taret hızlı yön değiştirirken daha az titrer.

---

### Kaynaklar
- Oriental Motor, *The Choice Between Servo Motors and Stepper Motors*: https://blog.orientalmotor.com/the-choice-between-servo-motors-and-stepper-motors (Erişim: 16.12.2026)
- Arrow Electronics, *Servo or Stepper: Choosing the Best Motor for the Job*: https://www.arrow.com/en/research-and-events/articles/servo-or-stepper-choosing-the-best-motor-for-the-job (Erişim: 16.12.2026)
- Schneider Electric, *What are the 3 stop categories according to EN60204-1?*: https://www.se.com/ca/en/faqs/FA122781 (Erişim: 16.12.2026)
- Engineering ToolBox, *AWG – Wire Gauge Current Ratings*: https://engineeringtoolbox.com/wire-gauges-d_419.html (Erişim: 16.12.2026)
- West Marine, *Marine Wire Size and Ampacity* (demet hâlindeki kablolarda akım düşürme): https://www.westmarine.com/WestAdvisor/Marine-Wire-Size-And-Ampacity.html (Erişim: 16.12.2026)
