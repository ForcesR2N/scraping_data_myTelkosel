# Proyek Analisis Sentimen MyTelkomsel

## Informasi Proyek

- **Subjek**: Aplikasi MyTelkomsel (com.telkomsel.telkomselcm)
- **Tujuan**: Memenuhi kriteria submission analisis sentimen
- **Target Data**: 10.000 sampel mentah -> preprocessing -> minimal 3.000 sampel bersih
- **Target Akurasi**: 92%+ (minimal 85%)

## PENTING: KETIKA MEMULAI ULANG

**SELALU UPDATE FILE INI SETIAP ADA PROGRESS BESAR**
Baca file ini dari awal untuk memahami progress terakhir sebelum melanjutkan pekerjaan.

---

## Kriteria Submission

### Kriteria Utama

- [x] Data hasil scraping mandiri (86,500 reviews - DONE)
- [x] Ekstraksi fitur dan pelabelan data (Word2Vec, FastText, InSet Lexicon - DONE)
- [x] Algoritma machine learning (Deep Learning - DONE)
- [ ] Akurasi testing set minimal 85% (PERLU DIJALANKAN NOTEBOOK)

### Kriteria Opsional (untuk rating tinggi)

- [x] Menggunakan algoritma deep learning (BiLSTM, CNN-BiLSTM - DONE)
- [ ] Akurasi training & testing > 92% (PERLU DIJALANKAN NOTEBOOK)
- [x] Dataset minimal 3 kelas (Positif, Netral, Negatif - DONE)
- [x] Jumlah data minimal 10.000 sampel (86,500 reviews - DONE)
- [x] 3 percobaan skema pelatihan berbeda (BiLSTM+W2V, BiLSTM+FT, CNN-BiLSTM+FT - DONE)
- [x] Inference/testing dengan output kategorikal (DONE)

### File yang Harus Dikumpulkan

- [x] notebook_pelatihan.ipynb (DONE)
- [x] scraping_code.py atau scraping_code.ipynb (scraping_mytelkomsel.ipynb - DONE)
- [x] requirements.txt (DONE)
- [x] dataset.csv atau dataset.json (mytelkomsel_reviews.csv - DONE)
- [x] (Opsional) inference dalam notebook (DONE - ada di section 18)

---

## Progress Log

### [2025-10-28] - Inisialisasi Proyek

- README.md dibuat
- Struktur proyek direncanakan

### [2025-10-28] - Research & Perencanaan

- Research kombinasi algoritma deep learning untuk sentimen Indonesia
- Hasil research:
  - BiLSTM terbaik untuk sentimen Indonesia (80-87% accuracy)
  - FastText > Word2Vec untuk Indonesian text (93% vs 70-80%)
  - InSet Lexicon untuk pelabelan (3,609 positif + 6,609 negatif kata dengan bobot -5 to +5)
- Finalisasi 3 skema pelatihan (lihat section Rencana Kerja)

### [2025-10-28] - Development Completed

- Scraping selesai: 86,500 reviews dari MyTelkomsel
- Notebook scraping dibuat: scraping_mytelkomsel.ipynb
- Notebook pelatihan dibuat: notebook_pelatihan.ipynb (lengkap dengan semua tahapan)
- Requirements.txt dibuat
- File struktur:
  - scraping_mytelkomsel.ipynb: Scraping Google Play Store
  - notebook_pelatihan.ipynb: Preprocessing, labeling, training 3 skema, tuning, inference
  - mytelkomsel_reviews.csv: Data mentah hasil scraping
  - requirements.txt: Dependencies Python

### [2025-10-28 Malam] - Testing & Bug Fixes (VSCode)

- Fixed dependencies untuk VSCode (bukan Colab):
  - Ganti MPStemmer -> Sastrawi (PySastrawi)
  - Hapus TFKerasPruningCallback (tidak tersedia di lokal)
  - Update requirements.txt
- Fixed classification_report error (tambah labels dan zero_division)
- Notebook berhasil dijalankan sampai selesai
- MASALAH DITEMUKAN:
  1. Model hanya prediksi 2 kelas (kebanyakan Positif, sedikit Netral, hampir tidak ada Negatif)
  2. Inference salah: "Lemot sekali, sering error" diprediksi sebagai POSITIF (harusnya NEGATIF)
  3. Akurasi mungkin bias karena distribusi kelas tidak seimbang

---

## Struktur File Proyek

```
scraping_data/
├── README.md (file ini)
├── scraping_mytelkomsel.ipynb (notebook scraping)
├── mytelkomsel_reviews.csv (hasil scraping mentah ~10k)
├── mytelkomsel_preprocessed.csv (setelah preprocessing ~3k+)
├── notebook_pelatihan.ipynb (training 3 skema)
├── requirements.txt (dependencies)
├── lexicon/
│   ├── inset_lexicon.csv (InSet Lexicon)
│   └── kamus_alay.csv (Slangword dictionary)
└── models/ (saved models)
```

---

## Rencana Kerja

### Fase 1: Data Collection

1. Setup environment dan install dependencies
2. Scraping ulasan MyTelkomsel dari Google Play Store
3. Target: minimal 10.000 sampel untuk rating tinggi
4. Validasi data dan simpan ke CSV

### Fase 2: Data Preparation

