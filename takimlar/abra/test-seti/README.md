# test-seti/

Jüri Heyeti'nin modeli test etmesi için test verisi (şartname md. 5). Biçim: segmentasyon ([Test Seti Biçimleri](https://docs.t3gemstone.org/tr/competitions/t3-gemstone-challenge/edge-ai/test-set-formats)).

```
siniflar.txt              8 sınıf, modelin sınıf sırasıyla (0'dan başlar)
goruntuler/abra_test_NNN.jpg
maskeler/abra_test_NNN.png  görüntüyle aynı boyutta, tek kanallı 8 bit; piksel değeri = sınıf, 255 = yok sayılır
```

- Kareler eğitim veri setinin doğrulama (val) bölümünden seçildi; hiçbiri eğitimde kullanılmadı. Train/val bölünmesi kaynak bazında sızıntısızdır (aynı oturum, sekans ya da yol kesiti iki bölüme birden girmez). TIDL kalibrasyonunda kullanılan 12 kare de alınmadı.
- Seçim betiği: [`../training/veri_hazirlama/test_seti_olustur.py`](../training/veri_hazirlama/test_seti_olustur.py) (sabit tohum). Her karenin veri setindeki adı, kaynağı ve lisansı: [`../docs/test_seti_kaynaklari.csv`](../docs/test_seti_kaynaklari.csv).
- Kişisel veri (şartname md. 8): yüz dedektörüyle ve elle kontrol edilerek yüz ya da plaka görünen kareler çıkarıldı.
- Lisans: kareler kaynak veri setlerinin lisanslarıyla paylaşılır (SANPO, RTK, DNIT: CC BY 4.0; GOOSE: CC BY-SA 4.0; kampüs: MIT). Atıflar: [`../docs/veri_seti/LISANSLAR.md`](../docs/veri_seti/LISANSLAR.md).
