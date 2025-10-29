## 🚀 Tugas 3 – Pengembangan dengan Git Branch

Program dikembangkan dari **Tugas 2** dengan menambahkan fitur baru:
1. Perhitungan **pajak (TAX_RATE = 10%)**
2. Metode **calculateAnnualSalary()** untuk menampilkan gaji tahunan setelah dikurangi pajak.
3. Penggunaan **branch Git** untuk mengelola pengembangan fitur.

### Langkah Git:
```bash
# Inisialisasi repository baru
git init

# Tambahkan semua file dan commit awal
git add .
git commit -m "Initial commit - base from Tugas 2"

# Buat branch baru untuk fitur tambahan
git branch feature/tax-calculation
git checkout feature/tax-calculation

# Setelah menambahkan fitur pajak dan gaji tahunan
git add .
git commit -m "Add tax calculation and annual salary feature"

# Gabungkan ke branch utama
git checkout main
git merge feature/tax-calculation
=== BEFORE PROMOTION ===
Name: Natania Oktaviani
Position: Staff
Salary: 5000000.0
Annual Salary (after tax): 54000000.0

=== AFTER PROMOTION ===
Name: Natania Oktaviani
Position: Supervisor
Salary: 7200000.0
Annual Salary (after tax): 77760000.0
# Modul3pemlan_tugas3
