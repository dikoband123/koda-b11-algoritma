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
3. Jika bilangan itu habis dibagi 2 ,maka tampilkan genap
4. Jika tidak, maka tampilkan ganjil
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

### Pseudocode:

```
DECLARE bilangan : INTEGER
INPUT bilangan

IF bilangan MOD 2 = 0 THEN
  OUTPUT "Genap"
ELSE
  OUTPUT "Ganjil"
ENDIF
```

---

## Menghitung Luas dan Keliling Lingkaran

## Deskriptif:

1. Mulai
2. Masukkan nilai jari-jari
3. Jika sisa bagi jari-jari dibagi 7 sama dengan 0, maka pi sama dengan 22/7
4. Jika tidak maka pi sama dengan 3.14
5. Tentukan luas lingkaran pi dikalikan dengan jari-jari, lalu dikalikan dengan jari-jari lagi
6. Tampilkan Luas
7. Untuk menentukan nilai keliling, kita kalikan 2 dengan pi, lalu kalikan dengan jari-jari
8. Tampilkan Keliling
9. Selesai

## Flowchart:

```mermaid
  flowchart TD
    mulai@{ shape: circ, label: "Mulai" }
    masukkan[/r/]
    condition@{ shape: diamond, label: "r % 7 == 0" }
    proses1[pi = 22/7]
    proses2[pi = 3.14]
    proses3[luas = pi * r * r]
    tam-luas[/luas/]
    proses4[keliling = 2 * pi * r]
    tam-keliling[/keliling/]
    selesai@{ shape: dbl-circ, label: "selesai" }

    mulai --> masukkan --> condition
    condition --> | iya | proses1
    condition --> | tidak | proses2
    proses1 --> proses3
    proses2 --> proses3
    proses3 --> tam-luas
    tam-luas --> proses4 --> tam-keliling --> selesai

```

### Pseudocode:

```
DECLARE re : INTEGER
DECLARE pi : REAL
INPUT re

IF re MOD 7 = 0 THEN
  pi <- 22/7
ELSE
  pi <- 3.14
ENDIF

luas <- pi * re * re
OUTPUT luas

keliling <- 2 * pi * re
OUTPUT keliling
```
