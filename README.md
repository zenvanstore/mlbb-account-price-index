# Mobile Legends Account Price Index · Indeks Harga Akun Mobile Legends

Published by **ZenVan Store** (PT ZENVAN JAYA KAYA). Canonical page, always the newest figures:
**https://zenvan.store/indeks-harga-akun-ml** · English: https://zenvan.store/en/indeks-harga-akun-ml

[English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

## English

### What this is
Median, 25th and 75th percentile of the **last listed price** of Mobile Legends: Bang Bang accounts from ZenVan's own stock that are marked sold, over a 90-day window, broken down by skin-count band, "Collector" in the listing title, and recorded rank.

### Snapshots
The site recomputes the figures daily. Each folder here is a frozen copy taken on the date in its name.

| Folder | Window (sold date, Jakarta time) | Accounts in window |
|---|---|---|
| `data/2026-11-29/` | 31 August – 29 November 2026 | 903 |

### Method
- Computed from the last listed price of ZenVan accounts that actually sold: not asking prices of unsold accounts, and not scraped listings.
- Median, never mean. p25 and p75 use linear interpolation.
- Groups with fewer than 15 accounts keep their count; their price columns are empty (`disembunyikan_n_kurang_dari_15`).
- Source accounts are ZenVan-owned stock marked sold in our system, whether sold on zenvan.store or on another store where we sell, as long as the sale was recorded.

### Limits (read before quoting)
- **Price is the last listed price on zenvan.store, not the final deal price.** Most of these accounts sold through other channels whose realised price we do not record.
- One seller's stock. It is not a survey of the whole market.
- One time window, **not a trend series**. Sold dates have only been stamped automatically since mid-2026.
- Accounts with no recorded sold date are excluded (170 of 1346 sold accounts on record at this snapshot).
- Skin-count bands and the Collector flag come from listing data and titles. The Collector flag is a lower bound: an account may own a Collector skin that its title does not mention.
- Differences between groups do not show cause. For example, accounts with a Collector skin usually also have more skins.

### Licence and citation
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). This licence covers the Price Index files in this repository only. Attribution may be a plain mention or a link, and the link may be `rel="nofollow"`.

Suggested citation:
> ZenVan Store (2026). *Mobile Legends Account Price Index*, window 31 August – 29 November 2026 (n=903). https://zenvan.store/en/indeks-harga-akun-ml

See [`CITATION.cff`](CITATION.cff) and the column reference in [`DATA-DICTIONARY.md`](DATA-DICTIONARY.md).

### Notice
Buying or selling game accounts breaks Moonton's terms of service and carries a risk of suspension. ZenVan Store is not affiliated with or endorsed by Moonton. Mobile Legends: Bang Bang is a trademark of its owner. This dataset contains aggregates only: no account IDs, no listing identifiers, no personal data.

## Bahasa Indonesia

### Isi
Median, persentil 25 dan 75 dari **harga tayang terakhir** akun Mobile Legends: Bang Bang stok milik ZenVan yang berstatus terjual dalam jendela 90 hari, dipecah per rentang jumlah skin, kata "Collector" di judul listing, dan rank tercatat.

### Snapshot
Angka di situs dihitung ulang tiap hari. Tiap folder di sini adalah salinan beku pada tanggal di namanya.

| Folder | Jendela (tanggal terjual, WIB) | Akun dalam jendela |
|---|---|---|
| `data/2026-11-29/` | 31 Agustus – 29 November 2026 | 903 |

### Metode
- Dihitung dari harga tayang terakhir akun ZenVan yang benar-benar terjual: bukan harga pasang akun yang belum laku, bukan hasil scraping.
- Median, bukan rata-rata. p25 dan p75 memakai interpolasi linear.
- Kelompok dengan kurang dari 15 akun hanya menampilkan jumlah; kolom harganya kosong (`disembunyikan_n_kurang_dari_15`).
- Sumbernya akun stok milik ZenVan yang berstatus terjual di sistem kami, baik yang laku di zenvan.store maupun di toko lain tempat kami berjualan, selama penjualannya dicatat.

### Batasan (baca sebelum mengutip)
- **Harga adalah harga tayang terakhir di zenvan.store, bukan harga deal.** Sebagian besar akun laku lewat kanal lain yang harga akhirnya tidak kami catat.
- Stok satu penjual, bukan survei seluruh pasar.
- Satu jendela waktu, **bukan grafik tren**.
- Akun tanpa tanggal terjual tercatat tidak dimasukkan (170 dari 1346 akun terjual di catatan pada snapshot ini).
- Penanda Collector diambil dari judul listing, jadi merupakan batas bawah.
- Selisih antar kelompok tidak membuktikan sebab.

### Lisensi dan cara mengutip
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.id), berlaku hanya untuk berkas Indeks Harga di repo ini. Atribusi boleh berupa sebutan atau tautan, termasuk tautan `rel="nofollow"`.

> ZenVan Store (2026). *Indeks Harga Akun Mobile Legends*, jendela 31 Agustus – 29 November 2026 (n=903). https://zenvan.store/indeks-harga-akun-ml

### Catatan
Jual beli akun game melanggar ketentuan layanan Moonton dan berisiko kena sanksi akun. ZenVan Store tidak berafiliasi dengan Moonton dan tidak didukung olehnya. Dataset ini hanya berisi agregat: tanpa ID akun, tanpa pengenal listing, tanpa data pribadi.
