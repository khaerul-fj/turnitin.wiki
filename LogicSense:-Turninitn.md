# 🛡️ LogicSense: The Anomaly Plagiarism Engine

> **Status**: 🟢 Production Ready | **Engine**: Transformer-Based | **Identity**: Anomaly Project

**LogicSense** bukan sekadar alat pengecek kata konvensional. Ini adalah manifestasi dari arsitektur hybrid yang menggabungkan kecerdasan buatan dengan skalabilitas cloud untuk menciptakan sebuah sistem deteksi yang presisi dan independen.

---

## 🏗️ 1. Technical Implementation & Security
LogicSense memisahkan beban kerja untuk menjaga performa tetap optimal melalui tiga layer utama:
*   **Web Layer**: Menggunakan **CodeIgniter 4** untuk menangani Frontend, User Management, dan File Parsing.
*   **AI Layer**: Menggunakan **FastAPI** (Python) sebagai microservice khusus untuk perhitungan semantik.
*   **Data Layer**: Menggunakan **Supabase** untuk infrastruktur database dan cloud storage terpusat.

### 🔐 Security Protocols
Kami menerapkan **Zero-Leak Policy** pada repositori publik dengan menggunakan `.gitignore` untuk melindungi kredensial sensitif:
```text
# Git Security Manifest
.env
codeigniter/vendor/
python_service/venv/
```

## 🧠 2. AI Engine & Semantic Logic
Sistem ini menggunakan model all-MiniLM-L6-v2 untuk mengubah teks mentah menjadi vektor matematis, memungkinkan deteksi terhadap teknik parafrase yang biasanya lolos dari string matching biasa.

### 📐 Mathematical Foundation
Sistem LogicSense menghitung kedekatan makna antar dokumen menggunakan rumus:

$$\text{Similarity} = \cos(\theta) = \frac{\sum_{i=1}^{n} A_i B_i}{\sqrt{\sum_{i=1}^{n} A_i^2} \sqrt{\sum_{i=1}^{n} B_i^2}}$$

**Keterangan:**
*   **$A \cdot B$**: Produk titik (*dot product*) dari vektor dokumen A dan B.
*   **$\|A\| \|B\|$**: Perkalian panjang (*magnitude*) dari masing-masing vektor.
*   **$\theta$**: Sudut antara dua vektor; semakin kecil sudutnya ($\cos \theta$ mendekati 1), semakin mirip dokumen tersebut.

### 💻 Core Logic (Python)
```text
embeddings_user = model.encode(data.teks_user, convert_to_tensor=True)
cosine_scores = util.cos_sim(embeddings_user, embeddings_db)
return {"skor_tertinggi": float(max(cosine_scores[0])) * 100}
```

## ☁️ 3. Cloud Sync & Data Persistence

Integrasi dengan Supabase Cloud memastikan bahwa data referensi bersifat scalable dan selalu tersedia bagi layanan AI tanpa terikat pada penyimpanan lokal.

### 📡 Data Flow
* Request: CI4 mengekstraksi teks dari PDF user dan menarik data referensi dari Supabase via REST API.
* Process: AI Layer (Python) membandingkan data cloud dengan teks input user menggunakan model Transformer.
* Response: Hasil perhitungan dikirim kembali ke dashboard user secara real-time.

---
*"Building a legacy through code. Because being normal is a mistake."*