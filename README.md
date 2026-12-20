# DIY FUZZ PEDAL

BC547 ile tek transistörlü fuzz / distortion pedalı (5 V, true bypass).

Elimdeki parçalarla (BC547, 1N4007 diyotlar, direnç seti, 104 kondansatörler, 10k pot, 5 V adaptör) yaptığım basit bir fuzz/distortion pedalı. Tek transistörlü, kolay kurulur, pil yerine 5 V DC adaptörle çalışıyor. 3PDT ayak anahtarıyla true bypass ve durum LED'i var.

![Şema](docs/fuzz_pedal_sema.png)

Vektör (SVG) hali: [docs/fuzz_pedal_sema.svg](docs/fuzz_pedal_sema.svg) - Malzeme listesi (CSV): [hardware/BOM.csv](hardware/BOM.csv)

## Nasıl çalışır?

- **Q1 (BC547)** ortak emiter yükselticidir. R1 (300k) ve R2 (100k) bölücüsü bias verir, R4 (1k) emiter direnci DC çalışma noktasını sabitler.
- **C3 (470 µF)** emiter direncini ses sinyali için devre dışı bırakır, böylece kazanç çok yükselir (yaklaşık 35 dB).
- **C2 + R5** çıkış kuplajıdır. **D2 / D3** ters paralel diyotlar sinyali kırpar, fuzz/distortion karakteri buradan gelir.
- **RV1 (10k)** çıkış ses seviyesini ayarlar.
- **D1** adaptörü ters bağlamaya karşı korur, VCC yaklaşık 4.3 V olur.
- **SW1 (3PDT)** devreyi açıp kapatır (true bypass) ve LED'i yakar.

## Hesaplanan DC değerleri (hFE ≈ 250 için)

| Nokta | Değer |
|---|---|
| VCC | ≈ 4.3 V |
| VB | ≈ 0.9 - 1.0 V |
| VE | ≈ 0.3 V |
| IC | ≈ 0.3 mA |
| VC (kollektör) | ≈ 2.5 - 3 V |
| Toplam akım | ≈ 3 mA (LED yanıkken) |

Kurduktan sonra kollektörü multimetreyle ölç. Değer çok farklıysa R1/R2'ye bak. Her BC547'nin hFE değeri farklı olduğu için birkaç yüz mV sapma normaldir.

## Malzeme listesi (BOM)

| Ref | Değer | Açıklama | Adet |
|---|---|---|---|
| Q1 | BC547 | NPN transistör | 1 |
| D1, D2, D3 | 1N4007 | Diyot (D1 koruma, D2/D3 kırpıcı) | 3 |
| D4 | LED, kırmızı, 3 veya 5 mm | Durum göstergesi | 1 |
| R1 | 300 kΩ | Bias (üst) | 1 |
| R2 | 100 kΩ | Bias (alt) | 1 |
| R3 | 4.7 kΩ | Kollektör yükü | 1 |
| R4 | 1 kΩ | Emiter direnci | 1 |
| R5 | 2.2 kΩ | Kırpıcı seri direnç | 1 |
| R6 | 1 kΩ | LED ön direnci | 1 |
| C1 | 100 nF (104) | Giriş kuplajı | 1 |
| C2 | 100 nF (104) | Çıkış kuplajı | 1 |
| C3 | 470 µF / 6 V elektrolitik | Emiter bypass (+ emiter tarafı) | 1 |
| C4 | 100 nF (104) | Besleme filtresi (isteğe bağlı) | 1 |
| RV1 | 10 kΩ pot | Ses seviyesi (log/A tipi önerilir, lineer de çalışır) | 1 |
| SW1 | 3PDT ayak anahtarı, lehim bacaklı | True bypass + LED | 1 |
| J1, J2 | 6.35 mm mono jak | Giriş ve çıkış | 2 |
| J3 | 2.1 mm DC jak | 5 V adaptör girişi (merkez +) | 1 |
| - | Metal kutu, pot düğmesi, tel, lehim | | - |

## SW1 (3PDT) bağlantıları

| Bacak | Bağlantı |
|---|---|
| 5 | J1 ucu (giriş) |
| 6 | C1'e (devre girişi) |
| 4 | 7 numaralı bacağa tel (bypass) |
| 7 | 4 numaralı bacağa |
| 9 | RV1 orta bacağı (devre çıkışı) |
| 8 | J2 ucu (çıkış) |
| 2 | D4 LED katodu (kısa bacak) |
| 3 | GND |
| 1 | Boş |

Anahtar bir konumda 2-3, 5-6, 8-9 (efekt açık), diğerinde 1-2, 4-5, 7-8 (bypass) bağlanır. Bazı anahtarlarda yön ters olabilir, ses efekt açıkken temiz geliyorsa 4/6 ve 7/9'u yer değiştir.

## Ses ayarı için ipuçları

- Daha sert, "tırtıklı" fuzz: D2/D3'ü çıkar ya da R5'i küçült.
- Daha yumuşak kırpma: R5'i büyüt, diyot olarak 1N4148 veya germanyum dene.
- Daha az gain: C3'ü küçült ya da çıkar.
- Daha dolgun bas: C2'ye paralel 104'ler ekle.
- Gitarın volume potunu kısınca ses temizlenir. Bunun sebebi düşük giriş empedansı (≈15 kΩ), Fuzz Face türü devrelerde de görülür.

## Uyarılar

- Adaptörü bağlamadan önce çıkış voltajını ölç. Ucuz adaptörler boşta 6-7 V verebilir. 5.5 V'u geçiyorsa C3 dışındaki yerlerde 6 V'luk elektrolitikleri besleme hattına koyma.
- C3 polariteli, ters bağlama.
- Pedalı kullanmıyorsan adaptör fişini çek, bypass'ta da devre beslenmeye devam eder.
- Fuzz devreleri uğultuya yatkındır, metal kutu ve doğru GND bağlantısı yardımcı olur.

## Durum

Değerler hesaplamayla belirlendi, devre breadboard'da denendi. Ölçümler ve ses kaydı eklenecek.

## Kaynak ve lisans

Şema ve dokümantasyon Claude (Anthropic) yardımıyla hazırlandı. Lisans: [MIT](LICENSE). Forum konusu: turkrock.com, "FUZZ PEDAL YAPIMI".

**Sorumluluk reddi:** Elektronik devreleri kendi sorumluluğunda kur. LiPo pil kullanıyorsan sigorta ve düşük voltaj koruması şarttır.
