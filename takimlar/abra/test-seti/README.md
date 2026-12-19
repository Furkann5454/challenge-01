# Engelsiz Rota test seti

Ekibin `otonom_014_ham.avi` kampüs kaydından seçtiği 200 aday kareden üçü gizlilik amacıyla çıkarıldı. Set 197 görüntü ve 197 eşleşen maske içeriyor. Görüntüler 960 × 600 piksel. Dosya adındaki son dört hane sıfırdan başlayan kaynak kare numarasıdır. [Kaynak tablosu](../docs/test_seti_kaynaklari.csv) özgün CVAT sırasını ve maskenin durumunu gösterir.

| Dosya | İçerik |
|---|---|
| `goruntuler/otonom_014_NNNN.jpg` | Kamera görüntüsü |
| `maskeler/otonom_014_NNNN.png` | Aynı boyutta, tek kanallı 8 bit sınıf maskesi |
| [siniflar.txt](siniflar.txt) | 0–7 sınıf sırası. 255 değerlendirme dışında kalır. |

## Etiketleme ve ölçüm sınırları

V04 modelinin ön etiketleri betiklerle düzenlenerek V2 maskeleri oluşturuldu. V3 paketinde bu setteki 118 maskeye CVAT düzeltmesi uygulandı. Diğer 79 maske V2 ile aynı. Maske değişikliği tek başına tüm piksellerin insan tarafından doğrulandığını göstermez.

Ekip kayıtlarına göre 014 videosu eğitim için kullanılan iki kampüs kaydından ayrıdır. Aynı videodan alınan komşu kareler birbirine benzeyebilir. Etiketlerin model tahminlerinden türetilmesi ölçülen uyumu etkileyebilir. Su/çamur ve çukur sınıfları bu sette bulunmadığı için değerlendirme betiği mIoU değerini kalan altı sınıf üzerinden hesaplar.
