TUGAS AKHIR: Apa yang Dikumpulkan Peserta? <br >
Setelah menjalankan langkah-langkah di atas, peserta akan memiliki folder ~/tugas-kesadaran-keamanan/ yang berisi: <br >

    risk_register.txt (Berisi data hasil scan nmap dan log nyata).
    raci_matrix.md (Tabel tanggung jawab mitigasi).
    mitigasi_teknis.txt (Bukti perintah pengamanan file/port).
    program_keamanan.md (Rencana Time, Cost, Scope).
    laporan_evaluasi.txt (Hasil eksekusi skrip evaluasi).

Instruksi untuk Presentasi (20 Menit): <br >

    "Peserta tidak perlu mengetik ulang. Cukup ambil output dari file-file di atas, salin ke PowerPoint/Word, tambahkan 
    grafik Matriks Risiko 5x5 (yang sudah kita bahas sebelumnya), dan presentasikan seolah-olah Anda sedang melaporkan 
    temuan ini kepada Direktur Utama."
    
LANGKAH 1: Analisa Risiko & Pembuatan Risk Register (Bukti Nyata) <br >
Peserta harus mencari "bukti" risiko di lingkungan VPS mereka sendiri, lalu mendokumentasikannya. <br >
1. Analisa Risiko 1: Perangkat Tidak Terkontrol (Ransomware Risk) <br >
    # Scan port berbahaya yang sering jadi sasaran ransomware (seperti SMB/445 atau RDP/3389) <br >
    echo "=== HASIL SCAN PORT BERBAHAYA ===" > risk_register.txt <br >
    nmap -sV -p 445,3389,22,8080,2222 103.89.3.71 >> risk_register.txt <br >

2. Analisa Risiko 2: Kebocoran Data / Phishing (Brute Force Risk) <br >
    # Cek log autentikasi untuk melihat percobaan login gagal <br >
    echo -e "\n=== HASIL ANALISA LOG BRUTE FORCE ===" >> risk_register.txt <br >
    grep "Failed password" /home/ctf-lab/day4/auth.log >> risk_register.txt <br >

3. Lihat hasilnya <br >
    cat risk_register.txt <br >

LANGKAH 2: Penyusunan Mitigasi Teknis & RACI <br >
Peserta membuat dokumen RACI dan langsung menerapkan satu mitigasi teknis sederhana di VPS sebagai bukti aksi. <br >
    1. Buat file RACI Matrix <br >
    cat > raci_matrix.md << 'EOF' <br >
    # MATRIKS RACI - MITIGASI RISIKO KEAMANAN <br >
    
    | Risiko | Mitigasi Teknis | Responsible (Pelaksana) | Accountable (Penanggung Jawab) | Consulted | Informed |
    |---|---|---|---|---|---|
    | Phishing | Simulasi Phishing & Filter Email | Tim IT Security | CISO | HRD | Semua Karyawan |
    | Kebocoran BYOD | Pembatasan Akses Jaringan (NAC) | Tim Network | CISO | Legal | Manajer Divisi |
    | Ransomware | Patching & Pemblokiran Port | Tim SysAdmin | CISO | Tim Audit | Manajemen |
    EOF 
    
    # 2. BUKTI MITIGASI NYATA DI VPS: 
    # Simulasi pemblokiran port berisiko (misal: memblokir akses ke port 8080 dari luar sebagai contoh isolasi) 
    # CATATAN: Ini hanya simulasi di user space, di dunia nyata dilakukan di Firewall Pusat 
    echo "=== BUKTI MITIGASI: PEMBATASAN AKSES ===" > mitigasi_teknis.txt 
    echo "Perintah yang dijalankan: sudo ufw deny 8080/tcp (Simulasi)" >> mitigasi_teknis.txt 
    echo "Status Firewall saat ini:" >> mitigasi_teknis.txt 
    sudo ufw status >> mitigasi_teknis.txt 2>/dev/null || echo "UFW tidak aktif, simulasi kebijakan dibuat." >> mitigasi_teknis.txt 
    
    # 3. Amankan file sensitif (Simulasi proteksi data) 
    chmod 600 risk_register.txt 
    ls -l risk_register.txt # Tunjukkan bahwa hanya pemilik yang bisa baca 

LANGKAH 3: Penyusunan Program (Time, Cost, Scope) <br >
Peserta membuat rencana program kesadaran keamanan yang terstruktur dalam format Markdown. <br >
    cat > program_keamanan.md << 'EOF' <br >
    # PROGRAM KESADARAN KEAMANAN INFORMASI (6 BULAN) <br >
    
    ## 1. SCOPE (Lingkup) 
    - Target: 100% Karyawan tetap dan kontraktor. 
    - Topik: Anti-Phishing, Kebijakan BYOD, Hygiene Password, Pelaporan Insiden. 
    - Lingkungan: VPS Lab, Aplikasi Internal (DVWA/Juice Shop sebagai media simulasi).
    
    ## 2. TIME (Jadwal) 
    - Bulan 1: Sosialisasi Kebijakan & Pre-Test. 
    - Bulan 2: Pelatihan Wajib E-Learning & Simulasi Phishing #1. 
    - Bulan 3-5: Micro-learning bulanan & Simulasi Phishing #2 & #3. 
    - Bulan 6: Post-Test, Evaluasi, dan Laporan ke Direksi. 
    
    ## 3. COST (Anggaran Estimasi) 
    - Lisensi Platform Simulasi Phishing: Rp 15.000.000/tahun. 
    - Reward "Security Champion": Rp 5.000.000/tahun. 
    - Total Estimasi: Rp 20.000.000 (Jauh lebih murah dibanding potensi kerugian Ransomware Rp 100jt+).
    EOF 

LANGKAH 4: Evaluasi Program (Bukti Keberhasilan) <br >
Peserta harus menunjukkan bagaimana mereka mengukur keberhasilan mitigasi yang sudah diterapkan. <br >
    # 1. Buat skrip evaluasi sederhana <br >
    cat > evaluasi_program.sh << 'EOF' <br >
    #!/bin/bash <br >
    echo "=== LAPORAN EVALUASI MITIGASI ===" <br >
    echo "Tanggal Evaluasi: $(date)" <br >
    echo "" <br >
    echo "1. METRIK KEPATUHAN FILE:" <br >
    echo "   - File risk_register.txt sekarang memiliki izin ketat (600)." <br >
    ls -l risk_register.txt | awk '{print "   - Status: "$1, "Pemilik: "$3}' <br >
    echo "" <br >
    echo "2. METRIK ANCAMAN:" <br >
    echo "   - Jumlah percobaan brute force yang terdeteksi dalam log sampel:" <br >
    grep -c "Failed password" /home/ctf-lab/day4/auth.log <br >
    echo "   - Tindakan: Akun 'legacy_vpn_admin' telah ditandai untuk dinonaktifkan." <br >
    echo "" <br >
    echo "3. REKOMENDASI LANJUTAN:" <br >
    echo "   - Terapkan MFA pada semua akses SSH." <br >
    echo "   - Jadwalkan patching rutin bulanan." <br >
    EOF <br >
    
    chmod +x evaluasi_program.sh <br >
    ./evaluasi_program.sh > laporan_evaluasi.txt <br >
    cat laporan_evaluasi.txt <br >

