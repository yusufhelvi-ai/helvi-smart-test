# Aturan Perhitungan Skor — Helvi Smart Test

Status: versi 2 (placeholder norma). Angka acuan belum berasal dari data sampel.

## 1. Data per jawaban
- Setiap soal punya kategori, tingkat kesulitan d (1 mudah, 2 sedang, 3 sulit), jumlah pilihan, dan indeks jawaban benar.
- Setiap jawaban dicatat sebagai pasangan (soal, benar/salah).

## 2. Skor mentah
- Skor mentah = jumlah jawaban benar dari 20 soal.
- Dipakai hanya untuk tampilan dan rincian kategori.

## 3. Parameter soal (placeholder)
- Kesulitan b per tingkat: d1 = −1,5; d2 = 0; d3 = +1,5 (skala logit).
- Daya beda a = 1 untuk semua soal.
- Peluang menebak c = 1 ÷ jumlah pilihan (misalnya 1/4 untuk empat pilihan).
- Probabilitas benar: P(θ) = c + (1 − c) × 1 / (1 + e^−(θ − b)).

## 4. Estimasi kemampuan (θ)
- Metode: EAP (Expected A Posteriori) dengan prior normal standar N(0,1).
- Grid θ dari −4 sampai +4, langkah 0,05.
- Untuk setiap θ: log-likelihood semua jawaban + log prior.
- θ_hat = rata-rata posterior; SE = simpang baku posterior.
- EAP dipilih karena selalu menghasilkan nilai terbatas, sehingga jawaban semua benar atau semua salah tidak menghasilkan nilai tak hingga.

## 5. Transformasi ke skala IQ
- z = (θ_hat − μ_usia) ÷ σ_usia, dengan μ dan σ dari norma kelompok usia.
- Skor IQ = 100 + 15 × z (deviation IQ, mean 100, SD 15).
- Skor IQ dibulatkan lalu dibatasi 40–160.
- Persentil = Φ(z) × 100, dengan Φ fungsi distribusi normal kumulatif.
- Rentang kepercayaan 95%: IQ ± 1,96 × 15 × SE ÷ σ.

## 6. Norma (belum ada)
- Saat ini μ = 0 dan σ = 1 untuk semua kelompok usia. Artinya skala mengikuti populasi acuan standar, bukan populasi anak Indonesia.
- Setelah ada data mentah dari sampel per kelompok usia, lakukan:
  1. Kalibrasi b tiap soal dari proporsi benar dan daya beda (model IRT).
  2. Hitung θ untuk setiap peserta dengan rumus di atas.
  3. Hitung μ dan σ θ per kelompok usia. Ganti konstanta REF dengan nilai per kelompok.

## 7. Batasan
- Rumus ini meniru prinsip deviation IQ dan IRT, tetapi nilai parameter dan norma masih placeholder.
- Skor per kelompok usia belum sebanding sampai soal dikalibrasi bersama.
- Hasil hanya untuk hiburan dan latihan, bukan hasil psikometri resmi.
