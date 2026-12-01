# Tradesys Edge Multi-Strategy · Crypto

**Live:** https://haedar-collab.github.io/tradesys-edge-multi/

Web app sinyal **Binance Spot long-only** dengan **6 strategi** dalam satu aplikasi. Fondasinya sama dengan Tradesys Edge Crypto v2: regime BTC, relative strength vs BTC, trade plan, sinyal, posisi dan risiko, jurnal, backtest, WebSocket realtime, notifikasi browser dan Telegram. Bedanya ada di mesin setup: Anda memilih strateginya.

> 🇬🇧 **English:** a free single-file Binance Spot long-only signal app with six selectable strategies. Signals only: it never places orders. Deploy by uploading `index.html` to GitHub Pages. Use the **ID | EN** switch in the header.

- **Biaya: Rp0.** Satu file `index.html`, tanpa server, database maupun API key.
- **Data:** Binance Public API dan WebSocket publik; CoinGecko publik untuk float.
- **Aman:** hanya sinyal dan alert. Tidak terhubung ke akun Binance dan tidak pernah memasang order.

---

## 1. Strategi

| # | Strategi | Sumber | Timeframe (konteks → setup → timing) | Entry | R:R min |
|---|---|---|---|---|---|
| 1 | **Precision Zone** | `trading-precision-zone-kb` | Daily → 4H → 1H | Hanya setelah konfirmasi | 1,5 ke TP1 |
| 2 | **Tradesys Edge v2** | `tradesys-rs-crypto` | Daily → 4H → 1H | Buy limit boleh | Min R:R di Settings, ke TP2 |
| 3 | **Harmonic Code** | `trading-harmonic-code-kb` | Daily → 4H → 1H | Limit di tengah PRZ boleh (ABCD: hanya konfirmasi) | Per pola ke TP2: Bat 2, Gartley 1,5, Cypher 1,5, Butterfly 2,5, Crab 3, ABCD 1,5 |
| 4 | **Ichimoku + Fibonacci** | `trading-ichimoku-kb` + `trading-fibonacci-kb` | Daily → 4H → 1H | Hanya setelah candle konfirmasi close | 2,0 ke TP2 |
| 5 | **Scalping** | `trading-scalping-kb` | 1H → 15m → 5m | Hanya setelah trigger | 1,5 ke TP1 |
| 6 | **Price Action** | `trading-price-action-kb` | Daily → 4H → 1H | Candle setelah shift setuju | 1,5 ke TP2 |

Aturan lengkap tiap strategi ada di tab **Entry guide → Strategy rules**. Kartu **analisis per koin** menampilkan checklist strategi (✓ / ✗ / •), skor, dan alasan bila setup belum boleh dieksekusi.

Ringkasan aturan:
- **Precision Zone:** bias EMA 50/200 + struktur HH-HL di Daily (bearish/transisi = stop). Zona demand DBR/RBR di 4H (base 1–5 candle, sharp move ≥2× base, lebar ≤1,5× ATR, belum breached). Skor zona 100 (freshness 30, EMA 25, struktur 25, origin 20): ≤40 lewati, 41–70 watchlist (butuh konfirmasi kuat, ukuran ½), >70 prioritas. Konfirmasi wajib: pola candle bullish di zona 4H atau CHoCH/sweep 1H. SL di bawah distal, TP struktur berikutnya.
- **Tradesys Edge v2:** mesin v2 tanpa perubahan (regime + RS + SMC, entry menurut lebar zona 2,5%, playbook regime).
- **Harmonic Code:** Bat, Gartley, Cypher (C 1,272–1,414 dari XA), Butterfly, Crab/Deep Crab, ABCD dari swing 4H. PRZ = cluster XA + BC extension (atau level XA di dalam rentang BC extension pola) (+AB=CD), lebar ≤2% BTC/ETH, ≤4% altcoin. Market entry butuh ≥2 dari 4 konfirmator (candle reversal, divergence/oversold RSI, volume spike, konfirmasi mikro 1H); ABCD biasa hanya setelah konfirmasi. SL = yang lebih lebar antara 2,5% di luar X / PRZ dan 1,5× ATR. R:R minimum per pola. TP 0,382 AD, 0,618 AD, titik A. **Shark belum otomatis.**
- **Ichimoku + Fibonacci (satu strategi):** Daily di atas Kumo; 4H di atas Kumo, Kijun tidak datar. Fib 38,2–61,8% pada impuls bullish terakhir, skor konfluensi ≥3/5. SL di invalidasi terdekat (di balik Kijun, swing low terakhir, atau kembali ke Kumo; 78,6% hanya cadangan), TP swing high, 127,2%, 161,8%.
- **Scalping (Card 1 trend-following):** tren 1H EMA 9>21>50, skor tren 0–10 (min 4, ½ ukuran di 4–5), anti-choppy, filter ATR, TP1 ≥3× biaya transaksi. Zona EMA 9–21 / EMA 50, trigger candle + ≥2 indikator (RSI 35–50, Stoch, volume, VWAP). Sinyal berlaku 45 menit.
- **Price Action:** checklist 5 pertanyaan; Daily tidak downtrend, lokasi = retest BOS / origin demand / higher low; pullback harus sehat; entry pada candle setelah reaksi (follow-through) atau CHoCH 1H.

