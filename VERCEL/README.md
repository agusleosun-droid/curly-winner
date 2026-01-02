# OCR Text Extractor 🚀

AI-powered OCR system untuk mengekstrak teks dari gambar menggunakan Claude API.

## ✨ Fitur

- 📸 Upload gambar (drag & drop, click, atau paste Ctrl+V)
- ⚡ Auto-processing otomatis
- 🎨 UI modern dan responsive
- 📊 Statistik hasil (characters, words, lines)
- 📋 Copy to clipboard
- 🔒 Secure (API key di server-side)

## 🚀 Deploy ke Vercel

### 1. Persiapan

**a. Dapatkan Anthropic API Key:**
1. Buka https://console.anthropic.com/
2. Sign up atau login
3. Buat API key baru
4. Copy API key tersebut

**b. Install Vercel CLI (opsional):**
```bash
npm install -g vercel
```

### 2. Deploy via Vercel Dashboard (Paling Mudah!) ⭐

1. **Push ke GitHub:**
   ```bash
   # Buat repo baru di GitHub
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/username/ocr-system.git
   git push -u origin main
   ```

2. **Deploy di Vercel:**
   - Buka https://vercel.com
   - Sign up/login (bisa pakai GitHub)
   - Klik "Add New Project"
   - Import repository GitHub Anda
   - Klik "Deploy"

3. **Set Environment Variable:**
   - Setelah deploy, buka project di dashboard
   - Pilih tab "Settings" → "Environment Variables"
   - Tambahkan variable baru:
     - **Name:** `ANTHROPIC_API_KEY`
     - **Value:** `sk-ant-xxxxx` (API key Anda)
     - **Environment:** Production, Preview, Development (centang semua)
   - Klik "Save"

4. **Redeploy:**
   - Pergi ke tab "Deployments"
   - Klik titik tiga (⋮) pada deployment terbaru
   - Klik "Redeploy"

5. **Selesai! 🎉**
   - Klik "Visit" untuk membuka aplikasi
   - URL: `https://your-project.vercel.app`

### 3. Deploy via Vercel CLI (Alternatif)

```bash
# Login ke Vercel
vercel login

# Deploy
vercel

# Ikuti prompt:
# - Set up and deploy? Yes
# - Which scope? (pilih account Anda)
# - Link to existing project? No
# - Project name? ocr-text-extractor
# - Directory? ./
# - Override settings? No

# Set environment variable
vercel env add ANTHROPIC_API_KEY

# Paste API key Anda, tekan Enter
# Pilih environment: Production, Preview, Development

# Deploy ulang untuk apply env variable
vercel --prod
```

### 4. Struktur Project

```
ocr-vercel/
├── api/
│   └── extract.js          # Serverless function untuk OCR
├── public/
│   └── index.html          # Frontend HTML
├── package.json            # Dependencies
├── vercel.json            # Vercel configuration
├── .env.example           # Template environment variables
├── .gitignore            # Git ignore file
└── README.md             # Dokumentasi ini
```

## 🔧 Development Lokal

1. **Clone repository:**
   ```bash
   git clone <your-repo-url>
   cd ocr-vercel
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Setup environment variables:**
   ```bash
   cp .env.example .env
   # Edit .env dan isi ANTHROPIC_API_KEY Anda
   ```

4. **Run development server:**
   ```bash
   vercel dev
   ```

5. **Buka browser:**
   ```
   http://localhost:3000
   ```

## 📝 Cara Pakai

1. Buka aplikasi di browser
2. Upload gambar dengan 3 cara:
   - Click area upload
   - Drag & drop gambar
   - Screenshot lalu Ctrl+V (paste)
3. Tunggu proses ekstraksi (otomatis)
4. Hasil akan muncul di panel kanan
5. Klik "Copy" untuk copy hasil

## 🛠️ Troubleshooting

### Error: API authentication failed
- Pastikan `ANTHROPIC_API_KEY` sudah di-set di Vercel
- Cek API key masih valid di console.anthropic.com
- Redeploy setelah menambahkan environment variable

### Error: Failed to extract text
- Pastikan gambar berisi teks yang jelas
- Coba dengan gambar yang lebih berkualitas
- Check developer console untuk detail error

### Gambar tidak ter-upload
- Pastikan format gambar: PNG, JPG, JPEG, atau WebP
- Ukuran gambar tidak terlalu besar (< 5MB)
- Browser support clipboard API untuk paste

## 💰 Biaya

- **Vercel:** Gratis (Hobby plan)
- **Anthropic API:** Pay-as-you-go
  - Claude Sonnet 4: ~$3 per 1M input tokens
  - Estimate: ~$0.01 per gambar (tergantung ukuran)

## 🔒 Security

- ✅ API key disimpan di server (tidak exposed ke client)
- ✅ CORS configured
- ✅ No data logging
- ✅ HTTPS by default (Vercel)

## 📱 Browser Support

- ✅ Chrome/Edge (recommended)
- ✅ Firefox
- ✅ Safari
- ⚠️ Paste feature butuh modern browser

## 🎨 Custom Domain (Opsional)

1. Buka project di Vercel Dashboard
2. Pilih "Settings" → "Domains"
3. Tambahkan custom domain Anda
4. Update DNS sesuai instruksi Vercel

## 📄 License

MIT License - Free to use and modify

## 🤝 Support

Jika ada masalah:
1. Check error di browser console (F12)
2. Verify environment variables di Vercel
3. Test dengan gambar sederhana dulu

---

**Happy OCR-ing! 🎉**
