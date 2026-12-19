# Engelsiz Rota test seti

Ekibin `otonom_014_ham.avi` kampüs kaydından seçtiği 200 aday kare inceleniyor. Her görüntü 960 × 600 piksel. Dosya adının son dört hanesi sıfırdan başlayan kaynak kare numarasını gösterir. CVAT sıra numarası farklı olabilir.

| Dosya | İçerik |
|---|---|
| `goruntuler/otonom_014_NNNN.jpg` | Kamera görüntüsü |
| `maskeler/otonom_014_NNNN.png` | Aynı boyutta, tek kanallı 8 bit sınıf maskesi |
| [siniflar.txt](siniflar.txt) | 0–7 sınıf sırası. 255 değerlendirme dışında kalır. |

V04 tahminlerinden üretilen ön etiketler betiklerle düzeltildi. Ekip, maskeleri kaynak görüntülerle karşılaştırıyor. Eğitim, doğrulama ve kalibrasyon kayıtlarıyla çakışma kontrolü ve kişisel veri incelemesi tamamlanmadan adaylar nihai sete alınmayacak.

Demo aynı kayıttan görüntüler içeriyorsa bu kesitler ayrıca belirtilecek. Modelin kendi ön etiketleriyle uyumu bağımsız test başarısı olarak raporlanmayacak.
