# Engelsiz Rota test seti

Ekibin `otonom_014_ham.avi` kampüs kaydından seçtiği 200 aday kareden üçü gizlilik amacıyla çıkarıldı. Set 197 görüntü ve 197 eşleşen maske içeriyor. Görüntüler 960 × 600 piksel. Dosya adındaki son dört hane sıfırdan başlayan kaynak kare numarasıdır. [Kaynak tablosu](../docs/test_seti_kaynaklari.csv) özgün CVAT sırasını ve maskenin durumunu gösterir.

| Dosya | İçerik |
|---|---|
| `goruntuler/otonom_014_NNNN.jpg` | Kamera görüntüsü |
| `maskeler/otonom_014_NNNN.png` | Aynı boyutta, tek kanallı 8 bit sınıf maskesi |
| [siniflar.txt](siniflar.txt) | 0–7 sınıf sırası. 255 değerlendirme dışında kalır. |

## Etiketleme ve değerlendirme

V3 sürümünde 118 maskeyi CVAT’ta düzelttik. Diğer 79 maske V2 sürümüyle aynı kaldı.

Ekip kayıtlarına göre 014 numaralı video, eğitimde kullanılan iki kampüs kaydından ayrıdır. Aynı videodan alınan komşu kareler birbirine benzeyebilir. Test maskelerinde su/çamur ve çukur sınıfları bulunmadığı için değerlendirme betiği mIoU değerini diğer altı sınıf üzerinden hesaplar.
