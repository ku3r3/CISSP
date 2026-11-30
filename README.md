Bootcamp Information System Security Protection (30 Nov - 4 Des 2026)

HARI 1: Risk Management & Policy Breach
Waktu: 45 Menit | Topik: Domain 1 - Security & Risk Management
🎯 Tujuan Pembelajaran

    Memahami perhitungan risiko kuantitatif (SLE, ARO, ALE)
    Mampu menggunakan perintah dasar Linux untuk analisis dokumen kebijakan
    Memahami konsep Due Care dan Due Diligence

📋 Langkah-Langkah Pengerjaan <br >
Langkah 1: Persiapan Lingkungan Kerja <br >
Buka Web Terminal (http://103.89.3.71:7681) <br >

Langkah 2: Analisis Skenario Risiko <br >
Baca skenario risiko yang diberikan: <br >
    cat /home/ctf-lab/day1/risk_scenario.txt <br >

Langkah 3: Hitung Risiko (Kerjakan Manual di Kertas/Spreadsheet) <br >
Gunakan rumus berikut: <br >

    SLE = AV × EF 
    ALE = SLE × ARO 

Langkah 4: Analisis Kebijakan Keamanan <br >
Baca file kebijakan dan cari kelemahan: <br >
    cat /home/ctf-lab/day1/security_policy.txt <br >
Pertanyaan Analisis: <br >

    Apakah kebijakan password "minimal 8 karakter" sudah sesuai dengan standar modern (NIST SP 800-63B)?
    Apa yang hilang dari kebijakan tersebut? (Hint: MFA, panjang minimum, complexity)

Langkah 5: Temukan Flag Hari 1 <br >
Pertanyaan Refleksi <br >

    Jika perusahaan Anda memiliki 5 aset kritis, bagaimana cara Anda memprioritaskan perlindungan?
    Apa perbedaan antara Due Care dan Due Diligence dalam konteks kebijakan di atas?

🟡 HARI 2: Asset Security & Cryptography <br >
Waktu: 60 Menit | Topik: Domain 2 - Asset Security & Domain 3 - Security Architecture <br >
🎯 Tujuan Pembelajaran <br >

    Memahami konsep hashing untuk integritas data
    Mampu melakukan enkripsi/dekripsi simetris menggunakan OpenSSL
    Memahami perbedaan Clearing, Purging, Destroying pada media penyimpanan

📋 Langkah-Langkah Pengerjaan <br >
Langkah 1: Persiapan <br >

Langkah 2: Verifikasi Integritas Data (Hashing) <br >
Pertanyaan: Apakah hash yang Anda hitung sama dengan hash di data_hash.txt? <br >

Langkah 3: Demonstrasi Avalanche Effect <br >
Pengamatan: Bandingkan hash asli vs hash modifikasi. Meskipun hanya 1 spasi yang ditambah, hash berubah total! Ini disebut Avalanche Effect. <br >

Langkah 4: Dekripsi File Rahasia <br >
File secret.enc terenkripsi dengan AES-256-CBC. password: bootcamp2026 <br >

Langkah 5: Eksperimen Enkripsi Mandiri <br >
📝 Pertanyaan Refleksi <br >

    Mengapa SHA-256 lebih aman daripada MD5?
    Apa perbedaan enkripsi simetris vs asimetris? Kapan masing-masing digunakan?
    Mengapa degaussing TIDAK efektif untuk SSD?

🟠 HARI 3: Network Security & Packet Analysis <br >
Waktu: 75 Menit | Topik: Domain 4 - Communication & Network Security <br >
🎯 Tujuan Pembelajaran <br >

    Mampu melakukan network scanning dengan Nmap
    Menganalisis traffic jaringan untuk menemukan data sensitif
    Memahami perbedaan HTTP vs HTTPS

📋 Langkah-Langkah Pengerjaan <br >
Langkah 1: Network Reconnaissance dengan Nmap <br >
Catat hasil: <br >

    Port apa saja yang terbuka?
    Versi layanan apa yang berjalan?
    Apakah ada kerentanan yang terdeteksi?

Langkah 2: Analisis Traffic HTTP (Cleartext) <br >

Langkah 3: Demonstrasi HTTP vs HTTPS (Live Demo) <br >
Buka 2 tab browser baru: <br >

    Tab 1: http://103.89.3.71:8080 (HTTP - tidak aman) <br >
    Tab 2: https://www.google.com (HTTPS - aman) <br >

Di Web Terminal, coba capture traffic: <br >
    # Install tcpdump jika belum ada <br >
    sudo apt install tcpdump -y <br >
    
    # Capture traffic HTTP (lihat password dalam cleartext!)
    sudo tcpdump -i any -A -s 0 'tcp port 8080' &
    
    # Buka browser, login ke DVWA, lalu kembali ke terminal
    # Tekan Ctrl+C untuk menghentikan capture

Pengamatan: Anda akan melihat username dan password dalam bentuk teks biasa! <br >

Langkah 4: Scan Kerentanan dengan Nmap NSE <br >
    # Scan dengan script NSE untuk deteksi kerentanan <br >
    nmap -sV --script=vuln 103.89.3.71 -p 8080 <br >
    
    # Scan khusus untuk SQL Injection 
    nmap -p 8080 --script=http-sql-injection 103.89.3.71

Langkah 5: Analisis File PCAP (Jika disediakan) <br >
    # Install tshark (Wireshark CLI) <br >
    sudo apt install tshark -y <br >
    
    # Jika ada file pcap di /home/ctf-lab/day3/network.pcap
    tshark -r /home/ctf-lab/day3/network.pcap -Y "http.request.method == POST"
    
    # Ekstrak data form
    tshark -r /home/ctf-lab/day3/network.pcap -Y "http contains password" -T fields -e http.file_data
    jika perintah di atas tidak bisa menampilkan password bisa menggunakan perintah lainnya
    tshark -r /home/ctf-lab/day3/network.pcap -Y "http" | grep -i "password"
    jika kita mencoba mencari informasi yang mencurigakan dengan command dibawah ini:
    tshark -r /home/ctf-lab/day3/network.pcap -Y "http.request.method == POST" -T fields -e http.file_data
    dan yang keluar kode hexacode maka kita bisa gunakan perintah 
    strings /home/ctf-lab/day3/network.pcap | grep -i "FLAG"
    

📝 Pertanyaan Refleksi <br >

    Mengapa HTTPS menggunakan sertifikat digital?
    Apa perbedaan IDS (Intrusion Detection) vs IPS (Intrusion Prevention)?
    Bagaimana cara melindungi data sensitif saat transit?

🔴 HARI 4: IAM & Log Forensics <br >
Waktu: 75 Menit | Topik: Domain 5 - Identity & Access Management & Domain 7 - Security Operations <br >
🎯 Tujuan Pembelajaran <br >

    Menganalisis log autentikasi untuk melacak penyerang
    Memahami konsep Order of Volatility dalam forensik
    Melakukan investigasi insiden SSH brute force

📋 Langkah-Langkah Pengerjaan <br >

Langkah 1: Persiapan & Analisis Log <br >
    # Lihat isi log <br >
    cat auth.log <br >

Langkah 2: Identifikasi Serangan Brute Force <br >
    # Cari semua percobaan login gagal <br >
    grep "Failed password" auth.log <br >
    
    # Hitung jumlah percobaan gagal
    grep -c "Failed password" auth.log
    
    # Cari IP penyerang
    grep "Failed password" auth.log | awk '{print $(NF-3)}' | sort | uniq -c
Pertanyaan: Dari IP mana serangan berasal? Berapa kali percobaan? <br >

Langkah 3: Identifikasi Login Berhasil <br >
    # Cari login yang berhasil <br >
    grep "Accepted password" auth.log <br >
    
    # Ekstrak IP dan waktu login berhasil
    grep "Accepted password" auth.log | awk '{print $1, $2, $3, $(NF-3)}'

Langkah 4: Analisis Timeline Insiden <br >
    # Buat timeline lengkap aktivitas penyerang <br >
    grep "10.0.0.99" auth.log | sort <br >
    
    # Hitung durasi serangan (dari login pertama sampai terakhir)
    # Gunakan perintah date untuk konversi waktu

Langkah 5: Live SSH Forensics pada Victim Server <br >
    # Login ke victim server via SSH <br >
    ssh -p 2222 admin@ipserver <br >
    # Password: <br >
    
    # Setelah login, jalankan perintah forensik:
    
    # 1. Cek siapa yang sedang login
    who
    w
    
    # 2. Lihat history perintah (jika ada)
    history
    
    # 3. Cek file yang baru dimodifikasi
    find / -type f -mmin -60 2>/dev/null
    
    # 4. Cek koneksi jaringan aktif
    netstat -tulnp 2>/dev/null || ss -tulnp
    jika tidak bisa jalan bisa menggunakan perintah
    cat /proc/net/tcp
    kalau mau tanpa coloumn biar lebih mudah dipahami port berapa yang Listen bisa menggunakan perintah
    cat /proc/net/tcp | awk '$4 == "0A" {print $2}' | cut -d: -f2 | while read port; do
      printf "Port: %d\n" "0x$port"
    done
    
    # 5. Cek proses yang berjalan
    ps aux
    
    # Keluar dari SSH
    exit

Langkah 6: Simulasi Incident Response <br >
    # Di terminal lokal, buat laporan insiden <br >
    cat > laporan_insiden.txt << EOF <br >
    LAPORAN INSIDEN KEAMANAN <br >
    ======================== <br >
    Tanggal: $(date) <br >
    Analisis oleh: [Nama Anda] <br >
    
    TEMUAN: 
    1. IP Penyerang: [Isi IP]
    2. Waktu Login Berhasil: [Isi Waktu]
    3. Jumlah Percobaan Gagal: [Isi Jumlah]
    4. Durasi Akses: [Isi Durasi]
    
    REKOMENDASI:
    1. Blokir IP penyerang di firewall
    2. Reset password user admin
    3. Aktifkan MFA
    4. Review kebijakan password
    EOF
    
    cat laporan_insiden.txt
📝 Pertanyaan Refleksi <br >

    Apa itu Order of Volatility? Mengapa RAM harus di-capture pertama?
    Apa perbedaan antara Identification, Authentication, dan Authorization?
    Mengapa Chain of Custody penting dalam forensik digital?

🟣 HARI 5: Final CTF - "Operation: Shadow Breach" <br >
Waktu: 120 Menit | Topik: Domain 8 - Software Development Security (Komprehensif) <br >
🎯 Tujuan Pembelajaran <br >

    Menggabungkan semua skill dari Hari 1-4
    Melakukan eksploitasi web application (SQLi, Command Injection)
    Lateral movement dan privilege escalation
    Menyelesaikan misi CTF lengkap

📋 Skenario Misi <br >
"Anda adalah tim Incident Response. Server DVWA terindikasi telah diretas. Gunakan semua skill Anda untuk: (1) Mengidentifikasi kerentanan, (2) Mengeksploitasi untuk mendapatkan akses, (3) Melakukan lateral movement ke server backend, dan (4) Menemukan bukti eksfiltrasi data." <br >

TAHAP 1: Reconnaissance & Vulnerability Assessment <br >

TAHAP 2: Web Exploitation - SQL Injection <br >

    Buka browser: http://103.89.3.71:8080
    Login: admin / password
    Klik menu DVWA Security → Set ke Low → Submit
    Klik menu SQL Injection

Coba payload berikut di kolom "User ID": ' OR '1'='1 <br >
Klik Submit. Jika berhasil, semua user akan muncul. <br >
Payload lanjutan untuk ekstrak database: ' UNION SELECT user,password FROM users# <br >

TAHAP 3: Command Injection <br >

    Klik menu Command Injection
    Coba payload: whoami, cat /etc/passwd dan ls -la /var/www/html/

TAHAP 4: File Inclusion (RFI/LFI) <br >

    Klik menu File Inclusion
    Coba payload LFI: file:///etc/passwd atau ../../../etc/passwd
Coba payload RFI (jika allow_url_include sudah diaktifkan): <br >

TAHAP 5: Lateral Movement ke Victim Server <br >
    # Gunakan kredensial yang didapat dari SQLi untuk SSH <br >
    ssh -p 2222 admin@ipserver <br >
    # Password:  (atau password yang ditemukan dari SQLi) <br >

TAHAP 6: Post-Exploitation & Evidence Collection <br >
Setelah berhasil SSH ke victim server: <br >
    
    # 1. Cari file flag tersembunyi <br >
    # 2. Baca flag jika ditemukan <br >
    # 3. Cek bukti eksfiltrasi <br >
    # 4. Cek cronjob mencurigakan <br >
    # 5. Cek user mencurigakan <br >

TAHAP 7: Remediation & Reporting <br >
      
      # Buat laporan akhir <br >
      cat > laporan_final.txt << EOF <br >
      LAPORAN FINAL - OPERATION: SHADOW BREACH <br >
      ========================================= <br >
      Tanggal: $(date) <br >
      Tim IR: [Nama Anda] <br >
      
      RINGKASAN EKSPLOITASI:
      1. Kerentanan: SQL Injection, Command Injection, File Inclusion
      2. Vektor Serangan: DVWA Web Application (Port 8080)
      3. Dampak: Full system compromise, data exfiltration
      
      REKOMENDASI REMEDIASI:
      1. Update DVWA ke versi terbaru atau hapus dari produksi
      2. Implementasi WAF (Web Application Firewall)
      3. Gunakan prepared statements untuk database queries
      4. Disable dangerous PHP functions (allow_url_include = Off)
      5. Implementasi input validation dan sanitization
      6. Aktifkan logging dan monitoring terpusat (SIEM)
      7. Lakukan penetration testing berkala
      
      EVIDENCE COLLECTED:
      - [Screenshot SQL Injection]
      - [Log file auth.log]
      - [Flag yang ditemukan]
      EOF
      
      cat laporan_final.txt
