# Bool Cebri ve De Morgan Kuralları

## Nerede karşılaştım?
Bilgisayar Mühendisliğine Giriş dersindeki Bool cebri konusunda, mantıksal ifadeleri sadeleştirirken ve doğruluk tablolarını çıkarırken karşılaştım.

## Ne öğrendim?
Bool cebrinde değişkenlerin sadece 0 (yanlış) ve 1 (doğru) değerlerini alabildiğini, temel işlemlerin ise VE (AND), VEYA (OR) ve DEĞİL (NOT) olduğunu öğrendim. Özellikle De Morgan kurallarının parantez dışındaki değil işlemini içeri dağıtırken aradaki işlemi tersine çevirdiğini (VE'yi VEYA'ya, VEYA'yı VE'ye dönüştürdüğünü) gördüm.

## Örnek
```text
De Morgan kuralı: (A . B)' = A' + B'

A = 1, B = 0 değerleri için kontrol:
Sol taraf: (1 . 0)' = (0)' = 1
Sağ taraf: 1' + 0'  = 0 + 1 = 1

İki taraf da 1 çıktığı için eşitlik sağlanır.
