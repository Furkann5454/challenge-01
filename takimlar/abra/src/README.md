# src/

Kart üzerinde çalışan uygulama ve çıkarım kodu. Çıkarımın tamamı T3-GEM-O1 üzerinde yapılır; uygulama internet bağlantısı olmadan çalışır. Komutlar repo kök dizininden verilir. TIDL hızlandırıcısı için root gerekir (root değilse model CPU'da çalışır).

## Dosyalar

```
degerlendir.py       test-seti/ üzerinde mIoU, gecikme ve FPS -> sonuc.json (degerlendir.sh çalıştırır)
model_kart.py        modeli (model/model_v04.onnx + model/artifacts) TIDL ile yükler ve çalıştırır; kart sensörleri
hat.py               paralel hat (kamera -> model -> harita + DWA -> çizim -> kayıt), IMU, LED, kamera, video, HDMI
dwa_harita.py        segmentasyon + derinlikten 2B kuş bakışı harita ve DWA (vektörize)
gemstone_karar.py    karar ağacı: sınıf maliyetleri, eğim limiti, IMU eğim filtresi, acil durum kuralları
gorsel.py            4 panelli pano ve tek görünüm çizimi
kart_dwa_otonom.py   otonom kayıt (demo videosunu üreten betik; açılış servisi de bunu çalıştırır)
kart_dwa_canli.py    canlı web paneli (http://<kart-ip>:8095), isteğe bağlı HDMI çıkışı
kart_dwa_test.py     kayıtlı bir videoyu aynı hattan geçirip ölçer
hdmi_baslat.sh       canlı paneli HDMI monitörde başlatır (önce TIDL kanalını denetler)
otonom_kur.sh        her açılışta otonom kayıt yapan systemd servisini kurar
```

`degerlendir.py` ile canlı hat modeli aynı sınıfla (`model_kart.KartAbraModel`) yükler: test setinde ölçülen model, ön işleme ve TIDL derlemesi demo videosundakiyle aynıdır.

## Akış

1. **Kamera** (USB, 960×600 YUYV 30 FPS) ayrı bir thread'de okunur. Her zaman en yeni kare kullanılır, kuyruk birikmez.
2. **Model** (C7x/MMA, TIDL 16 bit): 512×320 girdi → 8 sınıflı zemin haritası + göreli ters derinlik.
3. **Harita ve DWA** (ARM): derinlik ve kartın IMU'sundan gelen eğimle 2B kuş bakışı harita kurulur. DWA aday yayları sınıf maliyetleriyle puanlar, karar ağacı (`gemstone_karar.py`) yönü ve hızı seçer: `DUZ`, `HAFIF_SOL/SAG`, `DON_SOL/SAG`, `DUR`.
4. **Çizim ve kayıt**: karar çizimi beklemez. Pano ve ham kamera karesi aynı thread'de, aynı zamanlamayla yazılır.

## Otonom kayıt (`kart_dwa_otonom.py`)

```bash
sudo python3 takimlar/abra/src/kart_dwa_otonom.py --sure 90
sudo python3 takimlar/abra/src/kart_dwa_otonom.py --sure 90 --hdmi      # monitörde de göster
```

Çıktılar (`--cikti-dir`, varsayılan `takimlar/abra/src/otonom/`):

| Dosya | İçerik |
|---|---|
| `otonom_NNN_pano.avi` | 960×656, 4 panel: kamera + rota, segmentasyon, 2B harita + DWA yayları, IMU/telemetri |
| `otonom_NNN_ham.avi` | Aynı anların işlenmemiş kamera karesi (960×600). İki video kare kare aynı zamanlamada yazılır. |
| `otonom_NNN.csv` | Karar başına telemetri: eylem, hız, direksiyon, süreler, eğim, sıcaklık, CPU, fan |
| `otonom_NNN_ozet.json` | Özet: sağlayıcı, model, FPS, süre dağılımları, eylem dağılımı |

Videolar MJPG AVI'dir ve 5 saniyede bir diske yazılır: güç kesilse de o ana kadarki kayıt açılır. Yan yana kanıt videosu:

```bash
ffmpeg -i otonom_NNN_ham.avi -i otonom_NNN_pano.avi \
       -filter_complex "[0]pad=960:656:0:28[h];[h][1]hstack=inputs=2" \
       -c:v libx264 -crf 20 -pix_fmt yuv420p otonom_NNN_yan_yana.mp4
```

Seçenekler: `--no-ham-kayit`, `--gorunum model` (tek görünüm), `--video-fps N`, `--cpu`, `--hdmi`.

## HDMI monitör

```bash
sudo bash takimlar/abra/src/hdmi_baslat.sh
```

**Kartı HDMI takılıyken açmayın:** denemelerimizde bu durumda TIDL başlamadı. Kartı monitörsüz açın, açıldıktan sonra HDMI'yi takın. Betik açılıştaki otonom kaydın bitmesini bekler, C7x kanalı yoksa uyarıp çıkar, sonra `kart_dwa_canli.py --hdmi` başlatır. Görüntü masaüstü olmadan `gst-launch-1.0 ... kmssink` ile basılır, ölçekleme donanımdadır. Ekran açılamazsa karar ve kayıt etkilenmez. `--hdmi` verilmezse ekran kodu hiç çalışmaz.

## Kamera kopması

Kamera kare göndermeyi keserse (USB3 hattında `uvcvideo ... -71` hataları) hat ~2 saniyede fark edip kamerayı yeniden açar. İlk açılışta açılmazsa USB aygıtını sıfırlayıp bir kez daha dener. Sayısı özette `kamera_yeniden_acma` alanındadır.
