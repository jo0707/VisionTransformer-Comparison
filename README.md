# Vision Transformer Comparison

## Deskripsi Proyek

Proyek ini merupakan eksplorasi dan perbandingan tiga arsitektur Vision Transformer untuk klasifikasi gambar makanan Indonesia. Dataset yang digunakan berisi ~1100 gambar dari 5 kelas makanan Indonesia:

-   Nasi Goreng
-   Gado-gado
-   Soto Ayam
-   Rendang
-   Bakso

### Model yang Dibandingkan:

1. **Vision Transformer (ViT)** - `vit_base_patch16_224`
2. **Data-efficient Image Transformer (DeiT)** - `deit_base_patch16_224`
3. **Swin Transformer** - `swin_base_patch4_window7_224`

### Konfigurasi Training:

-   Full model Fine-Tuning
-   Epochs: 10
-   Learning Rate: 1e-5
-   Optimizer: AdamW
-   Weight Decay: 1e-2
-   Data Split: 70% Train, 15% Validation, 15% Test

### Hasil Akurasi (Test Set):

-   **DeiT**: 99%
-   **Swin Transformer**: 98%
-   **ViT**: 96%

## Instalasi & Setup

### Prasyarat

-   Python 3.8 atau lebih tinggi
-   GPU dengan CUDA support (opsional, tetapi direkomendasikan)

### Opsi 1: Menggunakan venv (Virtual Environment)

#### Windows (cmd.exe):

```cmd
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

#### Linux/Mac:

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Opsi 2: Menggunakan uv (Faster Package Installer)

#### Instalasi uv:

```cmd
pip install uv
```

#### Setup Environment dengan uv:

```cmd
uv venv
venv\Scripts\activate
uv pip install -r requirements.txt
```

## Dataset

⚠️ **Penting**: Dataset yang digunakan dalam proyek ini bersifat **confidential** dan hanya tersedia untuk keperluan internal Informatika ITERA.

Jika Anda memerlukan akses ke dataset, silakan hubungi author untuk informasi lebih lanjut.

## Running

1. Pastikan virtual environment sudah aktif
2. Buka file `main.ipynb` dengan Jupyter Notebook, JupyterLab, atau VS Code
3. **Run All Cells** - Notebook dirancang untuk berjalan dari awal hingga akhir secara otomatis

### Tahapan yang Dilakukan:

1. Import libraries
2. Download dataset (otomatis via gdown)
3. Data preprocessing dan augmentasi
4. Training ketiga model (ViT, DeiT, Swin Transformer)
5. Evaluasi dan visualisasi hasil (confusion matrix, learning curves, classification report)

**Note:**

-   Dataset akan diunduh otomatis saat pertama kali menjalankan notebook
-   Training membutuhkan waktu bergantung pada hardware (lebih cepat dengan GPU)
-   Hasil training akan ditampilkan langsung di notebook dengan visualisasi yang lengkap

## Credit

-   **Dataset**: IF25-4041 Dataset - Informatika ITERA
-   **Notebook Layout**: Inspired by [Anna Balatska](https://www.kaggle.com/code/annastasy/pet-image-recognition-with-pytorch)
-   **Code Writing & Formatting**: Gemini 2.5 Pro
-   **Author**: Joshua Palti Sinaga (122141041)
-   **Course**: Deep Learning RA

## Lisensi

Lihat file [LICENSE](report/LICENSE) untuk informasi lebih lanjut.
