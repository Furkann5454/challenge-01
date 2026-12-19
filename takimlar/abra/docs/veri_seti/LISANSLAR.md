# Lisanslar ve atıflar

Bu klasördeki görüntüler ve etiketler aşağıdaki açık veri setlerinden alınmıştır. Görüntüler küçültülmüş (en fazla 960 px genişlik), etiketler Engelsiz Rota’nın sınıf şemasına (8 sınıf: 0–7, 255) çevrilmiştir. Orijinal etiketler de `masks_kaynak/` içinde saklanmıştır. Bu bir **uyarlamadır**. Her kaynağın lisansı kendi parçası için geçerlidir.

| Kaynak | Lisans | Ne alındı | Bağlantı |
|---|---|---|---|
| SANPO (Google Research) | CC BY 4.0 | sanpo-real, yalnızca `HUMAN_ANNOTATED` kareler, sol kamera, RGB + segmentasyon + derinlik (`depth_maps`) | https://github.com/google-research-datasets/sanpo_dataset |
| GOOSE (Fraunhofer IOSB, UniBw München, Uni Koblenz) | CC BY-SA 4.0 | goose_2d train/val, `vis` görüntü + `labelids`, seçilmiş 4.150 kare. Train/val bölünmesi sekans bazında yeniden yapıldı. | https://goose-dataset.de |
| RTK – Road Traversing Knowledge (UFSC/LAPIX) | CC BY 4.0 | tüm görüntü + etiketler | https://data.mendeley.com/datasets/hssswvmjwf |
| Cracks and Potholes in Road Images (Passos ve ark., DNIT görüntüleri) | CC BY 4.0 | RAW görüntü + LANE, CRACK ve POTHOLE maskeleri (çukurlu karelerin hepsi, çukursuzların %15'i) | https://data.mendeley.com/datasets/t576ydh9v8 |
| KAMPUS (ekibin kendi kayıtları, Sürüm 4) | MIT | `kayit_15-53-25` kaydından 93, `Arducam_123500` kaydından 100 olmak üzere toplam 193 kare. Ekip bunların 153’ünü eğitim, 40’ını doğrulama için ayırdı. Model ön etiketleri CVAT’ta gözden geçirildi. | – |

## Uyulması gerekenler

- **Atıf (hepsi):** README'de ve yarışma raporunda yukarıdaki kaynaklar ve makaleleri belirtilmeli. Yarışma şartnamesi de üçüncü taraf veri lisanslarının README'de yazılmasını istiyor.
- **GOOSE, CC BY-SA 4.0 (ShareAlike):** GOOSE'dan türetilen görüntü ve maskeler başkalarıyla paylaşılırsa aynı lisansla (CC BY-SA 4.0) paylaşılmalı. Bu klasörü dışarıya açarken bunu göz önünde bulundurun.
- **Kişisel veri:** SANPO'da yüz ve plakalar bulanıklaştırılmıştır. Yine de bu görüntüler yarışma reposuna **konmamalı**. Repoya yalnızca kendi test setiniz girer (şartname Z6, Z13).
- Bu bir hukuki görüş değildir. Ticari kullanım planlanırsa lisanslar ayrıca kontrol edilmeli.

## Makaleler

- Waghmare ve ark., "SANPO: A Scene Understanding, Accessibility and Human Navigation Dataset", WACV 2025.
- Mortimer ve ark., "The GOOSE Dataset for Perception in Unstructured Environments", ICRA 2024 (arXiv:2310.16788).
- Rateke ve von Wangenheim, "Road surface detection and differentiation considering surface damages", Autonomous Robots, 2021.
- Passos ve ark., "Cracks and Potholes in Road Images", Mendeley Data, v4, 2020. doi:10.17632/t576ydh9v8.4
