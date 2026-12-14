# xG (Gol Beklentisi) Modeli

StatsBomb'un ücretsiz açık verisiyle sıfırdan kurulmuş bir xG modeli. Her şutun gol olma olasılığını tahmin eder.

## İçerik

- `xg_modeli.ipynb`: adım adım, Türkçe açıklamalı notebook (veri çekme → özellik çıkarma → model → değerlendirme → görselleştirme)
- `requirements.txt`: gerekli kütüphaneler
- `data/sutlar.csv`: indirilen şutların önbelleği (silinirse notebook veriyi yeniden indirir)

## Nasıl çalıştırılır

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook xg_modeli.ipynb
```

Sonra hücreleri yukarıdan aşağı çalıştır. İlk çalıştırmada 314 maçın verisi indirilir (1-2 dakika), sonrasında `data/sutlar.csv`'den anında yüklenir.

## Veri

6 erkek turnuvası, 314 maç, 7.863 şut (penaltılar çıkınca 7.509):
Dünya Kupası 2018 ve 2022, Euro 2020 ve 2024, Copa América 2024, Afrika Uluslar Kupası 2023.

<img src="img/statsbomb-logo.png" alt="StatsBomb" width="200">

**Veri kaynağı: [StatsBomb Open Data](https://github.com/statsbomb/open-data).** Bu projedeki tüm maç ve şut verisi StatsBomb'a aittir ve StatsBomb'un açık veri koşullarına göre kullanılmıştır.

## Özellikler

| Özellik | Açıklama |
|---|---|
| `mesafe` | Şut noktasından kale ortasına uzaklık |
| `aci` | Şut noktasından iki direğe çizilen çizgiler arasındaki açı |
| `ucgendeki_savunmaci` | Şut noktası ile iki direk arasındaki üçgende kalan rakip oyuncu sayısı (kaleci hariç) |
| `kaleci_mesafe` | Rakip kalecinin şut noktasına uzaklığı |
| `shot_body_part`, `shot_type`, `shot_technique`, `play_pattern` | Kategorik bilgiler (one-hot) |
| `under_pressure`, `shot_first_time`, `shot_one_on_one`, `shot_open_goal`, `shot_aerial_won` | Evet/hayır bayrakları |

## Sonuçlar (test seti, 1.502 şut)

| Model | Log loss ↓ | ROC AUC ↑ | Brier ↓ |
|---|---|---|---|
| Taban çizgisi (sabit oran) | 0.3007 | 0.500 | 0.0813 |
| Lojistik regresyon: mesafe + açı | 0.2645 | 0.758 | 0.0742 |
| Lojistik regresyon: tüm özellikler | **0.2489** | **0.795** | **0.0701** |
| XGBoost | 0.2516 | 0.785 | 0.0706 |
| StatsBomb xG (referans) | 0.2371 | 0.822 | 0.0669 |

Bu veri boyutunda iyi özelliklerle kurulmuş lojistik regresyon XGBoost'u az farkla geçti. Test setindeki toplam xG (134.1) gerçek gol sayısına (134) çok yakın, yani model iyi kalibre.

## Sonraki adımlar (alıştırmalar)

Kolaydan zora:

1. **Parametrelerle oyna:** XGBoost'ta `max_depth`, `n_estimators`, `learning_rate` değerlerini değiştir. Çapraz doğrulama log loss'unu ne iyileştiriyor? Aşırı öğrenmeyi gözünle gör.
2. **Yeni özellik ekle:** şutun atıldığı ayak ile sahanın tarafı (ör. sağ ayakla soldan şut), kaleciye en yakın savunmacının mesafesi, şut anında 5 metre içindeki rakip sayısı.
3. **Veriyi büyüt:** `TURNUVALAR` listesine 2015/16 Premier League (competition_id=2, season_id=27) gibi tam bir ligi ekle. Daha çok veriyle XGBoost lojistik regresyonu geçiyor mu?
4. **Hiperparametre araması:** `GridSearchCV` veya `RandomizedSearchCV` ile XGBoost'u sistematik ayarla.
5. **Turnuva bazlı test:** rastgele bölmek yerine bir turnuvayı (ör. Euro 2024) tamamen test seti yap. Model hiç görmediği bir turnuvada nasıl?
6. **Kendi şut haritanı çiz:** Galatasaray dashboard'undaki gibi tek bir oyuncunun veya takımın tüm turnuvadaki şutlarını mplsoccer ile çiz.
7. **Modeli kaydet ve kullan:** `joblib.dump` ile modeli kaydet, küçük bir Streamlit/Flask uygulamasında sahaya tıklayınca xG gösteren bir demo yap.

## Portföy için

GitHub'a koyarken bu README'ye bir şut haritası görseli ve sonuç tablosunu ekle, en sonda "Ne öğrendim?" diye kısa bir bölüm yaz. Kısa bir blog/LinkedIn yazısı ile anlatırsan çok daha görünür olur.
