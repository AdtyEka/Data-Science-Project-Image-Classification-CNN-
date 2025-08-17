# 🖼️ Klasifikasi Gambar dengan Deep Learning

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.8+-orange.svg)](https://tensorflow.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

> **Project klasifikasi gambar menggunakan Convolutional Neural Networks (CNN) dengan TensorFlow/Keras untuk mengklasifikasikan berbagai jenis gambar dengan akurasi tinggi.**

## 📋 Table of Contents

- [✨ Quick Start](#-quick-start)
- [📝 Deskripsi](#-deskripsi)
- [🚀 Fitur Utama](#-fitur-utama)
- [🛠️ Teknologi](#-teknologi)
- [⚡ Instalasi](#-instalasi)
- [🔧 Penggunaan](#-penggunaan)
- [📊 Struktur Project](#-struktur-project)
- [🧪 Model Architecture](#-model-architecture)
- [📈 Performance & Metrics](#-performance--metrics)
- [💡 Tips & Best Practices](#-tips--best-practices)
- [❓ FAQ](#-faq)
- [🔧 Troubleshooting](#-troubleshooting)
- [🤝 Kontribusi](#-kontribusi)

---

## ✨ Quick Start

**Ingin langsung mencoba? Ikuti langkah berikut:**

```bash
# 1. Clone atau download project
git clone <repository-url>
cd klasifikasi-gambar

# 2. Install dependencies
pip install -r requirements.txt

# 3. Jalankan Jupyter Notebook
jupyter notebook Klasifikasi_Gambar.ipynb
```

## 📝 Deskripsi

Project ini mengimplementasikan **deep learning untuk klasifikasi gambar** menggunakan **Convolutional Neural Networks (CNN)**. Model dapat dilatih untuk mengenali berbagai kategori gambar dengan tingkat akurasi tinggi.

### 🎯 Use Cases
- **Klasifikasi Produk**: Mengkategorikan produk e-commerce
- **Medical Imaging**: Deteksi kondisi medis dari X-ray/CT scan
- **Quality Control**: Inspeksi kualitas produk manufaktur  
- **Wildlife Monitoring**: Identifikasi spesies hewan
- **Agricultural**: Deteksi penyakit tanaman
- **Security**: Sistem pengenalan objek keamanan

### 🏆 Highlights
- ✅ **Akurasi tinggi** dengan arsitektur CNN yang dioptimasi
- ✅ **Data augmentation** untuk mengatasi dataset terbatas
- ✅ **Transfer learning** untuk training yang lebih efisien
- ✅ **Preprocessing otomatis** untuk berbagai format gambar
- ✅ **Model evaluation** yang komprehensif
- ✅ **Export model** untuk deployment

## 🚀 Fitur Utama

| Fitur | Status | Deskripsi |
|-------|---------|-----------|
| 🔄 **Data Preprocessing** | ✅ | Resize, normalisasi, dan augmentasi otomatis |
| 🧠 **CNN Architecture** | ✅ | Model CNN dengan multiple layers |
| 📊 **Data Augmentation** | ✅ | Rotation, flip, zoom, brightness |
| 📈 **Training Monitoring** | ✅ | Loss/accuracy plotting real-time |
| 🎯 **Model Evaluation** | ✅ | Confusion matrix, classification report |
| 💾 **Model Saving** | ✅ | Save/load trained models |
| 🔮 **Prediction** | ✅ | Prediksi gambar baru dengan confidence score |
| 📱 **Batch Prediction** | ✅ | Prediksi multiple gambar sekaligus |

## 🛠️ Teknologi

### Core Libraries
| Library | Version | Purpose |
|---------|---------|---------|
| ![Python](https://img.shields.io/badge/Python-3.8+-blue) | 3.8+ | Bahasa pemrograman utama |
| ![TensorFlow](https://img.shields.io/badge/TensorFlow-2.8+-orange) | 2.8+ | Deep learning framework |
| ![Keras](https://img.shields.io/badge/Keras-2.8+-red) | 2.8+ | High-level neural networks API |
| ![OpenCV](https://img.shields.io/badge/OpenCV-4.5+-green) | 4.5+ | Computer vision dan image processing |
| ![NumPy](https://img.shields.io/badge/NumPy-1.21+-blue) | 1.21+ | Operasi numerik dan array |
| ![Pandas](https://img.shields.io/badge/Pandas-1.3+-purple) | 1.3+ | Data manipulation dan analysis |

### Visualization & Development
- **Matplotlib/Seaborn** - Data visualization dan plotting
- **Jupyter Notebook** - Interactive development environment
- **Scikit-learn** - Machine learning utilities dan metrics
- **Pillow (PIL)** - Image processing library

## ⚡ Instalasi

### 📋 Persyaratan Sistem

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **Python** | 3.8+ | 3.9+ |
| **RAM** | 8GB | 16GB+ |
| **Storage** | 2GB | 5GB+ |
| **GPU** | Optional | NVIDIA GPU + CUDA |

### 🔧 Langkah Instalasi

1. **📥 Clone Repository**
   ```bash
   git clone <repository-url>
   cd klasifikasi-gambar
   ```

2. **🐍 Setup Virtual Environment**
   ```bash
   # Membuat virtual environment
   python -m venv venv
   
   # Aktivasi (Windows)
   venv\Scripts\activate
   
   # Aktivasi (macOS/Linux)
   source venv/bin/activate
   ```

3. **📦 Install Dependencies**
   ```bash
   # Install semua requirements
   pip install -r requirements.txt
   
   # Atau install manual
   pip install tensorflow opencv-python numpy pandas matplotlib seaborn scikit-learn jupyter
   ```

4. **✅ Verifikasi Instalasi**
   ```bash
   python -c "import tensorflow as tf; print('TensorFlow version:', tf.__version__)"
   python -c "import cv2; print('OpenCV version:', cv2.__version__)"
   ```

## 🔧 Penggunaan

### 🗂️ Persiapan Dataset

Organize dataset dalam struktur folder berikut:

```
📁 dataset/
├── 📁 train/
│   ├── 📁 kelas_1/          # Contoh: cats/
│   │   ├── 🖼️ gambar1.jpg
│   │   ├── 🖼️ gambar2.jpg
│   │   └── 🖼️ ...
│   ├── 📁 kelas_2/          # Contoh: dogs/
│   │   ├── 🖼️ gambar1.jpg
│   │   └── 🖼️ ...
│   └── 📁 kelas_3/          # Contoh: birds/
│
├── 📁 validation/
│   ├── 📁 kelas_1/
│   ├── 📁 kelas_2/
│   └── 📁 kelas_3/
│
└── 📁 test/
    ├── 📁 kelas_1/
    ├── 📁 kelas_2/
    └── 📁 kelas_3/
```

### 🚀 Menjalankan Training

1. **📓 Buka Jupyter Notebook**
   ```bash
   jupyter notebook
   # Atau gunakan Jupyter Lab
   jupyter lab
   ```

2. **▶️ Jalankan Notebook**
   - Buka file `Klasifikasi_Gambar.ipynb`
   - Jalankan cell secara berurutan (`Shift + Enter`)
   - Monitor progress training melalui grafik

3. **⚙️ Konfigurasi Model**
   ```python
   # Contoh konfigurasi dalam notebook
   CONFIG = {
       'IMAGE_SIZE': (224, 224),
       'BATCH_SIZE': 32,
       'EPOCHS': 50,
       'LEARNING_RATE': 0.001,
       'VALIDATION_SPLIT': 0.2
   }
   ```

### 🔮 Prediksi Gambar Baru

```python
# Contoh kode prediksi
import tensorflow as tf
from tensorflow.keras.preprocessing import image
import numpy as np

# Load model yang sudah dilatih
model = tf.keras.models.load_model('models/best_model.h5')

# Fungsi prediksi
def predict_image(img_path, model):
    img = image.load_img(img_path, target_size=(224, 224))
    img_array = image.img_to_array(img)
    img_array = np.expand_dims(img_array, axis=0)
    img_array /= 255.0
    
    predictions = model.predict(img_array)
    predicted_class = np.argmax(predictions[0])
    confidence = np.max(predictions[0])
    
    return predicted_class, confidence

# Contoh penggunaan
class_name, confidence = predict_image('path/to/image.jpg', model)
print(f"Prediksi: {class_name}, Confidence: {confidence:.2%}")
```

## 📊 Struktur Project

```
🗂️ klasifikasi-gambar/
├── 📁 dataset/                 # Dataset training dan testing
│   ├── 📁 train/
│   ├── 📁 validation/
│   └── 📁 test/
│
├── 📁 models/                  # Model yang tersimpan
│   ├── 💾 best_model.h5       # Model terbaik
│   ├── 💾 checkpoint.h5       # Model checkpoint
│   └── 📄 model_config.json   # Konfigurasi model
│
├── 📁 notebooks/               # Jupyter notebooks
│   ├── 📓 Klasifikasi_Gambar.ipynb    # Notebook utama
│   ├── 📓 Data_Exploration.ipynb      # Analisis dataset
│   └── 📓 Model_Evaluation.ipynb      # Evaluasi model
│
├── 📁 src/                     # Source code (opsional)
│   ├── 🐍 data_preprocessing.py
│   ├── 🐍 model_architecture.py
│   └── 🐍 utils.py
│
├── 📁 results/                 # Hasil training dan evaluasi
│   ├── 📊 training_history.png
│   ├── 📊 confusion_matrix.png
│   └── 📄 classification_report.txt
│
├── 📄 requirements.txt         # Dependencies
├── 📄 README.md               # Dokumentasi
├── 📄 .gitignore              # Git ignore file
└── 📄 LICENSE                 # License file
```

## 🧪 Model Architecture

### 🏗️ CNN Architecture Overview

```python
Model: "sequential"
_________________________________________________________________
Layer (type)                 Output Shape              Param #   
=================================================================
conv2d (Conv2D)              (None, 222, 222, 32)     896       
_________________________________________________________________
max_pooling2d (MaxPooling2D) (None, 111, 111, 32)     0         
_________________________________________________________________
conv2d_1 (Conv2D)            (None, 109, 109, 64)     18496     
_________________________________________________________________
max_pooling2d_1 (MaxPooling  (None, 54, 54, 64)       0         
_________________________________________________________________
conv2d_2 (Conv2D)            (None, 52, 52, 128)      73856     
_________________________________________________________________
max_pooling2d_2 (MaxPooling  (None, 26, 26, 128)      0         
_________________________________________________________________
flatten (Flatten)            (None, 86528)             0         
_________________________________________________________________
dropout (Dropout)            (None, 86528)             0         
_________________________________________________________________
dense (Dense)                (None, 512)               44302848  
_________________________________________________________________
dropout_1 (Dropout)          (None, 512)               0         
_________________________________________________________________
dense_1 (Dense)              (None, num_classes)       varies    
=================================================================
```

### 🔧 Layer Explanation

| Layer Type | Purpose | Parameters |
|------------|---------|------------|
| **Conv2D** | Feature extraction dari gambar | Kernel size: 3x3, ReLU activation |
| **MaxPooling2D** | Reduce dimensionality, retain important features | Pool size: 2x2 |
| **Dropout** | Prevent overfitting | Rate: 0.3-0.5 |
| **Dense** | Final classification | Neurons: 512, Softmax output |

### ⚙️ Hyperparameters

```python
HYPERPARAMETERS = {
    'learning_rate': 0.001,
    'batch_size': 32,
    'epochs': 50,
    'optimizer': 'Adam',
    'loss_function': 'categorical_crossentropy',
    'metrics': ['accuracy'],
    'early_stopping_patience': 10,
    'reduce_lr_patience': 5
}
```

## 📈 Performance & Metrics

### 🎯 Model Evaluation Metrics

| Metric | Description | Target |
|--------|-------------|--------|
| **Accuracy** | Persentase prediksi yang benar | >90% |
| **Precision** | Tingkat ketepatan prediksi positif | >0.85 |
| **Recall** | Tingkat deteksi kelas positif | >0.85 |
| **F1-Score** | Harmonic mean precision & recall | >0.85 |

### 📊 Performance Benchmarks

```python
# Contoh hasil evaluasi
Classification Report:
              precision    recall  f1-score   support
    class_1      0.92      0.89      0.90       100
    class_2      0.88      0.94      0.91       100
    class_3      0.91      0.87      0.89       100
    
    accuracy                          0.90       300
   macro avg      0.90      0.90      0.90       300
weighted avg      0.90      0.90      0.90       300
```

### 📉 Training Progress

```python
# Monitor metrics selama training
Epoch 50/50
- loss: 0.1234
- accuracy: 0.9567
- val_loss: 0.2345
- val_accuracy: 0.8901
```

## 💡 Tips & Best Practices

### 📚 Data Preparation

1. **📏 Ukuran Dataset**
   - **Minimum**: 100 gambar per kelas
   - **Recommended**: 1000+ gambar per kelas
   - **Rasio**: 70% train, 20% validation, 10% test

2. **🖼️ Kualitas Gambar**
   - Resolusi konsisten (224x224 atau 299x299)
   - Format: JPG, PNG
   - Lighting dan angle yang bervariasi
   - Background yang beragam

3. **⚖️ Class Balance**
   - Pastikan jumlah gambar setiap kelas seimbang
   - Gunakan techniques seperti SMOTE jika imbalanced
   - Monitor class distribution

### 🚀 Training Optimization

1. **🔄 Data Augmentation**
   ```python
   data_gen = ImageDataGenerator(
       rotation_range=20,
       width_shift_range=0.2,
       height_shift_range=0.2,
       horizontal_flip=True,
       zoom_range=0.2,
       brightness_range=[0.8, 1.2]
   )
   ```

2. **📈 Learning Rate Scheduling**
   ```python
   lr_scheduler = ReduceLROnPlateau(
       monitor='val_loss',
       factor=0.5,
       patience=5,
       min_lr=1e-7
   )
   ```

3. **⏹️ Early Stopping**
   ```python
   early_stop = EarlyStopping(
       monitor='val_loss',
       patience=10,
       restore_best_weights=True
   )
   ```

### 🎯 Model Optimization

1. **🔄 Transfer Learning**
   - Gunakan pre-trained models (VGG16, ResNet50, EfficientNet)
   - Fine-tune layers terakhir
   - Freeze early layers

2. **🧠 Regularization**
   - Dropout (0.3-0.5)
   - L1/L2 regularization
   - Batch normalization

3. **📊 Cross-Validation**
   - K-fold cross-validation
   - Stratified sampling
   - Multiple train/validation splits

## ❓ FAQ

### ❔ Pertanyaan Umum

**Q: Berapa lama waktu training yang dibutuhkan?**
A: Tergantung dataset dan hardware:
- CPU: 2-10 jam (dataset kecil)
- GPU: 15-60 menit (dataset kecil)
- Dataset besar bisa memakan waktu beberapa hari

**Q: Apakah bisa menggunakan gambar dengan format lain selain JPG/PNG?**
A: Ya, tetapi sebaiknya convert ke JPG/PNG terlebih dahulu untuk konsistensi.

**Q: Bagaimana jika dataset saya tidak seimbang?**
A: Gunakan techniques seperti:
- Class weighting
- Data augmentation untuk kelas minority
- SMOTE atau oversampling
- Undersampling untuk kelas majority

**Q: Akurasi model saya rendah, apa yang harus dilakukan?**
A: Coba langkah berikut:
1. Tambah data training
2. Improve data quality
3. Tuning hyperparameter
4. Gunakan transfer learning
5. Add more data augmentation

**Q: Apakah model bisa dijalankan di mobile/edge device?**
A: Ya, dengan:
- TensorFlow Lite untuk mobile
- ONNX untuk deployment
- Model quantization untuk ukuran lebih kecil

### 💾 Model Deployment

**Q: Bagaimana cara deploy model ke production?**
A: Beberapa options:
- **Flask/FastAPI**: Web service
- **TensorFlow Serving**: Scalable serving
- **Docker**: Containerization
- **Cloud platforms**: AWS SageMaker, Google AI Platform

## 🔧 Troubleshooting

### 🚫 Common Issues & Solutions

#### 💾 Memory Issues

**Problem**: `ResourceExhaustedError: OOM when allocating tensor`

**Solutions**:
```python
# 1. Reduce batch size
BATCH_SIZE = 16  # atau lebih kecil

# 2. Reduce image size
IMAGE_SIZE = (128, 128)  # dari (224, 224)

# 3. Enable memory growth (GPU)
gpus = tf.config.experimental.list_physical_devices('GPU')
if gpus:
    tf.config.experimental.set_memory_growth(gpus[0], True)

# 4. Use mixed precision
policy = tf.keras.mixed_precision.Policy('mixed_float16')
tf.keras.mixed_precision.set_global_policy(policy)
```

#### 🐌 Slow Training

**Problem**: Training sangat lambat

**Solutions**:
1. **Enable GPU acceleration**:
   ```bash
   pip install tensorflow-gpu
   ```

2. **Optimize data pipeline**:
   ```python
   dataset = dataset.cache().prefetch(tf.data.AUTOTUNE)
   ```

3. **Use transfer learning**:
   ```python
   base_model = tf.keras.applications.ResNet50(
       weights='imagenet',
       include_top=False
   )
   ```

#### 📈 Overfitting

**Problem**: Training accuracy tinggi, validation accuracy rendah

**Solutions**:
```python
# 1. Add dropout
model.add(Dropout(0.5))

# 2. Data augmentation
ImageDataGenerator(
    rotation_range=30,
    width_shift_range=0.3,
    height_shift_range=0.3
)

# 3. Early stopping
EarlyStopping(patience=10)

# 4. Reduce model complexity
# Kurangi jumlah neurons/layers
```

#### 📉 Poor Performance

**Problem**: Akurasi model rendah

**Solutions**:
1. **Check data quality**:
   - Labels benar?
   - Images corrupted?
   - Class distribution balanced?

2. **Improve model**:
   ```python
   # Transfer learning
   base_model = tf.keras.applications.EfficientNetB0(
       weights='imagenet',
       include_top=False
   )
   ```

3. **Hyperparameter tuning**:
   ```python
   # Grid search atau random search
   learning_rates = [0.001, 0.0001, 0.00001]
   batch_sizes = [16, 32, 64]
   ```

#### 🐛 Import Errors

**Problem**: `ModuleNotFoundError`

**Solutions**:
```bash
# 1. Reinstall requirements
pip uninstall -r requirements.txt -y
pip install -r requirements.txt

# 2. Check Python version
python --version  # Harus 3.8+

# 3. Virtual environment
python -m venv fresh_env
fresh_env\Scripts\activate
pip install -r requirements.txt
```

### 🆘 Getting Help

Jika masih mengalami masalah:

1. **📞 Check error logs**: Lihat full error message
2. **🔍 Search issues**: Cari di Stack Overflow/GitHub Issues
3. **📧 Contact support**: email@example.com
4. **💬 Community**: Join Discord/Telegram group
5. **📖 Documentation**: Baca TensorFlow docs

## 🤝 Kontribusi

Kami menyambut kontribusi dari komunitas! 

### 🌟 Cara Berkontribusi

1. **🍴 Fork repository**
2. **🌿 Buat branch fitur**:
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **💾 Commit changes**:
   ```bash
   git commit -m 'Add amazing feature'
   ```
4. **🚀 Push ke branch**:
   ```bash
   git push origin feature/amazing-feature
   ```
5. **🔄 Buat Pull Request**

### 📝 Contribution Guidelines

- **Code style**: Follow PEP 8
- **Documentation**: Update README jika perlu
- **Testing**: Add tests untuk fitur baru
- **Issues**: Gunakan issue templates

### 🎯 Areas for Contribution

- [ ] **New model architectures** (Vision Transformer, EfficientNet)
- [ ] **Data augmentation techniques**
- [ ] **Model optimization** (pruning, quantization)
- [ ] **Deployment examples** (Docker, K8s, Cloud)
- [ ] **UI/Dashboard** untuk model monitoring
- [ ] **Automated hyperparameter tuning**

---

## 📄 License

Project ini menggunakan **MIT License**. Lihat file [LICENSE](LICENSE) untuk detail lengkap.

## 👨‍💻 Author & Maintainers

**👤 Primary Author**
- **Name**: [Nama Anda]
- **Email**: email@example.com
- **LinkedIn**: [linkedin.com/in/username](https://linkedin.com/in/username)
- **GitHub**: [@username](https://github.com/username)

**🤝 Contributors**
- Lihat [Contributors page](https://github.com/username/repo/contributors)

## 📞 Support & Community

### 💬 Community

- **💬 Discord**: [Join our Discord](https://discord.gg/example)
- **📱 Telegram**: [Telegram Group](https://t.me/example)
- **🐦 Twitter**: [@project_name](https://twitter.com/project_name)

### 🆘 Support Channels

- **🐛 Bug Reports**: [GitHub Issues](https://github.com/username/repo/issues)
- **💡 Feature Requests**: [GitHub Discussions](https://github.com/username/repo/discussions)
- **📧 Email Support**: support@example.com
- **📖 Documentation**: [Wiki](https://github.com/username/repo/wiki)

### 📊 Project Status

- **🔄 Status**: Active Development
- **📅 Last Updated**: January 2025
- **🏷️ Current Version**: v1.0.0
- **🛣️ Roadmap**: [Project Roadmap](https://github.com/username/repo/projects)

---

<div align="center">

**⭐ Star this repo if you find it helpful! ⭐**

[![GitHub stars](https://img.shields.io/github/stars/username/repo.svg?style=social&label=Star)](https://github.com/username/repo)
[![GitHub forks](https://img.shields.io/github/forks/username/repo.svg?style=social&label=Fork)](https://github.com/username/repo/fork)

**Happy Coding! 🎉🚀**

*Built with ❤️ by the community*

</div>