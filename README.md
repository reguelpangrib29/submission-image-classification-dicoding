# Proyek Klasifikasi Gambar - Animals-10

Submission "Belajar Fundamental Deep Learning" (Dicoding).

## Ringkasan
- **Dataset :** Animals-10 (26179 gambar, 10 kelas, resolusi asli tidak seragam)
- **Model   :** Transfer learning MobileNetV2 di dalam Sequential + head Conv2D/MaxPooling2D
- **Akurasi :** train 96.98% | validation 95.42% | test 95.01%

## Kriteria Wajib
1. Dataset >1000 gambar  -> 26179 gambar
2. Bukan RPS/X-Ray       -> Animals-10
3. Split train/val/test  -> 70%/15%/15% stratified
4. Sequential+Conv2D+Pool-> ada di arsitektur model
5. Akurasi >=85%         -> train 97%, test 95%
6. Plot akurasi & loss   -> tersedia
7. SavedModel/TFLite/TFJS-> ketiganya disimpan

## Saran (rating 5) yang diterapkan
- Callback (EarlyStopping, ReduceLROnPlateau, ModelCheckpoint, custom 95%)
- Resolusi gambar asli tidak seragam (dibuktikan di EDA)
- Dataset >10.000 gambar (26179)
- Akurasi train & test >=95%
- 10 kelas (>=3)
- Inference TF-Lite + bukti di notebook

## Struktur
submission/
├── tfjs_model/   (model.json + *.bin)
├── tflite/       (model.tflite + label.txt)
├── saved_model/  (saved_model.pb + variables/)
├── notebook.ipynb
├── notebook.py
├── README.md
└── requirements.txt

## Kelas
butterfly, cat, chicken, cow, dog, elephant, horse, sheep, spider, squirrel
