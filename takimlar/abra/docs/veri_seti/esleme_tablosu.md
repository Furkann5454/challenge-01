# Sınıf eşleme tablosu (v3, 8 sınıf)

Kaynak kod: `veri_hazirlama/scripts/siniflar.py`. Orijinal etiketler `masks_kaynak/` klasöründe. Bir eşleme değiştirilirse maskeler yeniden indirme yapmadan bu klasörden üretilebilir.

| No | Sınıf | Tür |
|---|---|---|
| 0 | yaya_zemini | güvenli |
| 1 | arac_yolu | tehlikeli (araç trafiği) |
| 2 | dogal_zemin | dikkat |
| 3 | su_camur | tehlikeli |
| 4 | kaldirim_kenari_basamak | tehlikeli |
| 5 | cukur | tehlikeli |
| 6 | engel | tehlikeli |
| 7 | gokyuzu_diger | – |
| 255 | belirsiz | kayıpta ve metrikte yok sayılır |

Kural: **engel** = yerden yükselen her şey (uzaklığı fark etmez, uzaklığı derinlik verir). **gokyuzu_diger** = gökyüzü.

## SANPO (31 sınıf; `masks_kaynak` değeri = SANPO sınıf kimliği, bkz. `sanpo_labelmap.json`)
| Hedef | Kaynak sınıflar |
|---|---|
| 0 yaya_zemini | sidewalk, paved trail, other walkable surface |
| 1 arac_yolu | road, crosswalk |
| 2 dogal_zemin | terrain |
| 3 su_camur | water body |
| 4 kaldirim_kenari_basamak | curb, stairs |
| 6 engel | building, wall/fence, guard rail/road barrier, hand rail, opening-door, opening-gate, pedestrian, rider, animal, railway track, obstacle, vehicle, traffic sign, traffic light, pole, bus stop, bike rack, tree, vegetation, inaccessible surface |
| 7 gokyuzu_diger | sky |
| 255 | unlabeled |

## GOOSE (64 sınıf; `masks_kaynak` değeri = label_key, bkz. `goose_label_mapping.csv`)
| Hedef | Kaynak sınıflar |
|---|---|
| 0 yaya_zemini | sidewalk, bikeway, cobble (Sürüm 2) |
| 1 arac_yolu | asphalt, pedestrian_crossing, road_marking |
| 2 dogal_zemin | soil, gravel, low_grass, high_grass, moss, leaves |
| 3 su_camur | water |
| 4 kaldirim_kenari_basamak | curb |
| 6 engel | traffic_cone, obstacle, street_light, road_block, car, bicycle, person, bus, motorcycle, boom_barrier, rail_track, debris, rider, animal, truck, on_rails, caravan, trailer, building, wall, rock, fence, guard_rail, bridge, tunnel, pole, traffic_sign, misc_sign, barrier_tape, kick_scooter, traffic_light, wire, heavy_machinery, container, barrel, pipe, military_vehicle, bush, hedge, tree_trunk, tree_root, tree_crown, forest, scenery_vegetation, crops |
| 7 gokyuzu_diger | sky |
| 255 | undefined, snow, ego_vehicle, outlier |

## RTK (13 sınıf; `masks_kaynak` değeri = codes.txt sırası)
| Hedef | Kaynak sınıflar |
|---|---|
| 0 yaya_zemini | roadPaved (Sürüm 2) |
| 1 arac_yolu | roadAsphalt, roadMarking, speedBump, catsEye, manholeCover, patchs, craks |
| 2 dogal_zemin | roadUnpaved |
| 3 su_camur | waterPuddle |
| 5 cukur | pothole |
| 255 | background (yol dışı etiketlenmemiş), stormDrain |

## DNIT – Cracks and Potholes (`masks_kaynak` değeri = bit: 1 LANE, 2 CRACK, 4 POTHOLE)
| Hedef | Kaynak |
|---|---|
| 1 arac_yolu | LANE (içindeki CRACK dahil) |
| 5 cukur | POTHOLE |
| 255 | şerit dışı her şey |

## Setler arası tutarlılık kararları
| Konu | Karar |
|---|---|
| Ağaç ve bitki örtüsü | Her sette engel (GOOSE forest, tree_crown, scenery_vegetation, crops dahil) |
| SANPO inaccessible surface | Engel. Gözle kontrol edildi: tabela köprüsü, tavan gibi yapılar. |
| Çakıl, toprak, çim | Tek sınıf (dogal_zemin). RTK toprak yol da dahil. |
| GOOSE cobble, RTK roadPaved | **Sürüm 2 (10.12.2026): yaya zemini.** Kural: taş/parke döşeli zemin = yaya, asfalt = araç (kampüs senaryosu). Sürüm 1'de araç yoluydu; kampüs parke yollarını araç yolu öğretiyordu. |
| Bisiklet yolu | Yaya zemini (GOOSE bikeway; SANPO'da da bisiklet şeridi yaya zemini etiketli) |
| Kar | GOOSE snow 255. SANPO'da ayrı sınıf yok: çim üstündeki kar terrain (2), kar yığını obstacle (6) olarak kalıyor. |
| Rögar | RTK manholeCover (kapalı kapak) araç yolu. Hiçbir sette açık rögar etiketi yok. |
| RTK ve DNIT yol dışı | 255 (etiketlenmemiş) |
