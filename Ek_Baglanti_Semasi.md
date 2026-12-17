# Ek Çizim (Elektronik): 24 V Giriş + E-Stop Kesme Elemanı + DC-DC Düşürücü

![Ek bağlantı şeması](gorseller/Ek_baglanti_semasi.png)

## Koruma elemanları

24 V girişte önce **F1 ana sigorta** (10 A, gecikmeli) bulunur. Kablolarda kısa devre olursa hat yanmadan kesilir. Gecikmeli tip seçildiği için motor kalkış akımlarında gereksiz yere atmaz. Hemen ardından gelen **ters polarite koruması** (P-MOSFET ya da Schottky diyot), sahada kablo ters takılırsa kartların yanmasını önler. **TVS diyot** (ör. SMBJ30A), motorların ve kablo endüktansının ürettiği gerilim sıçramalarını kırpar.

Motor kolu **E-Stop'a bağlı K1 kontaktöründen** geçer. Her motor koluna ayrıca **4–5 A'lik sigorta** konur, böylece bir sürücü arızalanınca diğerleri çalışmaya devam eder. Sürücü girişindeki **bulk kondansatör** kalkış akımı ihtiyacını karşılar ve hatta gerilim çökmesini azaltır. Kontrol kolu ise **F4 (2 A)** sigortadan sonra **Buck DC-DC'ye** gider. Buck'ın giriş ve çıkış kondansatörleri ile LC filtre anahtarlama gürültüsünü bastırır. Gürültüye duyarlı sensörler bir **LDO** ile ikinci kademede temiz beslenir.

### Kaynaklar
- Texas Instruments, *Best Practices for Board Layout of Motor Drivers (SLVA959)*: https://ti.com/lit/SLVA959 (Erişim: 16.12.2026)
- Analog Devices, *AN-140*: https://www.analog.com/en/resources/app-notes/an-140.html (Erişim: 16.12.2026)
