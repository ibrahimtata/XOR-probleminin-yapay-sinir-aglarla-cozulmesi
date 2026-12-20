# XOR Probleminin Yapay Sinir Ağlarıyla Çözülmesi

Hazır bir kütüphane kullanmadan, yalnızca **NumPy** ile sıfırdan yazılmış bir yapay sinir ağı. Ağ, doğrusal olarak ayrılamayan **XOR** problemini öğreniyor ve karar sınırının eğitim boyunca nasıl oluştuğunu canlı olarak çiziyor.

<p align="center">
  <img src="xor-egitim.svg" alt="XOR eğitimi animasyonu" width="420">
</p>

## Problem

| x1 | x2 | XOR |
|:--:|:--:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Tek bir doğru bu dört noktayı ikiye ayıramaz. Bu yüzden ağa bir **gizli katman** ekleniyor.

## Model

- **Mimari:** 2 giriş → 2 nöronlu gizli katman → 1 çıkış
- **Aktivasyon:** Sigmoid
- **Öğrenme:** Geri yayılım (backpropagation) ve gradyan inişi, elle yazılmış
- **Öğrenme oranı:** 0.01
- **Epoch:** 100.000

## Özellikler

- İleri yayılım ve geri yayılım adımları matris işlemleriyle, kütüphanesiz yazıldı.
- Eğitim sırasında karar sınırı her 100 epoch'ta bir **canlı olarak** güncelleniyor (Matplotlib).
- Eğitim sonunda ağırlıklar, bias değerleri ve tahminler yazdırılıyor.

## Çalıştırma

```bash
pip install numpy matplotlib
python main.py
```

## Örnek çıktı

Ağırlıklar rastgele başladığı için her çalıştırmada sonuç biraz değişir. Örnek bir çalıştırmada eğitim sonrası tahminler:

| Giriş | Beklenen | Tahmin |
|:--:|:--:|:--:|
| 0, 0 | 0 | 0.07 |
| 0, 1 | 1 | 0.92 |
| 1, 0 | 1 | 0.92 |
| 1, 1 | 0 | 0.07 |

> Not: Gizli katmanda yalnızca 2 nöron olduğu için ağ bazen yerel bir minimuma takılabilir. Bu durumda programı yeniden çalıştırmak yeterlidir.

## Teknolojiler

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
