
# OpenMP Mini Görev — Paralel Ortalama ve En Büyük Değer Hesaplama

Bu depo, çok çekirdekli sistemlerde paralel programlama laboratuvarı kapsamındaki `10_mini_gorev.c` uygulamasının OpenMP çözümünü ve performans ölçümlerini içerir.

## Yapılan Değişiklik

Seri döngü, yarış koşulu (race condition) oluşmadan doğru sonuç verecek şekilde tek bir OpenMP yönergesi ile paralelleştirilmiştir:

```c
#pragma omp parallel for reduction(+:toplam) reduction(max:enb)

## Ölçüm Sonuçları

| Thread (p) | Ortalama | En Büyük | Süre (Tp) | Hızlanma (Sp = T1 / Tp) |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 49.950000 | 99.9 | 0.0664 s | 1.00× |
| 2 | 49.950000 | 99.9 | 0.0311 s | 2.14× |
| 4 | 49.950000 | 99.9 | 0.0195 s | 3.41× |
| 8 | 49.950000 | 99.9 | 0.0113 s | 5.88× |
