# Algoritma

## Memindahkan Air Antara Dua Gelas

1. Mulai
2. Siapkan gelas kosong sebut saja gelas C
3. Lalu tuangkan air dari gelas A ke gelas C
4. Tuangkan air gelas B ke gelas A
5. Terakhir tuangkan air gelas C ke gelas B
6. Selesai

---

## Menentukan Bilangan Ganjil atau Genap

### Deskriptif:
1. Mulai
2. Masukkan suatu bilangan
3. Jika bilangan itu habis dibagi 2 ,maka bilangan itu bilangan genap, lalu tampilkan bilangan genap
4. Jika tidak, maka bilangan itu bilangan ganjil, dan tampilkan ganjil
5. Selesai

### Flowchart:

```mermaid
  flowchart TD
    mulai@{ shape: circ, label: "Mulai" }
    masukkan[/bilangan/]
    condition@{ shape: diamond, label: "bilangan % 2 == 0" }
    keluaran1[/genap/]
    keluaran0[/ganjil/]
    selesai@{ shape: dbl-circ, label: "selesai" }

    mulai --> masukkan --> condition
    condition --> | iya | keluaran1
    condition --> | tidak | keluaran0
    keluaran1 --> selesai
    keluaran0 --> selesai
```

---

## Menghitung Luas dan Keliling Lingkaran

1. Mulai
2. Masukkan nilai jari-jari
3. Untuk menentukan luas lingkaran gunakan konstanta phi yang nilainya 22 dibagi 7 dan kalikan dengan jari-jari yang sudah di kuadratkan
4. Tampilkan Luas
5. Untuk menentukan nilai keliling kita kalikan 2 dengan konstanta phi yang nilainya 22 dibagi 7 dan kalikan dengan jari-jari
6. Tampilkan Keliling
7. Selesai

