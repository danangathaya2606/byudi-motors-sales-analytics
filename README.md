# Analisa Penjualan Byudi Motors — di mana profit sebenarnya
Analisa *end-to-end* 7.000 pesanan kendaraan listrik (Januari 2025 – September 2026), dari pembersihan data sampai rekomendasi untuk direksi.

![Dashboard Bisnis Byudi Motors](05-dashboard/dashboard-overview.png)

## Ringkasan
Byudi Motors diproyeksikan tumbuh ~39% pada 2026 (Rp 869 M di 2025 → estimasi Rp 1,21 T di 2026), tetapi *gross margin*-nya tertahan di 18,4% dan direksi mencurigai pertumbuhan itu dibeli dengan diskon. Saya membersihkan enam tabel data (sales, customers, models, marketing, service, charging) di Excel dan Python, membangun model analisa di BigQuery SQL, melakukan segmentasi RFM di Python, serta merancang *dashboard* Power BI 5 halaman untuk memetakan sumber profit sebenarnya.

Hasilnya membenarkan kecurigaan direksi — hanya transaksi dengan diskon ≤5% yang menembus target margin 21%. Selain disiplin diskon, ~50% *gap* omzet menuju target Rp 1,50 T di 2027 (sekitar +Rp 143,4 M dari gap Rp 290 M) berpotensi ditutup secara organik lewat retensi pelanggan dan penurunan rasio pesanan batal.

## Temuan utama
1. **Diskon menaikkan volume, bukan profit.** Hanya diskon 0% (margin 25,8%) dan 1–5% (22,8%) yang menembus target margin 21%. Pada diskon >15%, rata-rata laba per unit menyusut drastis menjadi Rp 13,7 juta/unit dibanding Rp 51,0 juta/unit tanpa diskon.
2. **Unit dan uang ada di tempat berbeda.** Motor listrik menguasai 52,7% unit terjual tetapi hanya 6,1% penjualan bersih, dan MPV menyumbang 42,2% omzet dengan margin terendah (16,0%). Sebaliknya, SUV hanya 7,7% unit (722 unit) namun mencetak margin tertinggi sebesar 22,9% (laba kotor Rp 92,4 M).
3. **Jalur terbesar adalah jalur paling tidak menguntungkan.** *Fleet* menghasilkan penjualan terbesar (Rp 766,5 M) tetapi margin terkecil (12,4%) akibat rata-rata diskon agresif 14,9% — jauh di atas *Dealer* yang menjadi jalur paling bernilai (laba kotor Rp 126,7 M, margin 23,5%, rata-rata diskon 3,2%).
4. **Separuh pelanggan hanya beli sekali.** Dari 3.418 pelanggan berstatus *Completed*, sebanyak 52% (1.779 pelanggan) adalah *one-time buyer* (~Rp 426,3 M). Selain itu, segmen *Berisiko Hilang* (686 pelanggan; 20,1%) memegang Rp 532,3 M atau 30% total omzet.
5. **6 kota menguasai lebih dari setengah omzet & ada kebocoran pesanan batal.** Jakarta, Surabaya, Bandung, Tangerang, Bekasi, dan Medan menyumbang 56,9% omzet nasional (Jakarta Rp 360,8 M; Bandung margin tertinggi 20,2%). Sementara itu, 563 pesanan batal (8,04%) menimbulkan potensi kehilangan Rp 153,6 M, dan lini pendukung (*aftersales* + *charging*) baru menyumbang 0,92% omzet (Rp 16,4 M).

## Rekomendasi
| Aksi | Dampak |
| :--- | :--- |
| Kunci plafon diskon ≤5% & optimalkan *mix* kanal/produk (*Dealer*, *Online*, SUV) | *Gross margin* naik dari 18,36% → 21,0% |
| Kampanye retensi & *cross-sell* berbasis RFM untuk 1.779 *one-time buyers* (Motor Listrik untuk *Pelanggan Baru*, *trade-in* SUV untuk *Berisiko Hilang*) | +~Rp 85,3 M penjualan (asumsi konversi 20% / ~356 pelanggan) |
| Fokus eksekusi di 6 kota utama & tekan rasio pesanan batal dari 8,04% ke ≤5% | +~Rp 58,1 M omzet terselamatkan |

## Alat yang dipakai
Microsoft Excel & Power Pivot (pembersihan data, validasi, PivotTable) · Google BigQuery SQL (agregasi, *tier* diskon, profitabilitas model & *marketing*) · Python/Pandas di Google Colab (pembersihan ulang, analisis order batal, segmentasi RFM) · Power BI (model data dan *dashboard* 5 halaman) · AI untuk membantu analisis teks & percepatan kode.

## Isi repositori
| Folder | Isinya |
| :--- | :--- |
| `01-data` | Dataset bersih dan log pembersihan 6 tabel data |
| `02-sql` | Skrip BigQuery SQL untuk Q1, Q4, Q9, dan Q10 |
| `03-python` | Notebook Google Colab untuk segmentasi pelanggan RFM serta analisis Q7, Q8, dan Q11 |
| `04-excel` | Pivot table dan hasil pembersihan data Byudi Motors |
| `05-dashboard` | File `.pbix` dan tangkapan layar *dashboard* Power BI 5 halaman |
| `06-deck` | Deck presentasi 25 slide beserta lampiran teknis (PDF) |

## Keterbatasan
Data berakhir 30 September 2026 (21 bulan), sehingga angka setahun penuh 2026 bersifat estimasi/disetahunkan. Dampak rekomendasi retensi (+Rp 85,3 M) memakai asumsi tingkat konversi 20% yang masih perlu divalidasi lewat uji coba di lapangan. Selain itu, data belum mencakup alasan kualitatif di balik pembatalan pesanan maupun biaya akuisisi untuk kanal *walk-in dealer* dan *referral*.

## Tentang datanya
Byudi Motors adalah perusahaan fiktif. Dataset ini dibuat untuk program *End-to-End Data Analyst* Talentiv (HR & Finance Career School), dan seluruh data tidak mewakili perusahaan maupun merek nyata mana pun. Periode Januari 2025 – September 2026, mencakup 7.000 pesanan (5.947 berstatus *Completed*), 18 kota, 4 segmen kendaraan, serta tabel *Sales Orders*, *Service Visits*, *Charging Sessions*, *Customers*, *Models*, dan *Marketing Spend*.
