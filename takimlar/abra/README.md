# Engelsiz Rota | ABRA Gem

Engelsiz Rota, görme engelli bireylerin kaldırımda yürürken önlerindeki engelleri fark etmelerine yardımcı olmak için geliştirdiğimiz bir prototip. T3 Gemstone O1 üzerinde çalışan v04 modelimiz, kamera görüntüsünden zemin türlerini ve göreli derinliği tahmin ediyor. Sistem bu bilgileri kullanarak anlık yön önerisini ekranda gösteriyor.

## Problem ve kullanım senaryosu

Kaldırımın ortasına bırakılmış bir sandalye, yürüyüş yolunu daraltabilir. Sandalyenin bir yanında araç yolu, diğer yanında çim varsa hangi tarafta yürünebilir alan kaldığını belirlemek gerekir. Engelsiz Rota bu soruya kameranın gördüğü yakın çevre için yanıt arıyor.

Model her pikseli sekiz sınıftan birine ayırıyor. Sistem bu sınıfları, göreli derinliği ve kartın IMU sensöründen aldığı eğim bilgisini birleştirerek kuş bakışı bir harita oluşturuyor. DWA (Dynamic Window Approach) algoritması olası hareketleri karşılaştırıyor. Arayüzde düz ilerleme, hafif sola yönelme veya durma gibi öneriler gösteriliyor.

**Bir sonraki hedefimiz** bu önerileri “Hafif sağa yönelin” ve “Önünüzde engel var” gibi kısa sesli uyarılara dönüştürmek. Mevcut prototipte sesli yönlendirme yok. Sistemin görme engelli kullanıcılarla yürüyüş güvenliği henüz doğrulanmadı.

### İşlemleri neden kartta yapıyoruz?

- **Gecikme:** Karar kameradan ortalama ~230 ms sonra çıkıyor. Görüntüyü buluta gönderip yanıt beklemek, hareket eden bir araçta bu süreyi ağ koşullarına bağlı ve öngörülemez hâle getirir.
- **Bağlantı:** Kaldırım, park ve kampüs gibi ortamlarda mobil bağlantı kesintili olabilir. Sistem internetsiz çalışır.
- **Gizlilik:** Görüntü analizi kartta gerçekleşir. Yön önerisi üretmek için kamera görüntüsünü bir sunucuya göndermek gerekmez.
- **Güç ve maliyet:** Model kartın C7x/MMA hızlandırıcısında çalışır. Ek bir hesaplama cihazı gerekmez.

## Donanım düzeneği

| Bileşen | Model / bağlantı | Kullanım |
|---|---|---|
| Kart | T3 Gemstone O1 (TI AM67A / J722S) | Tüm çıkarım ve karar |
| Kamera | Arducam AR0234 global shutter, USB 3.0 (UVC), `/dev/video2`, 960×600 YUYV 30 FPS | Modelin girdisi |
| IMU | Kart üstü ICM-20948, SPI (`/dev/spidev0.3`) | Zemin eğimi (yerçekimi yönü), eğim limiti |
| Kart LED'i | `/sys/class/leds` | Otonom kayıt durumu (yanıp sönüyor = kayıt sürüyor) |
| Monitör (isteğe bağlı) | HDMI, `kmssink` ile masaüstü olmadan | Demo sırasında canlı panel |
| Güç | Harici batarya | Saha testinde kartın güç kaynağı |

Kamera, yürüyüş yolunu ve yakın zemini görecek şekilde öne ve hafif aşağı bakacak biçimde tutulur.

![Önde soldan sağa Arducam kamera, batarya ve T3 Gemstone O1 kartı. Arkada canlı yön önerisini gösteren monitör.](docs/duzenek.jpg)

*Demo çekimindeki donanım düzeneği. Önde soldan sağa kamera, harici batarya ve kart yer alıyor.*

## Kurulum ve çalıştırma

