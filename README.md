# 🦺 Sistem Monitoring APD K3 – YOLOv8
**Kelompok 04 – Universitas Brawijaya 2026**  
Capstone: *Implementasi Deteksi Otomatis Alat Pelindung Diri Menggunakan YOLO untuk Monitoring K3 Real-Time*

---

## 📁 Struktur Proyek

```
apd_project/
├── dataset/                  ← Dataset YOLOv8 (dari zip Roboflow)
│   ├── train/images|labels/
│   ├── valid/images|labels/
│   ├── test/images|labels/
│   └── data.yaml
│
├── scripts/
│   ├── train.py              ← Training YOLOv8
│   ├── evaluate.py           ← Evaluasi model (mAP, per-class)
│   └── detect_realtime.py    ← Deteksi real-time via webcam
│
├── utils/
│   ├── violation_handler.py  ← Auto-capture + log ke DB/JSON
│   └── notifier.py           ← Notifikasi email/webhook
│
├── app/
│   └── dashboard.py          ← Dashboard Streamlit
│
├── notebooks/
│   └── APD_Training_Kelompok04.ipynb  ← Notebook lengkap
│
├── captures/                 ← Hasil auto-capture pelanggaran (dibuat otomatis)
├── runs/                     ← Hasil training (dibuat otomatis)
├── requirements.txt
├── docker-compose.yml
└── README.md
```

---

## ⚙️ Setup & Instalasi

### 1. Clone / ekstrak proyek

```bash
cd apd_project
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Siapkan dataset

Letakkan file zip dataset di folder yang sama, lalu ekstrak:

```bash
python -c "
import zipfile
with zipfile.ZipFile('helmet-vest_and_boots_detection_v8i_yolov8.zip') as z:
    z.extractall('dataset')
"
```

Perbarui path di `dataset/data.yaml` agar absolut:

```yaml
train: /path/ke/apd_project/dataset/train/images
val:   /path/ke/apd_project/dataset/valid/images
test:  /path/ke/apd_project/dataset/test/images

nc: 7
names: ['boots', 'helmet', 'no boots', 'no helmet', 'no vest', 'person', 'vest']
```

---

## 🚀 Cara Menjalankan

### A. Training Model

```bash
# Training dasar (yolov8n – paling cepat)
python scripts/train.py --model yolov8n.pt --epochs 50

# Training dengan model lebih besar (rekomendasi untuk GPU RTX 3050+)
python scripts/train.py --model yolov8s.pt --epochs 100 --batch 16

# Argumen lengkap
python scripts/train.py \
  --model yolov8n.pt \
  --epochs 100 \
  --imgsz 640 \
  --batch 16 \
  --device 0 \
  --name apd_kelompok04
```

Best weights akan tersimpan di: `runs/train/apd_kelompok04/weights/best.pt`

---

### B. Evaluasi Model

```bash
python scripts/evaluate.py \
  --weights runs/train/apd_kelompok04/weights/best.pt \
  --split test \
  --save_json
```

Output:
```
  mAP@0.5       : 0.8743  ✅ LULUS target ≥ 0.80
  mAP@0.5:0.95  : 0.5821
  Precision     : 0.8512
  Recall        : 0.8234
  F1-Score      : 0.8371
```

---

### C. Deteksi Real-Time (Webcam)

```bash
# Webcam default
python scripts/detect_realtime.py \
  --weights runs/train/apd_kelompok04/weights/best.pt

# IP Camera / RTSP
python scripts/detect_realtime.py \
  --weights best.pt \
  --source rtsp://192.168.1.100/stream \
  --conf 0.60
```

Tekan `q` untuk keluar.

---

### D. Dashboard Monitoring

```bash
streamlit run app/dashboard.py
```

Buka browser: `http://localhost:8501`

---

### E. Gunakan Jupyter Notebook

```bash
jupyter notebook notebooks/APD_Training_Kelompok04.ipynb
```

Notebook berisi alur lengkap: dataset → training → evaluasi → visualisasi → export.

---

## 🐳 Docker (Opsional)

```bash
# Jalankan semua layanan (deteksi + dashboard + database)
docker-compose up -d

# Lihat log
docker-compose logs -f
```

---

## 📊 Kelas Deteksi

| ID | Kelas       | Tipe           | Warna BBox |
|----|-------------|----------------|------------|
| 0  | boots       | ✅ Kepatuhan   | Hijau      |
| 1  | helmet      | ✅ Kepatuhan   | Hijau      |
| 2  | no boots    | 🔴 Pelanggaran | Merah      |
| 3  | no helmet   | 🔴 Pelanggaran | Merah      |
| 4  | no vest     | 🔴 Pelanggaran | Merah      |
| 5  | person      | ⚪ Referensi   | Biru       |
| 6  | vest        | ✅ Kepatuhan   | Hijau      |

---

## 📈 Target Performa

| Indikator          | Target        |
|--------------------|---------------|
| mAP@0.5            | ≥ 0.80        |
| FPS (GPU RTX 3050) | 15–30 FPS     |
| Latensi notifikasi | < 5 detik     |
| Auto-capture       | ✅ Aktif       |

---

## 🔧 Konfigurasi Notifikasi Email

Edit `utils/notifier.py` atau set environment variables:

```bash
export SMTP_USER="your@gmail.com"
export SMTP_PASS="your_app_password"   # Gmail App Password
export NOTIFY_TO="supervisor@company.com"
```

Untuk Slack/Teams, set:
```bash
export WEBHOOK_URL="https://hooks.slack.com/services/..."
```

---

## 📦 Dataset

- **Sumber**: Roboflow – [helmet-vest-and-boots-detection v8](https://universe.roboflow.com/souha-h2gyn/helmet-vest-and-boots-detection/dataset/8)
- **Lisensi**: Public Domain
- **Total gambar**: ~2.098 (train: 1.685, valid: 142, test: 271)
- **Kelas**: 7 (3 kepatuhan + 3 pelanggaran + 1 person)

---

## 👥 Tim

| Nama                   | NIM             | Peran                    |
|------------------------|-----------------|--------------------------|
| Elvin Darrels Markho   | 235150201111011 | Sistem & Bisnis          |
| Rafly Januar Raharjo   | 235150401111050 | AI Logic & Algoritma     |
| Muhamad Fazri Supani   | 235150701111019 | Backend & Deployment     |
| Zidan Kusuma Putra W.  | 235150307111002 | Computer Vision Engineer |
| Andan Riski Mustari    | 235150301111002 | Video & Camera Engineer  |
| Aqilah Akma            | 235150301111017 | System Integrator        |
