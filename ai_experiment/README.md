# ai_experiment

Ruang kerja validasi dan kalibrasi model ThinkPath. **Bukan** untuk melatih detektor dari nol: riset
lintas-dataset menunjukkan model terlatih anjlok di konteks baru, dan tidak ada korpus jawaban esai Indonesia
berlabel Bloom. Produksi memakai Winston lalu heuristik untuk skor AI, Groq lalu heuristik untuk Bloom; folder ini mengukur seberapa benar
bobot dan ambang di `backend/apps/analysis/engines/`.

Seluruh eksperimen disajikan sebagai **notebook bertahap** di [`notebooks/`](./notebooks). Urutannya
adalah alurnya: tiap notebook menjawab satu pertanyaan, dan hasilnya menjadi masukan notebook berikutnya.

| Notebook | Pertanyaan |
|---|---|
| [`00_ringkasan_dan_alur`](./notebooks/00_ringkasan_dan_alur.ipynb) | Gambaran alur, status prasyarat tiap tahap, hasil yang pernah tercatat |
| [`01_gold_set`](./notebooks/01_gold_set.ipynb) | Label manusia vs AI tanpa anotator, dan empat jebakan kebocoran |
| [`02_baseline_heuristik`](./notebooks/02_baseline_heuristik.ipynb) | ROC-AUC, mahasiswa jujur yang tertuduh (FPR), ambang aman, sinyal mati/terbalik |
| [`03_tuning_bobot`](./notebooks/03_tuning_bobot.ipynb) | Bobot sinyal dari data, tanpa membocorkan test |
| [`04_rantai_llm_dan_detektor`](./notebooks/04_rantai_llm_dan_detektor.ipynb) | Apakah lapisan Groq dan detektor berbayar mengungguli heuristik? (bagian Groq kini historis: prompt produksi khusus Bloom) |
| [`05_validasi_bloom`](./notebooks/05_validasi_bloom.ipynb) | Kesepakatan antar penilai (langit-langit) lalu akurasi E2 |
| [`06_cekpaham_asr_dan_penilai`](./notebooks/06_cekpaham_asr_dan_penilai.ipynb) | Model ASR dan penilai jawaban lisan terhadap manusia |
| [`07_e1_deteksi_ai`](./notebooks/07_e1_deteksi_ai.ipynb) | E1 pilot: Winston, heuristik, dan Groq pada esai manusia vs AI |
| [`08_cekpaham_asr_fleurs`](./notebooks/08_cekpaham_asr_fleurs.ipynb) | WER, CER, dan latensi ASR Cek Paham pada 687 rekaman FLEURS |
| [`09_e2_bloom`](./notebooks/09_e2_bloom.ipynb) | E2: level Bloom heuristik vs Groq pada jawaban terkontrol |
| [`10_e1_salah_tuduh`](./notebooks/10_e1_salah_tuduh.ipynb) | E1 lanjutan: salah tuduh pada 40 potongan artikel manusia |
| [`11_e2_bloom_soal`](./notebooks/11_e2_bloom_soal.ipynb) | E2 tambahan: soal berlabel Bloom (Indonesia dan Yahya dkk.) |
| [`12_laporan_metrik`](./notebooks/12_laporan_metrik.ipynb) | Keluarga F1 E1/E2 dan WER, ditulis ke [`results/laporan_uji.md`](./results/laporan_uji.md). Tanpa panggilan API |

Tahap yang butuh data, kunci API, atau label manusia melewati dirinya sendiri dengan pesan jelas bila
prasyaratnya belum ada; `00` menampilkan statusnya.

## Hasil utama

| Uji | Angka | Rincian |
|---|---|---|
| E1, salah tuduh pada teks manusia | Winston 11%, heuristik 24%, Groq 60% | [laporan_uji.md](./results/laporan_uji.md) |
| E2, level Bloom oleh Groq | tepat 31%, meleset paling banyak satu level 74% (58 jawaban) | [e2_bloom](./results/e2_bloom/ringkasan.md) |
| Transkripsi Cek Paham | WER 7,1% pada 687 rekaman FLEURS | [asr_fleurs](./results/asr_fleurs/ringkasan.md) |

Sampelnya kecil dan bukan esai mahasiswa. Baca batasannya di tiap laporan.

## Memulai

```bash
cd ai_experiment
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # OPENALEX_MAILTO (opsional), GROQ_API_KEY, WINSTON_API_KEY
jupyter lab notebooks         # atau buka .ipynb di VS Code
python -m unittest discover -s tests
```

Mulai dari `01_gold_set`. Sisi manusia hanya butuh internet; sisi AI butuh `GROQ_API_KEY`.

## Isi folder

```
notebooks/   alur eksperimen (sumber utama; keluaran terakhir ikut tersimpan)
src/         pustaka yang dipanggil notebook: config, openalex, generate, build_gold_set,
             evaluation (cache, sampel seimbang), metrics, agreement, viz, evaluate_*, tune_weights, asr/
tests/       tes alat ukur: metrics, agreement (kappa), WER, cache dan sampel, pembersih generator,
             penilai Cek Paham, percobaan ulang Groq
protocol/    rubrik Bloom, SOP pelabelan, protokol rekaman klip ASR, pelabelan penilai Cek Paham
tools/       label.html: antarmuka pelabelan luring (klik ganda, tanpa server)
data/        gold set, cache skor, label, rekaman (tidak masuk git)
```

`src/` memanggil kode produksi asli dari `backend/apps/analysis` (lewat `bootstrap_backend()`), bukan
salinannya, jadi angka tidak pernah basi diam-diam. Hasil panggilan berbayar disimpan di `data/cache/`
berkunci nama model dan versi; menjalankan ulang tidak membayar dua kali dan aman dihentikan di tengah.

## Aturan yang dijaga

* Perbandingan antar-mesin hanya pada **subset yang sama persis**.
* Test tidak disentuh saat mencari bobot atau ambang; hanya angka test yang boleh dikutip.
* FPR (mahasiswa jujur yang tertuduh) lebih penting daripada recall.
* Bila sebuah lapisan tidak mengungguli heuristik, **cabut lapisannya**; jangan menggeser ambang.
* Abstrak ilmiah bukan esai mahasiswa: angka di sini sah untuk membandingkan sinyal pada teks akademik
  Indonesia, bukan sebagai klaim akurasi pada jawaban tugas.
* Rekaman suara, sesi berlabel, dan label penilai memuat data pribadi; tidak masuk git.