Referans ortam: T3 Gemstone OS Minimal v2026.1 (Ubuntu 22.04) + t3-gem-o1-edgeai 11.0.

Kurulum tamamlandıktan sonra uygulama internet bağlantısı olmadan çalışmalıdır.

```bash
# Kurulum (requirements.txt, apt.txt, varsa model dosyalarının indirilmesi ve kurulum.sh)
# Ek Python ya da sistem paketi gerekmez: numpy, opencv ve TIDL destekli onnxruntime referans ortamda hazır gelir.
# Model dosyaları (model/model_v04.onnx ve TIDL derlemesi model/artifacts/) repoda; indirme yok, kurulum.sh yok.
git clone https://github.com/Furkann5454/challenge-01.git
cd challenge-01
pip install -r takimlar/abra/requirements.txt      # dosya boş: ek paket yok

# Uygulamayı çalıştırma (kamera ve IMU bağlı kartta, repo kök dizininden; TIDL için root gerekir)
sudo python3 takimlar/abra/src/kart_dwa_otonom.py --sure 90          # 90 sn otonom kayıt -> takimlar/abra/src/otonom/
sudo python3 takimlar/abra/src/kart_dwa_canli.py                     # canlı web paneli: http://<kart-ip>:8095
sudo bash takimlar/abra/src/hdmi_baslat.sh                           # canlı paneli HDMI monitörde göster
sudo python3 takimlar/abra/src/kart_dwa_test.py --video kayit.avi    # kayıtlı bir videoyu aynı hattan geçir
sudo bash takimlar/abra/src/otonom_kur.sh                            # isteğe bağlı: her açılışta 90 sn otonom kayıt servisi

# test-seti/ ile değerlendirme (repo kök dizininden; degerlendir.sh'ı çalıştırır)
sudo python3 olcum/calistir.py --takim abra
```

Notlar:
- **Kartı HDMI kablosu takılıyken açmayın.** Denemelerimizde kart monitör takılıyken açıldığında TIDL başlamadı (`IPC: ERROR: Unable to create TX channels for CPU [c7x_2]`). Kök nedeni bilmiyoruz (2 başarısız, 1 başarılı açılış gözlendi). Doğru sıra: kartı monitörsüz açın, açıldıktan sonra HDMI'yi takın. `hdmi_baslat.sh` C7x kanalını denetler ve kanal yoksa bunu söyleyip çıkar.
- Kartta TIDL hızlandırıcısını kullanmak için değerlendirmeyi `sudo` ile başlatın. `sonuc.json` içindeki `ek_metrikler.hizlandirici_kullanildi` değeri TIDL kullanıldığında `1`, yalnızca CPU kullanıldığında `0` olur.
- Uygulamanın seçenekleri ve kayıt biçimi: [`src/README.md`](src/README.md).

## Model

