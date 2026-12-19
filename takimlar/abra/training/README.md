# training/

Modeli eğitmek, ONNX'e aktarmak ve TIDL hızlandırıcısı için derlemek için kullanılan betikler. Eğitim kartta değil, tek RTX 3090'lı bir bilgisayarda (Ubuntu, Python 3.10, PyTorch 2.5.1, CUDA 12.1) yapıldı. Eğitim verisi bu klasörde değil (3,8 GB ve kişisel veri içerebilir); niteliği ana README'nin "Model" başlığında.

```
veri_hazirlama/     veri setini açık kaynaklardan kuran betikler (SANPO, GOOSE, RTK, DNIT) + kampüs kareleri,
                    sınıf eşleme, sızıntısız train/val bölünmesi, kontrol; test_seti_olustur.py
egitim/             model tanımı (model.py), veri yükleyici, eğitim, değerlendirme, ONNX'e aktarma, görsel test
tidl_derleme/       TIDL derleme ve float/TIDL karşılaştırma betiği, v04 derleme ve doğrulama günlükleri
sonuclar_v04/       v04'ün eğitim günlüğü, doğrulama sonuçları, sınıf başına IoU
```

## Veri seti

Kaynaklar, lisanslar ve sınıf eşlemesi: [`../docs/veri_seti/`](../docs/veri_seti/). Betikler sırayla:

1. `sanpo_1_maske_tara.py`, `sanpo_2_indir_yaz.py`: SANPO'nun insan etiketli karelerini seçer, indirir, sınıfları eşler.
2. `goose_1_etiket_tara.py`, `goose_2_indir_yaz.py`: GOOSE 2D karelerini seçer ve eşler (`uzak_zip.py` zip'i indirmeden okur).
3. `mendeley_yaz.py`: RTK ve DNIT zip'lerini (Mendeley Data, tarayıcıdan indirilir) eşler.
4. `kampus_ekle.py`: takımın kampüs karelerini ekler.
5. `yeniden_bol.py`, `rtk_dnit_val.json`: kaynak bazında sızıntısız train/val bölünmesi.
6. `sonlandir.py`, `kontrol.py`: liste dosyaları, istatistik ve tutarlılık denetimi.

Veri seti kökü: `lists/{train,val}.txt`, `images/{train,val}/*.jpg`, `masks/{train,val}/*.png` (0–7, 255 belirsiz), `depth/` (yalnız SANPO, uint16, metre = değer/256).

## Eğitim

```bash
cd training/egitim
# ayarlar.json içindeki veri_koku veri setinin yoludur (varsayılan: bu klasördeki ZeminGozu_Veriseti_4)
python egit.py --ad deneme --deneme          # 1 epoch'luk kısa hata kontrolü
python egit.py --ad tam_v1_4                 # tam eğitim (~45 dk, 80 epoch)
python degerlendir.py --model kosular/tam_v1_4/en_iyi.pt
python disari_aktar.py --model kosular/tam_v1_4/en_iyi.pt --cikti ../../model/model_v04.onnx
```

Gereken paketler: `torch==2.5.1`, `torchvision==0.20.1`, `numpy`, `pillow`, `onnx`, `onnxruntime` (kartta gerekmez).

## TIDL derleme

TI edgeai-tidl-tools 11_00_06_00 (AM67A / J722S, SDK 11.0) PC'de kurulur (`tidl_tools.tar.gz` ve `onnxruntime_tidl` wheel'i, software-dl.ti.com). `derle.py` ayarları: 16 bit, 12 kalibrasyon görüntüsü, 5 tekrar.

```bash
cd training/tidl_derleme
export VERI_KOKU=/yol/ZeminGozu_Veriseti_4            # kalibrasyon görüntüleri buradan alınır (kalibrasyon_listesi.txt)
python derle.py derle --bits 16 --cikti artifacts     # -> model/artifacts/ yerine konur
python derle.py dogrula --cikti artifacts             # float ONNX ile TIDL emülasyonunu karşılaştırır
```

Kalibrasyon için doğrulama bölümünden 12 kare kullanıldı (`kalibrasyon_listesi.txt`). Kişi ve plaka içerebildikleri için
görüntüler repoda değil, adları listede. Bu kareler test setine alınmadı.

v04 sonucu: 124/124 düğüm C7x'te, float modelle sınıf haritası uyuşması %99,73, derinlik korelasyonu 0,9994 (`v04_derle.log`, `v04_dogrula.log`).

## Test seti

```bash
python3 training/veri_hazirlama/test_seti_olustur.py --veri /yol/ZeminGozu_Veriseti_4
```

Doğrulama bölümünden kaynak başına sabit sayıda kare seçer (sabit tohum), train'de olmadığını denetler, yüz dedektörüyle eler, `test-seti/` ve `docs/test_seti_kaynaklari.csv` yazar. Repoya koymadan önce oluşan kontak sayfalarına bakılıp yüz ya da plaka görünen kareler `--cikar` ile çıkarılır.