Angka yang tidak ditentukan eksplisit oleh ebook (toleransi rasio, buffer ATR, jarak maksimum zona) memakai default yang tertulis di kartu aturan, sehingga bisa diaudit.

---

## 2. Cara memilih strategi
- Dropdown di bawah logo **Tradesys Edge**, atau tombol **Pakai strategi ini** di tab Entry guide.
- Link langsung: `.../index.html?strategy=pz` (`pz`, `tsv2`, `hc`, `ichifib`, `scalp`, `pa`).
- **Setiap strategi punya ruang data sendiri** di browser: sinyal, posisi, jurnal, trading plan, pengaturan dan backup terpisah. Exposure dan batas posisi **tidak** digabung antar strategi, jadi bila menjalankan beberapa strategi dengan modal yang sama, atur `Modal` di Settings masing-masing.
- Pengaturan Telegram/notifikasi dipakai bersama semua strategi.

## 3. Deploy gratis (GitHub Pages)
1. Buat repo baru, misalnya `tradesys-edge-multi`, **Public**.
2. **Add file → Upload files**: `index.html` dan `README.md` → **Commit changes**.
3. **Settings → Pages** → Deploy from a branch → `main` / `(root)` → **Save**.
4. Buka `https://USERNAME.github.io/tradesys-edge-multi/` setelah 1–3 menit.
5. Update: unggah ulang `index.html`.

HP: Chrome Android → ⋮ → **Add to Home screen**; Safari iPhone → Share → **Add to Home Screen**.

## 4. Kapan scan berjalan
- Strategi 4H: saat halaman dibuka, setiap 15 menit selama terbuka, dan 3 menit setelah setiap candle 4H tutup.
- Scalping: setiap 15 menit, sekitar 2,5 menit setelah candle 15m tutup. Halaman harus terbuka agar scan berjalan.
- Sinyal **BUY** selalu dihitung dari candle yang sudah tutup; WebSocket hanya mempercepat tampilan harga dan alert TP/SL.
- Sinyal batal otomatis bila zona jebol (close di bawah zona/stop) atau TP1 tersentuh sebelum diambil; masa berlaku 3 candle timeframe setup.

## 5. Backtest
Backtest per sinyal, per koin (±2 tahun 4H; ±50 hari 15m untuk scalping) dan pool tersedia untuk strategi aktif. Biaya 0,1% per sisi sudah dihitung. **Hasil backtest hanya informasi**, tidak pernah mengubah sinyal. Uji cepat saat build (6 koin besar, ±166 hari 4H, pasar dominan turun) menghasilkan sampel 0–9 trade per koin dan mayoritas avg R negatif. Sampel ini terlalu kecil untuk menilai edge; jalankan pool backtest (100+ trade) dan forward test sebelum memakai uang sungguhan.

## 6. Perbaikan setelah audit (1 Des 2026)
- **Precision Zone & Price Action:** zona/lokasi tidak lagi hilang saat harga berada di dalamnya (sebelumnya terfilter tepat saat konfirmasi dicari).
- **Backtest:** sinyal BUY kini dihitung dari harga konfirmasi (fill), sama dengan sinyal live. Sebelumnya memakai entry rencana sehingga terlalu optimis (Price Action ±0,14R/trade).
- **EMA 200:** kandidat scan dan analisis manual memakai 1000 candle untuk pemanasan indikator, lalu dianalisis pada 300 candle terakhir seperti backtest. Sebelumnya EMA 200 menyimpang 0,8–1,4% dari histori penuh.
- **Harmonic:** R:R minimum per pola, rasio C Cypher dari XA, cluster PRZ menerima rentang BC extension (Crab/Butterfly), SL = yang lebih lebar antara X-based dan 1,5× ATR, ABCD tanpa limit order.
- **Ichimoku + Fibonacci:** SL di balik Kijun / swing low / Kumo sesuai KB, Fib 78,6% hanya sebagai cadangan.

## 7. Batasan
- Long-only spot; pola dan zona bearish tidak dipakai untuk short.
- Precision Zone, Ichimoku-Fib dan Price Action di ebook memakai H1/M15 untuk zona/eksekusi; di sini digeser satu tingkat (zona 4H, trigger 1H) agar konsisten dengan sistem scan 4H. Scalping memakai 15m/5m sesuai buku.
- Label "4H/1H/Daily" di layar bersama diganti otomatis menjadi 15m/5m/1H pada mode Scalping; beberapa teks konteks BTC tetap merujuk Daily.
- Alert Telegram dari workflow GitHub Actions belum ada untuk versi multi; alert dikirim dari halaman web yang terbuka.
- Data tersimpan di `localStorage`. Ganti browser/HP = data kosong; pakai **Settings → Download backup** (per strategi).

**Disclaimer:** alat bantu analisis, bukan nasihat keuangan.
