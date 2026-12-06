# Membaca Output Statistik — Persiapan UAS Analisis Statistika

Panduan menafsirkan output statistik, disusun khusus untuk ujian yang menguji
**interpretasi**, bukan hitung-hitungan panjang.

**Buka di sini → https://ryo13-ai.github.io/interpretasi-output-anstat/**

---

## Kenapa situs ini ada

Dosen memberi kisi-kisi: soal UAS akan berfokus pada **cara menafsirkan output statistik**.
Hitungan yang muncul paling-paling tambah, kurang, kali, bagi — misalnya menentukan
derajat bebas. Jadi yang perlu dilatih bukan rumus panjang, melainkan **mata yang terlatih
membaca tabel**.

## Isinya

| Halaman | Isi |
|---|---|
| **Beranda** | Lima langkah membaca output apa pun · tabel lengkap rumus derajat bebas · lima salah tafsir yang paling sering |
| **Fondasi** | Enam angka yang selalu ada (SS, df, MS, F, P, R²) dan hubungannya · empat contoh melengkapi tabel ANOVA yang bolong · arti p-value yang benar · hipotesis tiap uji · **12 kalimat kesimpulan siap pakai** |
| **ANOVA** | ANOVA satu arah dan dua arah dibedah angka per angka · plot interaksi (tiga bentuk) · uji Tukey dan huruf pengelompokan · empat plot diagnostik residual |
| **Faktorial** | Tabel efek dan koefisien · diagram Pareto · plot peluang normal efek · main effects plot · interaction plot · model tereduksi · struktur alias dan resolusi |
| **Regresi** | Tabel koefisien dengan T, P, dan VIF · multikolinearitas · keluarga R² · uji lack of fit · titik stasioner dan eigenvalue · ANCOVA dan rata-rata terkoreksi |
| **Latihan** | **30 soal interpretasi** dengan pembahasan yang bisa dibuka-tutup, bisa disaring per topik |

## Cara setiap output dibedah

Setiap output diikuti **daftar keterangan bernomor** yang menjelaskan tiap angka:
dari mana asalnya, apa artinya, dan apa yang harus diperhatikan. Lalu ditutup dengan
**kotak kesimpulan** berisi kalimat yang siap ditulis di lembar jawaban.

## Catatan tentang angkanya

Seluruh output di situs ini **dihitung dari data nyata**, bukan dikarang.
Setiap tabel ANOVA, nilai F, nilai p, R², eigenvalue, dan rata-rata terkoreksi
diverifikasi dengan `numpy` dan `scipy`, sehingga semua angka saling konsisten —
df-nya berjumlah benar, SS-nya berjumlah benar, dan `MS = SS/df` selalu cocok.
Ini penting karena situs ini melatih Anda memeriksa konsistensi tabel.

Beberapa contoh sengaja dipilih untuk mengajarkan hal yang berlawanan dengan dugaan:

- Regresi dengan **R² = 99,8%** tetapi satu prediktornya **P = 0,93** (multikolinearitas, VIF 74)
- RSM dengan **R² = 98,6%** tetapi **lack of fit signifikan** (model tetap salah bentuk)
- ANCOVA yang **membalik urutan** peringkat setelah kovariat dikoreksi
- ANOVA dua arah tanpa ulangan yang membuat efek nyata jadi **tidak terdeteksi**

## Teknis

Situs statis murni — HTML, CSS, dan JavaScript biasa, tanpa kerangka kerja dan tanpa
proses *build*. Rumus dirender dengan [KaTeX](https://katex.org/) dari CDN.
Fitur: mode terang/gelap, daftar isi otomatis, bar progres baca, penyaringan latihan
per topik, tombol buka-semua-pembahasan, dan gaya cetak yang rapi.

Menjalankan secara lokal:

```
python -m http.server 8000
```

## Lisensi

Bebas dipakai dan dibagikan untuk keperluan belajar.
