# Data dictionary · Kamus kolom

File: `data/<snapshot date>/indeks-harga-akun-ml.csv`. UTF-8, comma separated, CRLF line endings.
Column names and several values are in Indonesian, identical to the download on zenvan.store.

| Column | Meaning (EN) | Arti (ID) |
|---|---|---|
| `dimensi` | Cut: `overall`, `skin`, `collector`, `rank` | Jenis potongan |
| `kelompok` | Stable machine key of the group (e.g. `200-299`, `dengan-collector`, `Mythic`) | Kunci kelompok |
| `label` | Human label (Indonesian) | Label baca |
| `n_akun` | Number of sold accounts in the group | Jumlah akun |
| `median_idr` | Median last listed price, Indonesian rupiah; empty if withheld | Median harga tayang terakhir (Rp) |
| `p25_idr` | 25th percentile; empty if withheld | Persentil 25 |
| `p75_idr` | 75th percentile; empty if withheld | Persentil 75 |
| `status` | `diterbitkan` (published) or `disembunyikan_n_kurang_dari_15` (withheld, fewer than 15 accounts) | Status terbit |
| `jendela_mulai` | First day of the window (YYYY-MM-DD, Jakarta time) | Awal jendela |
| `jendela_akhir` | Last day of the window | Akhir jendela |

## Values of `dimensi`

- `overall` (`semua`): every sold account in the window.
- `skin`: bands of the account's skin count: `0-99`, `100-199`, `200-299`, `300-399`, `400-499`, `500+`.
- `collector`: `dengan-collector` if the listing title names a Collector skin, otherwise `tanpa-collector`. Collection-level labels such as "Mega Collector" do not count.
- `rank`: recorded rank; all Mythic sub-tiers are merged into `Mythic`.

## File: `data/<snapshot date>/tren-mingguan.csv` (from 2026-12-07)

UTF-8, comma separated, CRLF line endings.

| Column | Meaning (EN) | Arti (ID) |
|---|---|---|
| `minggu_mulai` | Monday of the week (YYYY-MM-DD, Jakarta time, by sold date) | Senin awal minggu |
| `minggu_akhir` | Sunday of the week | Minggu akhir |
| `n_akun` | Sold accounts in the week | Jumlah akun terjual |
| `median_idr` | Median last listed price (Rp); empty if withheld | Median harga tayang terakhir |
| `p25_idr` | 25th percentile (Rp); empty if withheld | Persentil 25 |
| `p75_idr` | 75th percentile (Rp); empty if withheld | Persentil 75 |
| `status` | `diterbitkan` or `disembunyikan_n_kurang_dari_15` | Status terbit |
