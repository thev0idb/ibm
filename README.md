# 🧪 QA Architect AI

Aplikasi web **QA Architect AI** adalah asisten QA Engineer virtual berbasis AI yang secara otomatis membuat test case terstruktur dari deskripsi fitur, lalu menyimpannya ke Google Sheets.

> **Pure native** — HTML + CSS + JS murni, tanpa framework, tanpa server, tanpa npm.

---

## ✨ Fitur

- 🤖 Generate test case otomatis via **Google Gemini AI**
- 📋 Mencakup **4 kategori wajib**: Positive, Negative, Edge Case, Security
- 📊 Auto-save ke **Google Sheets** (opsional)
- 🛡️ Guardrails bawaan: anti-hallucination, PII protection, safe security testing
- 💾 Konfigurasi tersimpan di browser (localStorage)

---

## 📁 Struktur File

```
IBM - SB/
├── index.html   ← Aplikasi utama (UI + CSS)
├── config.js    ← Manajemen konfigurasi (localStorage)
├── gemini.js    ← Integrasi Google Gemini API
├── sheets.js    ← Integrasi Google Sheets API
└── app.js       ← Logic utama & rendering chat
```

---

## 🚀 Cara Menjalankan

### Prasyarat
- **Laragon** sudah terinstall dan berjalan

### Langkah

**1. Jalankan Laragon**
Buka Laragon → klik **Start All**

**2. Buka di browser**
```
http://localhost/IBM - SB/
```

**3. Isi Pengaturan**
Klik menu **⚙️ Pengaturan** di sidebar, lalu isi:

| Field | Keterangan | Cara Mendapatkan |
|---|---|---|
| Gemini API Key | Wajib | [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) — gratis |
| Spreadsheet ID | Opsional (untuk save ke Sheets) | Ambil dari URL spreadsheet |
| Sheets API Key | Opsional (untuk save ke Sheets) | Google Cloud Console → Credentials |
| Nama Sheet | Default: `TestCases` | Nama tab di spreadsheet |

Klik **💾 Simpan Pengaturan**.

**4. Mulai pakai**
Buka tab **💬 Chat** → tulis deskripsi fitur → klik **Generate** atau tekan `Ctrl+Enter`.

---

## 🔧 Setup Google Sheets (Opsional)

Jika ingin test case otomatis tersimpan ke spreadsheet:

1. Buat Spreadsheet baru di Google Drive
2. Buka [Google Cloud Console](https://console.cloud.google.com/)
3. Buat project baru → aktifkan **Google Sheets API**
4. Buat **API Key** di menu *APIs & Services → Credentials*
5. Setel sharing spreadsheet ke **Anyone with the link → Editor**
6. Isi `Spreadsheet ID` dan `Sheets API Key` di menu Pengaturan

---

## 💡 Contoh Input

> *"Fitur reset password menggunakan email. User memasukkan email terdaftar, sistem mengirim link OTP yang berlaku 5 menit. Jika email tidak terdaftar, tampilkan pesan error umum demi keamanan."*

Output: test case otomatis mencakup Positive, Negative, Edge Case, dan Security — langsung tersimpan ke Google Sheets.