- **Mimari:** Engelsiz Rota v04, ImageNet üzerinde önceden eğitilmiş bir MobileNetV2 omurgası ve FPN kullanır. Modelin iki çıkışından biri 8 sınıflı segmentasyon, diğeri göreli ters derinlik tahmini üretir. 2,27 M parametre, giriş 512×320 RGB. TIDL uyumu için yalnızca Conv, ReLU, Add, 2'nin katı Resize ve ArgMax kullanılır (ReLU6 yerine ReLU).
- **Model biçimi:** ONNX (opset 11) + TIDL derlemesi (16 bit).
- **Model dosyaları:** [`model/model_v04.onnx`](model/model_v04.onnx) (8,7 MB), TIDL derlemesi [`model/artifacts/`](model/artifacts/) (6,3 MB), girdi/çıktı tanımı [`model/model_bilgisi.json`](model/model_bilgisi.json). Repo dışında dosya yok.
- **Görev türü:** Anlamsal segmentasyon (8 zemin sınıfı) + göreli monoküler derinlik. Derinlik çıktısı 2B haritada kullanılır; test setinde derinlik etiketi olmadığı için değerlendirme segmentasyon üzerinden yapılır.
- **Başarım metriği ve gerekçesi:** **mIoU** (sınıf başına kesişim/birleşim oranlarının ortalaması, 255 = yok sayılan pikseller hariç). Zemin sınıflarının piksel payları çok dengesiz (engel %45, çukur %0,2). Piksel doğruluğu büyük sınıflarca domine edilir ve çukur, su, kaldırım kenarı gibi küçük ama tehlikeli sınıfları kaçıran bir modeli iyi gösterir. mIoU her sınıfa eşit ağırlık verdiği için bu sınıfların başarısını doğrudan yansıtır. Piksel doğruluğu ve sınıf başına IoU `ek_metrikler` içinde ayrıca raporlanır.
- **Eğitim verisi:** Beş kaynaktan toplam 12.876 kare kullandık. Bunların 10.618’i eğitim, 2.258’i doğrulama için ayrıldı. Açık veri setlerinin etiketlerini [sekiz ortak sınıfa](docs/veri_seti/esleme_tablosu.md) eşledik. İki kampüs kaydından seçilen görüntülerde model ön etiketleri CVAT’ta gözden geçirildi. Belirsiz pikseller 255 ile gösterilir.

  | Kaynak | Kare | İçerik | Lisans |
  |---|---|---|---|
  | SANPO (Google Research) | 7.037 | Yaya bakış açısından kaldırım ve şehir içi, segmentasyon + derinlik | CC BY 4.0 |
  | GOOSE | 4.150 | Arazi ve doğal zemin | CC BY-SA 4.0 |
  | RTK (Road Traversing Knowledge) | 701 | Asfalt, parke ve toprak yollar | CC BY 4.0 |
  | Cracks and Potholes in Road Images (DNIT) | 795 | Çukurlu yol yüzeyleri | CC BY 4.0 |
  | Kampüs (takımın kendi kaydı) | 193 | Yarışma ortamına benzer kampüs yolları | MIT (bu repo) |

  Sınıf dağılımı ve kaynak istatistikleri: [`docs/veri_seti/ISTATISTIK.md`](docs/veri_seti/ISTATISTIK.md), atıflar: [`docs/veri_seti/LISANSLAR.md`](docs/veri_seti/LISANSLAR.md).
- **Test verisi:** [014 kampüs kaydından 197 kare](test-seti/) ve aynı boyutta segmentasyon maskeleri (960 × 600 piksel). Ekip kayıtlarına göre 014, v04 eğitiminde kullanılmadı. Maskelerin başlangıç noktası v04 tahminleridir. 118 maske CVAT’ta düzeltildi, 79 maske V2 ile aynı kaldı. Bu nedenle modelle ölçülen uyum bağımsız başarı tahmini olarak yorumlanmamalıdır. [Kare kaynakları ve maske durumları](docs/test_seti_kaynaklari.csv)
- **Eğitim süreci:** PyTorch 2.5.1, tek RTX 3090, 80 epoch (~45 dk), AdamW (lr 1e-3, ağırlık çürümesi 1e-4, 2 epoch ısınmadan sonra kosinüs azalma), batch 32. Kayıp: sınıf ağırlıklı çapraz entropi (su, kaldırım kenarı ve çukur ×10) + 0,5 × derinlik kaybı (yalnızca derinlik etiketi olan SANPO kareleri). Kampüs kareleri 10 kez tekrarlanır. Artırma: rastgele kırpma, yatay çevirme, renk oynatma. En iyi model 79. epoch. Betikler ve ayarlar: [`training/`](training/), eğitim günlüğü ve sınıf başına sonuçlar: [`training/sonuclar_v04/`](training/sonuclar_v04/).
- **Hızlandırıcıya derleme:** TI edgeai-tidl-tools 11_00_06_00 (AM67A, SDK 11.0) ile PC'de derlendi: 16 bit tam sayı, doğrulama bölümünden 12 kalibrasyon görüntüsü, 5 kalibrasyon tekrarı. Derlemeden sonra aynı görüntüler float ONNX modeli ve TIDL emülasyonundan geçirilip karşılaştırıldı: sınıf haritası uyuşması %99,73, derinlik korelasyonu 0,9994. Betik ve günlükler: [`training/tidl_derleme/`](training/tidl_derleme/).
- **Hızlandırıcıda / CPU'da çalışan kısım:** Modelin **124 düğümünün 124'ü** tek alt çizge olarak C7x/MMA hızlandırıcısında çalışır; CPU'da kalan model katmanı yoktur (`training/tidl_derleme/v04_derle.log`). ARM A53 çekirdeklerinde çalışanlar: kamera okuma, yeniden boyutlandırma ve normalizasyon (ön işleme, ~22 ms), IMU filtresi, 2B harita ve DWA (~60 ms), karar ağacı, panel çizimi ve video kaydı. Bu işler ayrı thread'lerde paralel yürür, karar çizimi beklemez.
- **Hazır model kullanıldıysa:** Yalnızca omurga için torchvision'ın ImageNet ön eğitimli MobileNetV2 ağırlıkları (`MobileNet_V2_Weights.IMAGENET1K_V2`, BSD-3-Clause) başlangıç noktası olarak kullanıldı. Ağın tamamı (omurga dahil) kendi veri setimizle eğitildi.

