# 🧠 LogicSense: Intelligence Plagiarism Detection

Selamat datang di dokumentasi resmi **LogicSense**. Proyek ini adalah sistem deteksi plagiarisme hybrid yang dirancang untuk memastikan orisinalitas karya melalui analisis semantik.

## 📑 Daftar Isi
* [Arsitektur Sistem](#-arsitektur-sistem)
* [Metodologi AI](#-metodologi-ai)
* [Integrasi Cloud](#-integrasi-cloud)

## 🏗️ Arsitektur Sistem
LogicSense menggunakan pendekatan **Hybrid-Service**:
1. **Web Layer (CodeIgniter 4)**: Menangani manajemen file dan UI.
2. **AI Layer (FastAPI)**: Menghitung skor kemiripan secara asinkron.
3. **Cloud Layer (Supabase)**: Penyimpanan data referensi terpusat.

## 🧪 Metodologi AI
Sistem ini tidak menggunakan pencocokan kata mentah. Kami mengimplementasikan **Semantic Similarity** menggunakan model `all-MiniLM-L6-v2`. Hal ini memungkinkan sistem mendeteksi kecurangan meskipun penulis melakukan parafrase kalimat.

---
*"Building a legacy through code. LogicSense is part of the Anomaly journey."*