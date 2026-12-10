# Tarım Drone'u Simülasyonu: Pekiştirmeli Öğrenme ile Tarla Gözlemi

## Proje Özeti
Bu proje, tablo tabanlı Q-öğrenme (Q-learning) algoritmasıyla eğitilen bir tarım drone'unun simülasyonudur. Drone, ızgara biçimindeki bir tarlada dolaşarak hastalıklı bitkileri tespit etmeyi, batarya durumunu yönetmeyi ve görev sonunda şarj istasyonuna geri dönmeyi öğrenir. Ortam, OpenAI Gym arayüzüne uygun özel bir sınıf (`TarimOrtami`) olarak tanımlanmıştır.

## Ortam
- 6x6 ızgara tabanlı tarım alanı; şarj istasyonu ve başlangıç noktası (0, 0) hücresidir.
- Her bölümde harita rastgele yeniden oluşturulur: 5 boş hücre, 5 hastalıklı bitki, geri kalan hücreler sağlıklı bitki.
- Hücre tipleri: `0` boş alan, `1` sağlıklı bitki, `2` hastalıklı bitki.
- Batarya her harekette %2,5 azalır; şarj istasyonunda her şarj adımında %8 dolar.
- Bir bölüm en fazla 200 adım sürer.

### Gözlem (Durum)
```python
{
  "pozisyon": [y, x],           # Drone konumu
  "ziyaret_edilen": 6x6 matris, # Ziyaret edilen hücreler
  "yerel_gorunum": 3x3 matris,  # Drone çevresindeki hücre tipleri
  "batarya": [0-100],           # Batarya yüzdesi
  "sarjdan_beri_adim": int,     # Son şarjdan bu yana adım sayısı
  "hastalikli_tespit": [0-1]    # Bulunan hastalıklı bitki oranı
}
```

### Aksiyonlar

| Kod | Aksiyon |
|---|---|
| 0 | Yukarı |
| 1 | Aşağı |
| 2 | Sol |
| 3 | Sağ |
| 4 | Şarj |

### Ödül Sistemi

| Durum | Ödül |
|---|---|
| Yeni hastalıklı bitki tespiti | +300 |
| Tüm hastalıklı bitkilerin bulunması (görev tamamlama) | +100 |
| Görev tamamlandıktan sonra şarj istasyonuna dönüş | +200 |
| Görev tamamlandıktan sonra istasyon dışındaki her adım (eve yönlendirme) | en az +5 |
| Yeni boş hücre keşfi | +20 |
| Yeni sağlıklı bitki hücresi | +10 |
| İstasyonda şarj | max(10, şarj miktarı x 1,5) |
| İstasyon dışında şarj denemesi | -30 |
| Daha önce ziyaret edilmiş hücreye dönüş | -15 x ziyaret sayısı |
| Bataryanın bitmesi (bölüm sonlanır) | -150 |

## Yöntem

### Q-Öğrenme Ajanı (`AkilliDrone`)
- Durum ayrıklaştırma: konum (y, x), batarya (5'lik dilimler, 21 seviye), son şarjdan beri adım (5 seviye) ve tespit oranı (5 seviye). Q-tablosu boyutu 6 x 6 x 21 x 5 x 5 x 5 (aksiyon dahil).
- Aksiyon seçimi epsilon-greedy yöntemiyle yapılır. Buna ek olarak kural tabanlı kritik durum davranışları vardır: batarya %20'nin altına düştüğünde veya tüm hastalıklı bitkiler bulunduğunda drone istasyona doğru yönlendirilir.
- Q-güncellemesinde hastalıklı bitki ödülleri 2 kat ağırlıklandırılır; öğrenme oranı tespit oranı arttıkça azaltılır.
- Her 1000 bölümde ortalama ödül, tespit oranı, eve dönüş oranı ve başarı puanı yazdırılır; en iyi ortalama başarıya sahip Q-tablosu `.pkl` dosyası olarak kaydedilir.

### Hiperparametreler

| Parametre | Değer |
|---|---|
| α (öğrenme oranı) | 0,15 |
| γ (indirim faktörü) | 0,92 |
| ε (keşif oranı) | ana programda 0,3 ile başlar, her bölümde 0,999995 ile çarpılarak en az 0,01'e iner |
| Eğitim bölüm sayısı | 1.800.000 |
| Bölüm başına en fazla adım | 200 |

### Başarı Ölçütü
```text
Başarı Puanı = 0,7 x Tespit Oranı + 0,3 x Eve Dönüş
```
- **Tespit Oranı** = Bulunan hastalıklı bitki sayısı / Toplam hastalıklı bitki sayısı
- **Eve Dönüş** = Görev tamamlandıktan sonra şarj istasyonuna dönüldüyse 1, aksi hâlde 0

### Test ve Görselleştirme
`drone_testi` fonksiyonu kaydedilmiş Q-tablosunu keşif oranı 0 ile çalıştırır. Her adımda tarla, hastalıklı bitkiler, şarj istasyonu ve drone görselleri bir ızgara üzerinde birleştirilerek Matplotlib ile gösterilir; başlıkta adım sayısı, batarya, bulunan hastalıklı bitki sayısı ve son şarjdan beri geçen adım yer alır. Test sonunda ortalama tespit oranı, eve dönüş oranı, başarı puanı ve toplam ödül yazdırılır.

## Sonuçlar
Depoda eğitim çıktısı, kaydedilmiş Q-tablosu veya test sonucu bulunmamaktadır; bu nedenle sayısal bir sonuç raporlanmamıştır.

## Kurulum ve Çalıştırma
Kod Google Colab'dan dışa aktarılmıştır ve Google Drive üzerinde çalışacak şekilde yazılmıştır.

1. Gerekli kütüphaneleri kurun:
```bash
pip install numpy matplotlib opencv-python gym
```
2. Görselleri (`tarla.png`, `bos.png`, `kirmizi.png`, `drone.png`, `sarj.png`) bir klasöre koyun. Bu görseller depoda yer almamaktadır.
3. Koddaki görsel klasörü (`resim_klasoru`) ve model kayıt yollarını kendi Drive veya yerel dizininize göre düzenleyin. Yerel çalıştırmada `google.colab` içe aktarımı ve `drive.mount` satırı kaldırılmalıdır.
4. Betiği çalıştırın. Kayıtlı bir Q-tablosu bulunursa doğrudan 5 test bölümü çalıştırılır; bulunamazsa eğitim başlatılır ve ardından test yapılır.

## Klasör Yapısı

```
├── TarimDroneSimulasyonu .py   # Ortam, Q-öğrenme ajanı, eğitim ve test kodu
└── README.md
```

## Kullanılan Teknolojiler
- Python
- OpenAI Gym (özel ortam tanımı)
- NumPy
- OpenCV (görsel yükleme ve yeniden boyutlandırma)
- Matplotlib (simülasyon görselleştirmesi ve eğitim grafikleri)
- Google Colab

## Geliştirici
**Ayşenur Yıldız**
