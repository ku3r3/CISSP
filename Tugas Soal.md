TUGAS AKHIR: Apa yang Dikumpulkan Peserta?
Setelah menjalankan langkah-langkah di atas, peserta akan memiliki folder ~/tugas-kesadaran-keamanan/ yang berisi:

    risk_register.txt (Berisi data hasil scan nmap dan log nyata).
    raci_matrix.md (Tabel tanggung jawab mitigasi).
    mitigasi_teknis.txt (Bukti perintah pengamanan file/port).
    program_keamanan.md (Rencana Time, Cost, Scope).
    laporan_evaluasi.txt (Hasil eksekusi skrip evaluasi).

Instruksi untuk Presentasi (20 Menit):

    "Peserta tidak perlu mengetik ulang. Cukup ambil output dari file-file di atas, salin ke PowerPoint/Word, tambahkan 
    grafik Matriks Risiko 5x5 (yang sudah kita bahas sebelumnya), dan presentasikan seolah-olah Anda sedang melaporkan 
    temuan ini kepada Direktur Utama."
    
LANGKAH 1: Analisa Risiko & Pembuatan Risk Register (Bukti Nyata)
Peserta harus mencari "bukti" risiko di lingkungan VPS mereka sendiri, lalu mendokumentasikannya.
1. Analisa Risiko 1: Perangkat Tidak Terkontrol (Ransomware Risk)
    # Scan port berbahaya yang sering jadi sasaran ransomware (seperti SMB/445 atau RDP/3389)
    echo "=== HASIL SCAN PORT BERBAHAYA ===" > risk_register.txt
    nmap -sV -p 445,3389,22,8080,2222 103.89.3.71 >> risk_register.txt

2. Analisa Risiko 2: Kebocoran Data / Phishing (Brute Force Risk)
    # Cek log autentikasi untuk melihat percobaan login gagal
    echo -e "\n=== HASIL ANALISA LOG BRUTE FORCE ===" >> risk_register.txt
    grep "Failed password" /home/ctf-lab/day4/auth.log >> risk_register.txt

3. Lihat hasilnya
    cat risk_register.txt

LANGKAH 2: Penyusunan Mitigasi Teknis & RACI
Peserta membuat dokumen RACI dan langsung menerapkan satu mitigasi teknis sederhana di VPS sebagai bukti aksi.
    1. Buat file RACI Matrix
    cat > raci_matrix.md << 'EOF'
    # MATRIKS RACI - MITIGASI RISIKO KEAMANAN
    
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

LANGKAH 3: Penyusunan Program (Time, Cost, Scope)
Peserta membuat rencana program kesadaran keamanan yang terstruktur dalam format Markdown.
    cat > program_keamanan.md << 'EOF'
    # PROGRAM KESADARAN KEAMANAN INFORMASI (6 BULAN)
    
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

LANGKAH 4: Evaluasi Program (Bukti Keberhasilan)
Peserta harus menunjukkan bagaimana mereka mengukur keberhasilan mitigasi yang sudah diterapkan.
    # 1. Buat skrip evaluasi sederhana
    cat > evaluasi_program.sh << 'EOF'
    #!/bin/bash
    echo "=== LAPORAN EVALUASI MITIGASI ==="
    echo "Tanggal Evaluasi: $(date)"
    echo ""
    echo "1. METRIK KEPATUHAN FILE:"
    echo "   - File risk_register.txt sekarang memiliki izin ketat (600)."
    ls -l risk_register.txt | awk '{print "   - Status: "$1, "Pemilik: "$3}'
    echo ""
    echo "2. METRIK ANCAMAN:"
    echo "   - Jumlah percobaan brute force yang terdeteksi dalam log sampel:"
    grep -c "Failed password" /home/ctf-lab/day4/auth.log
    echo "   - Tindakan: Akun 'legacy_vpn_admin' telah ditandai untuk dinonaktifkan."
    echo ""
    echo "3. REKOMENDASI LANJUTAN:"
    echo "   - Terapkan MFA pada semua akses SSH."
    echo "   - Jadwalkan patching rutin bulanan."
    EOF
    
    chmod +x evaluasi_program.sh
    ./evaluasi_program.sh > laporan_evaluasi.txt
    cat laporan_evaluasi.txt

