# Mobile Legends Account Price Index · Indeks Harga Akun Mobile Legends

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25164988.svg)](https://doi.org/10.5281/zenodo.25164988)

Published by **ZenVan Store** (PT ZENVAN JAYA KAYA). Canonical page, always the newest figures:
**https://zenvan.store/indeks-harga-akun-ml** · English: https://zenvan.store/en/indeks-harga-akun-ml


**Publisher / Penerbit:** PT ZENVAN JAYA KAYA, SK AHU-A125255.AH.01.30.Tahun 2026, NIB 2709260019928. Terdaftar sebagai PSE Lingkup Privat di Komdigi sejak 23 November 2026 (PB UMKU No. 270926001992800000001), cek di pse.komdigi.go.id (cari "zenvan"). Registered as a private-scope Electronic System Operator with Indonesia's Ministry of Communication and Digital Affairs.

[English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

## English

### What this is
Median, 25th and 75th percentile of the **last listed price** of Mobile Legends: Bang Bang accounts from ZenVan's own stock that are marked sold, over a 90-day window, broken down by skin-count band, "Collector" in the listing title, and recorded rank.

### Snapshots
The site recomputes the figures daily. Each folder here is a frozen copy taken on the date in its name.

| Folder | Window (sold date, Jakarta time) | Accounts in window |
|---|---|---|
| `data/2026-11-29/` | 31 August to 29 November 2026 | 903 |
| `data/2026-12-07/` | 8 September to 7 December 2026 | 996 |
| `data/2026-12-08/` | 9 September to 7 December 2026 | 1018 |

**December 2026 edition = `data/2026-12-08/`** (the same files as the Kaggle version of 8 December 2026 and as the site's CSV on that day). Use these figures when you quote the December edition.

The `2026-12-07` copy was cut with the older rolling window (90 × 24 hours back from the moment of export). From `2026-12-08` on, every window is whole calendar days in Jakarta time, ending the day before the snapshot, the same rule the site uses.

### Weekly trend
`data/2026-12-08/tren-mingguan.csv`: one row per week (Monday to Sunday, Jakarta time, by sold date), 7 September to 6 December 2026, 13 weeks, 998 accounts. Weeks already published can change slightly between snapshots when a listing's sold status is corrected later (the 7 to 13 September week went from 54 to 57 accounts between the 7 and 8 December copies). Same price definition as the index (last listed price of sold ZenVan accounts), median plus p25 and p75. Weeks with fewer than 15 accounts would have empty price columns (none in this snapshot).

Read with care: the weekly median moves with the MIX of accounts sold that week (more small accounts sold = lower median), not only with market prices. Do not read a falling weekly median as "accounts got cheaper" without checking the skin-band table.

### Method
- Computed from the last listed price of ZenVan accounts that actually sold: not asking prices of unsold accounts, and not scraped listings.
- Median, never mean. p25 and p75 use linear interpolation.
- Groups with fewer than 15 accounts keep their count; their price columns are empty (`disembunyikan_n_kurang_dari_15`).
- Source accounts are ZenVan-owned stock marked sold in our system, whether sold on zenvan.store or on another store where we sell, as long as the sale was recorded.

### Limits (read before quoting)
- **Price is the last listed price on zenvan.store, not the final deal price.** Most of these accounts sold through other channels whose realised price we do not record.
- One seller's stock. It is not a survey of the whole market.
- Weekly series starts 7 September 2026; sold dates have only been stamped automatically since mid-2026, so there is no longer history.
- Accounts with no recorded sold date are excluded (170 sold accounts on record had no sold date at the 2026-12-08 snapshot).
- Skin-count bands and the Collector flag come from listing data and titles. The Collector flag is a lower bound: an account may own a Collector skin that its title does not mention.
- Differences between groups do not show cause. For example, accounts with a Collector skin usually also have more skins.

### Licence and citation
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). This licence covers the Price Index files in this repository only. Attribution may be a plain mention or a link, and the link may be `rel="nofollow"`.

Suggested citation:
> ZenVan Store (2026). *Mobile Legends Account Price Index*, December 2026 edition, window 9 September to 7 December 2026 (n=1018, median last listed price Rp720,000). https://zenvan.store/en/indeks-harga-akun-ml

See [`CITATION.cff`](CITATION.cff) and the column reference in [`DATA-DICTIONARY.md`](DATA-DICTIONARY.md).

### How to cite
Version v2026.12 (December 2026 edition, `data/2026-12-08/`) is archived on Zenodo with DOI [10.5281/zenodo.25164988](https://doi.org/10.5281/zenodo.25164988).

> ZenVan Store (PT ZENVAN JAYA KAYA) (2026). *Mobile Legends Account Price Index* (Version v2026.12) [Data set]. Zenodo. CC BY 4.0. https://doi.org/10.5281/zenodo.25164988

Cite the DOI when you quote the December 2026 edition; link the canonical page above for the newest daily figures.

### Notice
Buying or selling game accounts breaks Moonton's terms of service and carries a risk of suspension. ZenVan Store is not affiliated with or endorsed by Moonton. Mobile Legends: Bang Bang is a trademark of its owner. This dataset contains aggregates only: no account IDs, no listing identifiers, no personal data.

## Bahasa Indonesia

### Isi
Median, persentil 25 dan 75 dari **harga tayang terakhir** akun Mobile Legends: Bang Bang stok milik ZenVan yang berstatus terjual dalam jendela 90 hari, dipecah per rentang jumlah skin, kata "Collector" di judul listing, dan rank tercatat.

### Snapshot
Angka di situs dihitung ulang tiap hari. Tiap folder di sini adalah salinan beku pada tanggal di namanya.

| Folder | Jendela (tanggal terjual, WIB) | Akun dalam jendela |
|---|---|---|
| `data/2026-11-29/` | 31 Agustus sampai 29 November 2026 | 903 |
| `data/2026-12-07/` | 8 September sampai 7 Desember 2026 | 996 |
| `data/2026-12-08/` | 9 September sampai 7 Desember 2026 | 1018 |

**Edisi Desember 2026 = `data/2026-12-08/`** (berkas yang sama dengan versi Kaggle 8 Desember 2026 dan CSV situs pada hari itu). Pakai angka ini bila mengutip edisi Desember.

Salinan `2026-12-07` dipotong dengan jendela bergulir lama (90 × 24 jam mundur dari saat ekspor). Mulai `2026-12-08`, jendela selalu hari kalender utuh waktu Jakarta yang berakhir sehari sebelum tanggal snapshot, aturan yang sama dengan situs.

### Tren mingguan
`data/2026-12-08/tren-mingguan.csv`: satu baris per minggu (Senin sampai Minggu, waktu Jakarta, menurut tanggal terjual), 7 September sampai 6 Desember 2026, 13 minggu, 998 akun. Minggu yang sudah terbit bisa sedikit berubah antar-snapshot bila status terjual sebuah listing dikoreksi belakangan (minggu 7 sampai 13 September berubah dari 54 menjadi 57 akun antara salinan 7 dan 8 Desember). Definisi harga sama dengan indeks (harga tayang terakhir akun ZenVan yang terjual), median plus p25 dan p75. Minggu dengan kurang dari 15 akun akan dikosongkan kolom harganya (tidak ada di snapshot ini).

Baca hati-hati: median mingguan ikut bergerak karena CAMPURAN akun yang terjual minggu itu (lebih banyak akun kecil terjual = median turun), bukan hanya karena harga pasar. Jangan membaca median mingguan yang turun sebagai "akun makin murah" tanpa mengecek tabel per rentang skin.

### Metode
- Dihitung dari harga tayang terakhir akun ZenVan yang benar-benar terjual: bukan harga pasang akun yang belum laku, bukan hasil scraping.
- Median, bukan rata-rata. p25 dan p75 memakai interpolasi linear.
- Kelompok dengan kurang dari 15 akun hanya menampilkan jumlah; kolom harganya kosong (`disembunyikan_n_kurang_dari_15`).
- Sumbernya akun stok milik ZenVan yang berstatus terjual di sistem kami, baik yang laku di zenvan.store maupun di toko lain tempat kami berjualan, selama penjualannya dicatat.

### Batasan (baca sebelum mengutip)
- **Harga adalah harga tayang terakhir di zenvan.store, bukan harga deal.** Sebagian besar akun laku lewat kanal lain yang harga akhirnya tidak kami catat.
- Stok satu penjual, bukan survei seluruh pasar.
- Seri mingguan mulai 7 September 2026; tanggal terjual baru dicap otomatis sejak pertengahan 2026, jadi belum ada riwayat yang lebih panjang.
- Akun tanpa tanggal terjual tercatat tidak dimasukkan (170 akun terjual di catatan tanpa tanggal terjual pada snapshot 2026-12-08).
- Penanda Collector diambil dari judul listing, jadi merupakan batas bawah.
- Selisih antar kelompok tidak membuktikan sebab.

### Lisensi dan cara mengutip
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.id), berlaku hanya untuk berkas Indeks Harga di repo ini. Atribusi boleh berupa sebutan atau tautan, termasuk tautan `rel="nofollow"`.

> ZenVan Store (2026). *Indeks Harga Akun Mobile Legends*, edisi Desember 2026, jendela 9 September sampai 7 Desember 2026 (n=1018, median harga tayang terakhir Rp720.000). https://zenvan.store/indeks-harga-akun-ml

### Cara mengutip
Versi v2026.12 (edisi Desember 2026, `data/2026-12-08/`) diarsipkan di Zenodo dengan DOI [10.5281/zenodo.25164988](https://doi.org/10.5281/zenodo.25164988).

> ZenVan Store (PT ZENVAN JAYA KAYA) (2026). *Mobile Legends Account Price Index* (Versi v2026.12) [Dataset]. Zenodo. CC BY 4.0. https://doi.org/10.5281/zenodo.25164988

Sebutkan DOI bila mengutip edisi Desember 2026; tautkan halaman kanonik di atas untuk angka harian terbaru.

### Catatan
Jual beli akun game melanggar ketentuan layanan Moonton dan berisiko kena sanksi akun. ZenVan Store tidak berafiliasi dengan Moonton dan tidak didukung olehnya. Dataset ini hanya berisi agregat: tanpa ID akun, tanpa pengenal listing, tanpa data pribadi.