## Sonuçlar

T3 Gemstone O1 üzerinde `olcum/calistir.py --takim abra` ile 197 kareyi çevrimdışı değerlendirdik. Model TIDL hızlandırıcısında çalıştı.

| Ölçüt | Değer |
|---|---:|
| mIoU (6 sınıf) | %79,85 |
| Piksel doğruluğu | %95,65 |
| FPS | 8,88 |
| Ortalama gecikme | 112,60 ms |
| p95 gecikme | 115,27 ms |

Aynı 197 karede mIoU değerleri birbirine çok yakındı. Bilgisayarın CPU’sunda %79,86, Gemstone O1’in TIDL hızlandırıcısında %79,85 ölçtük. Aradaki fark 0,01 yüzde puandı.

Süreler ön işleme ve model çıkarımını kapsar. İlk üç kare ısınma için süre hesabından çıkarıldı. Doğruluk hesabında 197 karenin tamamı kullanıldı. Kaldırım kenarı ve basamak sınıfı %39,10 IoU ile en düşük sonucu verdi. Test maskeleri v04 ön etiketlerinden türetildiği için sonuçlar bağımsız bir saha doğrulaması olarak yorumlanmamalıdır.

Eğitim bilgisayarında (PyTorch, float) doğrulama bölümünün tamamında (2.258 kare) ölçülen başarım: mIoU **0,729**, piksel doğruluğu %92,0. Kampüs kareleri: mIoU 0,788. Sınıf başına IoU: yaya zemini 0,846 · araç yolu 0,847 · doğal zemin 0,772 · su/çamur 0,730 · kaldırım kenarı/basamak 0,331 · çukur 0,505 · engel 0,900 · gökyüzü 0,898 ([`training/sonuclar_v04/degerlendirme.json`](training/sonuclar_v04/degerlendirme.json)).

Kartta canlı hatta (90 sn otonom kayıt, kamera 960×600, `src/kart_dwa_otonom.py`) ölçülen süreler:

| | TIDL (C7x/MMA) | Yalnız CPU (ARM A53) |
|---|---|---|
| Model çıkarımı | ~123 ms/kare | ~1.040 ms/kare |
| Ön işleme | ~22 ms | ~22 ms |
| Karar hızı (model + harita + DWA, paralel hat) | ~6,7 karar/sn | < 1 karar/sn |
| Kameradan karara gecikme | ort. ~230 ms, p95 ~280 ms | — |

