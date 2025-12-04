# Module-16-3.4-Intermediate
Modul 3.4 Deployment dan Operasionalisasi LLM

# Hands-on Komdigi: Modul 3.4 - LLMOps: Versioning & Serving 🚀

Selamat datang di *repository hands-on* untuk **Modul 3.4 (Advance): Deployment & Operasionalisasi**.

**Tujuan:**
Di modul ini, kita belajar bahwa "Model hanyalah File". Agar berguna, ia harus dikelola versinya dan disajikan (*served*) sebagai API. Notebook ini (`Modul_3_4_MLOps_Serving.ipynb`) mensimulasikan alur kerja MLOps penuh:
1.  **Versioning:** Melacak eksperimen dan mendaftarkan model menggunakan **MLflow**.
2.  **Packaging:** Membuat file konfigurasi **Dockerfile** dan **Kubernetes** secara otomatis.
3.  **Serving:** Menjalankan model sebagai API sederhana (simulasi produksi).

**Materi Praktik:**
* Menggunakan **MLflow** untuk mencatat metrik dan menyimpan artefak model.
* Menulis **Dockerfile** yang *production-ready*.
* Menulis manifest **Kubernetes** (`deployment.yaml`).

**Prasyarat:**
* Akun Google Colab.
* Pemahaman dasar CLI (Command Line Interface).

---

## Cara Menjalankan Notebook

Klik *badge* di bawah untuk membuka *notebook* langsung di Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1gY8whfuhH7RevShWsw2ptvWGY_0-XepT?usp=sharing)

**Hasil yang Diharapkan:**
Anda akan memiliki sistem di mana setiap kali Anda melatih model, ia otomatis tercatat di "Buku Besar" (MLflow), dan Anda memiliki skrip siap pakai untuk membungkusnya jadi Docker Container.