1. Download InSet Lexicon dari GitHub (fajri91/InSet)
2. Download Kamus Alay/Slangword dari GitHub
3. Preprocessing lengkap:
   - Text cleaning (mention, hashtag, URL, angka, punctuation)
   - Lowercasing
   - Slangword normalization
   - Stopwords removal (Indonesian + English + custom)
   - Stemming dengan MPStemmer
4. Pelabelan sentimen menggunakan InSet Lexicon:
   - Method: Akumulasi bobot kata
   - 3 Kelas: Positif (skor > threshold), Negatif (skor < -threshold), Netral
5. Validasi data: minimal 3.000 sampel setelah preprocessing

### Fase 3: Model Training (3 Skema)

**Skema 1: BiLSTM + Word2Vec**

- Embedding: Word2Vec (100-300 dim)
- Model: Bidirectional LSTM
- Split: 80/20 atau 70/30

**Skema 2: BiLSTM + FastText**

- Embedding: FastText (n-gram aware)
- Model: Bidirectional LSTM
- Split: 80/20 atau 70/30

**Skema 3: CNN-BiLSTM + FastText**

- Embedding: FastText
- Model: Hybrid CNN-BiLSTM (local features + context)
- Split: 80/20 atau 70/30

**Hyperparameter Tuning:**

- Tool: Optuna (lebih efisien dari GridSearch)
- Parameters: units, dropout, learning rate, batch size

### Fase 4: Evaluation & Inference

1. Evaluasi model (akurasi, precision, recall, F1)
2. Implementasi inference
3. Dokumentasi hasil

### Fase 5: Submission Preparation

1. Generate requirements.txt
2. Pastikan semua file lengkap
3. Zip semua file
4. Final check kriteria

---

## BESOK PAGI - NEXT STEPS

### MASALAH YANG HARUS DIPERBAIKI:

**Root Cause**: Pelabelan dengan InSet Lexicon menghasilkan distribusi sangat tidak seimbang

- Terlalu banyak review berlabel POSITIF
- Hampir tidak ada review NEGATIF
- Model jadi bias, semua diprediksi POSITIF

### SOLUSI YANG AKAN DITERAPKAN:

#### OPSI 1: Fix Threshold Pelabelan (RECOMMENDED - CEPAT)

**Di cell pelabelan (Section 9), adjust threshold:**

```python
def label_sentiment(score, pos_threshold=1.0, neg_threshold=-1.0):  # Naikkan threshold
    if score > pos_threshold:
        return 'positif'
    elif score < neg_threshold:
        return 'negatif'
    else:
        return 'netral'
```

**Langkah:**

1. Ubah threshold di cell Section 9 (pos_threshold=1.0, neg_threshold=-1.0)
2. Re-run dari Section 9 sampai akhir
3. Cek distribusi kelas setelah pelabelan - harus balanced (33%-33%-33% ideal)
4. Jika masih tidak balance, naikkan lagi threshold (2.0, -2.0)

#### OPSI 2: Gunakan Rating Asli untuk Prelabel (ALTERNATIF)

**Tambahkan cell baru sebelum Section 9:**

```python
# Prelabel based on rating, then refine with lexicon
def label_from_rating(row):
    if row['rating'] <= 2:
        return 'negatif'
    elif row['rating'] >= 4:
        return 'positif'
    else:
        # Use lexicon for rating 3 (ambiguous)
        score = calculate_sentiment_score(row['review_clean'], lexicon)
        return 'positif' if score > 0 else 'negatif' if score < 0 else 'netral'

df['sentiment'] = df.apply(label_from_rating, axis=1)
```

#### OPSI 3: Manual Rebalancing (TERAKHIR)

Jika Opsi 1 & 2 gagal, lakukan manual sampling:

- Ambil semua data Negatif
- Sample Positif dan Netral untuk match jumlah Negatif
- Atau upsample Negatif jika terlalu sedikit

### ACTION PLAN BESOK:

1. **Coba Opsi 1 dulu** (paling mudah)

   - Edit threshold di Section 9
   - Re-run Section 9-20
   - Target: distribusi seimbang + akurasi > 85%

2. **Jika Opsi 1 gagal, coba Opsi 2**

   - Tambah cell baru dengan hybrid labeling
   - Re-run dari cell baru sampai akhir

3. **Verifikasi hasil:**

   - Distribusi kelas balanced (print di Section 9)
   - Inference testing benar (Section 18)
   - Akurasi testing > 85% (minimal) atau > 92% (target)

4. **Jika sudah OK:**
   - Save final notebook dengan output
   - Zip semua file
   - Submit

### QUICK START COMMAND BESOK:

Tanya Claude: "Progress terakhir apa? Next step apa?"
Claude akan baca README ini dan langsung kasih solusi.

---

## Catatan Penting

- Hindari overengineering
- Fokus pada hasil yang memenuhi kriteria
- Dokumentasi sederhana dan jelas
- Tidak menggunakan emoji dalam kode/dokumentasi
- SELALU UPDATE README SETIAP ADA PROGRESS

● Sempurna! README sudah diupdate dengan lengkap. Besok pagi tinggal:

1. Tanya: "Progress terakhir apa? Next step apa?"
2. Saya akan baca README dan langsung kasih solusi
3. Fix threshold pelabelan (Opsi 1 - paling cepat)
4. Re-run notebook dari Section 9
5. Verifikasi akurasi dan distribusi
6. Kalau sudah OK, langsung submit
