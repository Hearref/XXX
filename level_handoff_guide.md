# Tell Me Truth — Level Kroki & Oda Görünümleri (Ekip Paylaşım Rehberi)

Bu doküman, **Level Designer** ve **3D Modelci** ekibinin `GameScene` haritasındaki tüm odaları, ölçüleri, kapı bağlantılarını ve prop yerleşimlerini net bir şekilde görebilmesi için hazırlanmıştır.

> [!TIP]
> **Paylaşım Klasörü:** Tüm yüksek çözünürlüklü PNG görselleri (toplam 14 adet — 7 Shaderli + 7 Shadersiz Düz) proje içinde doğrudan paylaşılabilir şekilde kaydedilmiştir:
> `Assets/LevelDesign_Handoff/`

---

## 1. Üstten Bakış / Tam Kroki (30m × 30m)

- **Harita Ölçüsü:** `30m × 30m` (`X: [-15, +15]`, `Z: [-15, +15]`)
- **Yönler:** Yukarı = **Kuzey (+Z)** | Aşağı = **Güney (-Z)** | Sağ = **Doğu (+X)** | Sol = **Batı (-X)**
- **Tavan & Kiriş Yüksekliği:** Ana tavan `6.0m`, tavan kirişleri `4.0m`
- **Shadersiz Düz Renk Kodu:** Açık Gri = Duvarlar | Orta Gri = Zemin | **Mavi** = Kapılar | **Bej** = Mobilya & Proplar

````carousel
![Üstten Kroki — Shadersiz Düz (Mimari Plan)](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\02_TopDown_Unshaded.png)
<!-- slide -->
![Üstten Kroki — Shaderli (Oyun İçi Aydınlatma & Painterly Noir)](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\01_TopDown_Shaded.png)
````

---

## 2. Neyin Nerede Olduğu — Oda Yerleşim Tablosu

| Bölge / Oda | Kroki Konumu | Yaklaşık Alan (X / Z) | İçindeki Ana Proplar & Görevi |
| :--- | :--- | :--- | :--- |
| **Ana Salon (Main Hall)** | Orta eksen (Kuzey–Güney) | `X: -5 .. +5`, `Z: -15 .. +15` | Oyuncu spawn noktası (`0, 0.88, 2.25`), kasetçalar (`RetroTapeRecorder`), çay istasyonu (`TeaStation_Noir`, kuzey duvar), otomat/çöp kutusu/bitki/yangın tüpü/radyatör, bekleme bankları (güney duvar). |
| **Dedektif Ofisi (Detective Office)** | Güney-Batı köşe (Sol Alt) | `X: -15 .. -5`, `Z: -15 .. -8` | Dedektif masası (`Desk_RetroDetective`), koltuk, dava dosyası (`CaseBriefing_Dossier`), 2 dosya dolabı, kanepe/sehpa, kitaplık, askılık, jaluzili pencereler. |
| **Nezarethaneler / Hücreler (Holding Cells)** | Batı kanadı (Sol Orta–Üst) | `X: -15 .. -5`, `Z: -8 .. +15` | 3 adet hücre (`Cell 1, 2, 3`) + hücre koridoru (`X: -6.6`), hücre içi banklar (`Cell_Benches`). |
| **Sorgu Odası (Interrogation Room)** | Güney-Doğu köşe (Sağ Alt) | `X: +5 .. +15`, `Z: -15 .. -9` | Sorgu masası (`Table_Interrogation`), sandalyeler, sorgu odası propları ve tek yönlü ayna bağlantısı. |
| **Gözlem Odası (Observation Room)** | Sorgu Odası'nın hemen kuzeyi | `X: +5 .. +15`, `Z: -9 .. -4` | Sorgu odasını izleme bölümü (`Layout_ObservationRoom`, tek yönlü cam hattı). |
| **Karakol Girişi / Lobi (Precinct Entrance)** | Doğu-Orta kanat (Sağ Orta) | `X: +5 .. +15`, `Z: -4 .. +10` | Resepsiyon / danışma masası, giriş kapısı ve lobi yönlendirme alanı. |
| **Tuvalet / Lavabo (Restroom)** | Kuzey-Doğu köşe (Sağ Üst) | `X: +5 .. +15`, `Z: +10 .. +15` | Kabinler, lavabolar ve tuvalet propları (`Layout_Restroom`). |

---

## 3. Oda Oda Perspektif Görünümleri (Shadersiz Düz & Shaderli)

### A. Ana Salon (Main Hall)
> [!NOTE]
> Shadersiz düz görünümde ortada görünen eğik prizma, oyun içinde pencereden süzülen **volumetrik ışık huzmesi (`Light_Shafts`)** mesh'idir; katı bir mobilya değildir.

````carousel
![Ana Salon — Shadersiz Düz](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\03_MainHall_Unshaded.png)
<!-- slide -->
![Ana Salon — Shaderli](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\03_MainHall_Shaded.png)
````

---

### B. Dedektif Ofisi (Detective Office — Güney-Batı)
````carousel
![Dedektif Ofisi — Shadersiz Düz](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\04_DetectiveOffice_Unshaded.png)
<!-- slide -->
![Dedektif Ofisi — Shaderli](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\04_DetectiveOffice_Shaded.png)
````

---

### C. Nezarethaneler & Hücre Koridoru (Holding Cells — Batı)
````carousel
![Nezarethaneler — Shadersiz Düz](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\05_HoldingCells_Unshaded.png)
<!-- slide -->
![Nezarethaneler — Shaderli](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\05_HoldingCells_Shaded.png)
````

---

### D. Sorgu Odası (Interrogation Room — Güney-Doğu)
````carousel
![Sorgu Odası — Shadersiz Düz](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\06_InterrogationRoom_Unshaded.png)
<!-- slide -->
![Sorgu Odası — Shaderli](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\06_InterrogationRoom_Shaded.png)
````

---

### E. Karakol Girişi / Lobi (Precinct Entrance — Doğu Orta)
````carousel
![Karakol Girişi / Lobi — Shadersiz Düz](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\07_PrecinctEntrance_Unshaded.png)
<!-- slide -->
![Karakol Girişi / Lobi — Shaderli](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\07_PrecinctEntrance_Shaded.png)
````

---

### F. Tuvalet / Lavabo (Restroom — Kuzey-Doğu)
````carousel
![Tuvalet — Shadersiz Düz](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\08_Restroom_Unshaded.png)
<!-- slide -->
![Tuvalet — Shaderli](C:\Users\ASUS\.gemini\antigravity\brain\7ab9b7f3-e3b3-473c-95dc-e1d49ec46fa7\08_Restroom_Shaded.png)
````

---

## 4. Modelci & Level Designer İçin Teknik Referans
- **Birim Sistemi:** `1 Unity Unit = 1 Metre`
- **Tavan & Kirişler:** Duvarlar `6.0m` yüksekliğe çıkar, kirişler `Y = 4.0m` seviyesinde yer alır. Yeni tavan/duvar propları tasarlarken `4.0m` kiriş altı boşluğuna dikkat edilmelidir.
- **Pencere Tipleri:** `Arch_NoirWindow_Blinds` (jaluzili ofis/sorgu pencereleri) ve `Arch_NoirWindow_Barred` (parmaklıklı ana salon pencereleri).
- **Etkileşimli Objeler:** `Doors`, `RetroTapeRecorder`, `RetroCassetteTape`, `CaseBriefing_Dossier`, `TeaStation_Noir`, `VintageLightSwitches` — bunlar çalışma zamanında hareketli veya etkileşimli olduğundan **statik batching / birleşik mesh** içine dahil edilmemelidir.
