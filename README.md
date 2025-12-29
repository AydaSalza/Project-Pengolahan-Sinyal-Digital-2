# Implementasi FFT dan LMS untuk Reduksi Kebisingan Sinyal Ucapan
## Deskripsi
Repository ini berisi implementasi metode Fast Fourier Transform (FFT) dan Least Mean Square (LMS) untuk reduksi kebisingan pada sinyal ucapan (speech signal). Proyek ini dibuat sebagai bagian dari tugas akhir mata kuliah Pengolahan Sinyal Digital dan berfokus pada perbandingan performa kedua metode dalam meningkatkan kualitas audio.

## Tujuan
1. Menerapkan metode FFT dan LMS untuk proses denoising sinyal ucapan
2. Membandingkan hasil denoising berdasarkan waveform, spektrum frekuensi, dan nilai Signal-to-Noise Ratio (SNR)
3. Mengevaluasi efektivitas masing-masing metode pada audio dataset dan audio rekaman nyata

## Metodologi
1. Preprocessing: band-pass filtering, normalisasi, DC removal, framing, windowing, dan zero-padding
2. FFT-based Denoising: reduksi noise di domain frekuensi menggunakan spectral subtraction
3. LMS-based Denoising: adaptive filtering di domain waktu
4. Evaluasi: analisis waveform, spektrum magnitudo, dan perhitungan SNR

## Hasil Singkat
- Audio dataset: metode LMS memberikan hasil yang lebih konsisten dan mendekati sinyal bersih
- Audio rekaman nyata: metode FFT menunjukkan performa yang lebih stabil pada kondisi noise kompleks

## Tools dan Library
- Python
- NumPy
- SciPy
- Matplotlib
- Jupyter Notebook

## Anggota Kelompok
- Kelompok 2  
1. Jeika Antama S Tarigan	(24031554011)	
2. Ayda’ Nur Salzabillah	(24031554017)

## Catatan
Proyek ini dibuat untuk memenuhi tugas mata kuliah **Pengolahan Sinyal Digital (PSD)** dan bersifat akademis.