Aynı kartta, aynı 10 görüntüde `src/degerlendir.py` ile ölçüm (kartın başka iş yapmadığı durumda): model çıkarımı TIDL ile ort. 101 ms, yalnız CPU (`--cpu`) ile ort. 1.043 ms. Hızlandırıcı model çıkarımını yaklaşık 10 kat hızlandırır. Canlı hatta model süresi biraz daha uzundur (~123 ms), çünkü kamera, harita ve çizim aynı anda çalışır. 16 bit derleme sayesinde doğruluk kaybı çok küçüktür (float modelle sınıf haritası uyuşması %99,73).

## Demo videosu

[Engelsiz Rota demo videosunu YouTube’da izle](https://youtu.be/ghsB0J6LktA)

Videoda önce canlı kamera görüntüsünden yürünebilir alanların ve engellerin nasıl belirlendiğini, ardından kart üzerinde kaydettiğimiz kampüs testini gösteriyoruz. Sesli anlatım, ekranda görünen yön önerilerinin nasıl üretildiğini açıklıyor.

## Bu yarışmadaki katkı

Proje bu yarışma için geliştirilmiştir.

## Kullanılan yapay zekâ araçları

- **Claude (Anthropic) — Claude Code:** kart üzerindeki hattın hızlandırılması (paralel thread yapısı, vektörize DWA, video kodlama), TIDL derleme ve doğrulama betikleri, kartta hata ayıklama (kamera kopması, HDMI/TIDL açılış sorunu), değerlendirme betiği ve belgelerin yazımı.
- **ChatGPT ve Codex (OpenAI):** README ve demo anlatımının hazırlanması, altyazı düzenleme, 014 kaydından aday kare seçimi, ön etiketlerin betiklerle düzeltilmesi ve görüntü–maske eşleşmelerinin kontrolü.

## Takım ve lisans

- **Takım:** ABRA Gem
- **Takım Kaptanı:** MMIRZA07
- **Üyeler:** MMIRZA07, Furkann5454, oguzhan-ozbay, sude-nur11, hanmehmet
- **Danışman:** yok
- **Lisans:** Bu repodaki çalışmalar referans repodaki lisans koşullarına tabidir; [LICENSE](LICENSE) dosyasına bakın.
- **Üçüncü taraf model, veri seti ve kütüphaneler:**
  - Veri setleri: SANPO (Google Research, CC BY 4.0), GOOSE (Fraunhofer IOSB, UniBw München, Uni Koblenz, CC BY-SA 4.0), RTK – Road Traversing Knowledge (UFSC/LAPIX, CC BY 4.0), Cracks and Potholes in Road Images (Passos ve ark., Mendeley Data v4, doi:10.17632/t576ydh9v8.4, CC BY 4.0). Atıfların tamamı: [`docs/veri_seti/LISANSLAR.md`](docs/veri_seti/LISANSLAR.md). Test seti, ekibimizin `otonom_014_ham.avi` kampüs kaydından alınan 197 görüntü ve bunlara karşılık gelen 197 segmentasyon maskesinden oluşur. Bu verileri [MIT lisansı](LICENSE) kapsamında paylaşıyoruz.
  - Model: torchvision MobileNetV2 ImageNet ağırlıkları (BSD-3-Clause).
  - Kütüphaneler: PyTorch ve torchvision (BSD-3-Clause), ONNX ve ONNX Runtime (Apache 2.0 / MIT), OpenCV (Apache 2.0), NumPy (BSD-3-Clause), TI edgeai-tidl-tools (derleme; `training/tidl_derleme/ti_common_utils.py` TI'nin BSD-3-Clause lisanslı yardımcı dosyasıdır, telif bildirimi dosyanın başındadır), GStreamer (LGPL, yalnızca HDMI çıkışı için sistemdeki `gst-launch-1.0` çağrılır).
