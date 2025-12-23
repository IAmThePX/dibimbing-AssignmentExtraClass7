# Performance Testing Report – Resonance Website

## 📌 Test Configuration
Pengujian dilakukan menggunakan **Apache JMeter** dengan 3 konfigurasi thread group:

1. **50 Virtual Users**  
   - Ramp-up period: 2 detik  
   - Thread lifetime: 60 detik  

2. **25 Virtual Users**  
   - Ramp-up period: 2 detik  
   - Thread lifetime: 60 detik  

3. **5 Virtual Users**  
   - Ramp-up period: 2 detik  
   - Thread lifetime: 60 detik  

Tujuan: mengukur **responsivitas, throughput, dan kestabilan sistem** pada berbagai tingkat beban.

---

## 📊 Sample Result (GET /login)
Contoh hasil dari salah satu request (`GET /login`):

- **# Samples** : 130  
- **Average** : 286 ms  
- **Min** : 166 ms  
- **Max** : 874 ms  
- **Std. Dev.** : 129.79  
- **Error %** : 0.00%  
- **Throughput** : 9.0/min  
- **Received KB/sec** : 0.03  
- **Avg. Bytes** : 36990.0  

### 🔎 Interpretasi
- **# Samples** → jumlah total request yang dikirim.  
- **Average** → rata-rata waktu respon (ms).  
- **Min/Max** → waktu respon tercepat dan paling lambat.  
- **Std. Dev.** → variasi respon; semakin kecil semakin stabil.  
- **Error %** → persentase error; 0% berarti semua request sukses.  
- **Throughput** → jumlah request per menit yang diproses server.  
- **Received KB/sec** → kecepatan data diterima.  
- **Avg. Bytes** → rata-rata ukuran respon.  

---

## 🧵 Fungsi Multi Thread
- **Thread lebih dari 1** digunakan untuk mensimulasikan beban berbeda.  
- **50 user** → meniru kondisi heavy load.  
- **25 user** → kondisi medium load.  
- **5 user** → kondisi light load.  
- Perbedaan hasil biasanya terlihat pada **average response time** dan **throughput**.  
- Jika jumlah sampel < 100, hasil bisa sedikit fluktuatif karena variasi kecil lebih terasa.  

---

## 📈 Comparison with Previous Load Testing
- **Load testing sebelumnya** hanya fokus pada register & login dengan jumlah user terbatas.  
- **Performance testing kali ini** lebih menekankan pada kestabilan sistem di bawah beban berbeda.  
- Hasil menunjukkan pola yang **mirip**: respon relatif stabil, error % tetap rendah.  
- Perbedaan kecil muncul pada:
  - **Average response time** → sedikit meningkat pada 50 user dibanding 5 user.  
  - **Std. Dev.** → lebih tinggi pada jumlah user besar, menandakan variasi respon lebih lebar.  
  - **Throughput** → meningkat sesuai jumlah user, tetapi tidak linear (ada batas kapasitas server).  

---

## ⚠️ Observations
- Login masih sering dianggap *invalid credential*, sehingga pengujian terbatas pada endpoint login & register.  
- Redirect setelah login tidak konsisten, sehingga tidak bisa menguji fitur internal (dashboard, history, dll.).  
- Email verifikasi tetap mengalami delay, meskipun tidak mempengaruhi langsung hasil JMeter.  

---

## 💡 Recommendations
1. **Stabilkan alur login & verifikasi** agar performance testing bisa mencakup seluruh fitur.  
2. **Optimalkan throughput** dengan load balancing atau caching untuk mengurangi variasi respon pada jumlah user besar.  
3. **Monitoring tambahan**: gunakan server-side metrics (CPU, memory, DB query time) untuk melengkapi hasil JMeter.  
4. **Perbaikan wording error toast** agar lebih informatif, sehingga QA bisa membedakan error login vs verifikasi.  

---

## 📅 Notes
- Hasil dapat sedikit berbeda setiap kali test dijalankan, terutama jika jumlah sampel < 100.  
- Performance testing ini hanya mencakup endpoint login & register karena keterbatasan akses.  
- Assignment dikumpulkan dalam waktu < 7 hari sesuai ketentuan.
