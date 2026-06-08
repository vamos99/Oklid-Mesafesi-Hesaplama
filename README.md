# Oklid Mesafesi Hesaplama

Bu kucuk Python calismasi, iki boyutlu noktalar arasindaki Oklid mesafelerini
hesaplar ve en kucuk mesafeyi ekrana yazdirir.

## Calistirma

```bash
python oklid_mesafesi.py
```

## Yaklasim

- Noktalar `(x, y)` tuple listesi olarak tanimlanir.
- Her nokta cifti bir kez karsilastirilir.
- Mesafe formulu: `sqrt((x2 - x1)^2 + (y2 - y1)^2)`.

## Karmaşıklık

- Zaman karmasikligi: `O(n^2)`, cunku tum nokta ciftleri kontrol edilir.
- Bellek kullanimi: `O(n^2)` mesafeler listeye eklendigi icin. Yalniz minimum
  deger tutulursa `O(1)` ek bellekle de cozulebilir.

## Not

Bu repo algoritma temelleri icin hazirlanmis egitim amacli bir ornektir.
