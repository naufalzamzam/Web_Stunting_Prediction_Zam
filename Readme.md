# Dev_Weekend_WD — Aplikasi Prediksi Stunting

Aplikasi prediksi stunting balita yang menggabungkan **Laravel** (frontend & manajemen data) dengan **FastAPI** (model machine learning) sebagai layanan prediksi.

Repo: [Aimannawal/Dev_Weekend_WD](https://github.com/Aimannawal/Dev_Weekend_WD)

## Menjalankan Aplikasi

Butuh dua terminal yang jalan bersamaan.

### Terminal 1 — FastAPI

```bash
cd Dev_Weekend_ML
python -m venv venv
venv\Scripts\activate
pip install -r requirement.txt
uvicorn main:app --reload --port 8001
```

### Terminal 2 — Laravel

```bash
cd stunting-laravel
composer install
copy .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

## Akses di Browser

| URL | Halaman |
|---|---|
| http://127.0.0.1:8000/stunting/create | Form input prediksi |
| http://127.0.0.1:8000/stunting | Riwayat prediksi |
| http://127.0.0.1:8000/stunting/{id} | Detail hasil prediksi |
| http://127.0.0.1:8001/docs | Swagger FastAPI |

## Endpoint & Halaman

### Laravel Routes

| Method | URL | Name | Fungsi |
|---|---|---|---|
| GET | /stunting | stunting.index | Daftar riwayat prediksi |
| GET | /stunting/create | stunting.create | Form input |
| POST | /stunting | stunting.store | Proses + simpan prediksi |
| GET | /stunting/{id} | stunting.show | Detail hasil prediksi |

### FastAPI Endpoints

| Method | URL | Fungsi |
|---|---|---|
| GET | http://127.0.0.1:8001/ | Health check |
| POST | http://127.0.0.1:8001/predict | Prediksi stunting |

## Alur Kerja Aplikasi

```
User isi form (create.blade.php)
        ↓
Laravel validate input
        ↓
StuntingPredictionService::predict()
        ↓
HTTP POST → FastAPI :8001/predict
        ↓
FastAPI preprocessing + model inference
        ↓
Response JSON: { prediction_code, prediction_status, probability }
        ↓
Laravel simpan ke tabel stunting_predictions
        ↓
Redirect ke show.blade.php (hasil prediksi)
```

## Struktur File Laravel

```
app/
├── Http/
│   └── Controllers/
│       └── StuntingPredictionController.php
├── Models/
│   └── StuntingPrediction.php
└── Services/
    └── StuntingPredictionService.php
database/
└── migrations/
    └── xxxx_create_stunting_predictions_table.php
resources/
└── views/
    └── stunting/
        ├── create.blade.php
        ├── show.blade.php
        └── index.blade.php
routes/
└── web.php
```

## Input Data & Validasi

| Field | Tipe | Nilai Valid |
|---|---|---|
| nama_balita | string | opsional |
| usia_bulan | integer | 0–60 |
| jenis_kelamin | string | L atau P |
| berat_lahir_kg | float | > 0 |
| panjang_lahir_cm | float | > 0 |
| asi_eksklusif | string | Ya atau Tidak |
| protein_harian | float | > 0 |
| frekuensi_makan | integer | > 0 |
| tinggi_ibu_cm | float | > 0 |
| riwayat_diare | integer | >= 0 |
| pendapatan_keluarga | float | > 0 |
| sanitasi_layak | string | Ya atau Tidak |
| imunisasi_lengkap | string | Ya atau Tidak |
| risk_score | float | bebas |

## Output Prediksi

```json
{
    "status": "success",
    "prediction_code": 0,
    "prediction_status": "Tidak Stunting",
    "probability_stunting_percent": 12.45
}
```

| Field | Keterangan |
|---|---|
| prediction_code | 0 = Tidak Stunting, 1 = Stunting |
| prediction_status | Label teks hasil prediksi |
| probability_stunting_percent | Probabilitas stunting dalam persen |