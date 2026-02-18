# Aturan Keamanan (Governance Rules)

Sesuai strategi perusahaan untuk mengurangi risiko Operational Risk dan menjaga keamanan data.

## 1. Pemisahan "Peta" dan "Kunci"

- **Peta**: File di OneDrive/Repo ini adalah Peta (Menunjukkan di mana server berada dan username-nya).
- **Kunci**: Password/Private Key asli **JANGAN** ditulis teks telanjang di sini.
- **Best Practice**: Tuliskan "Ask Tech Lead" atau "See Password Manager" pada kolom password.

## 2. Password Manager Terpusat

- Untuk tim engineering, sangat disarankan menggunakan **Bitwarden** (bisa self-hosted) atau **KeePass**.
- File database password (.kdbx) dapat disimpan di folder `05-Access-Connectivity` jika terenkripsi.

## 3. Akses VPN

- Jika akses aplikasi bersifat internal, user harus menyalakan VPN terlebih dahulu.
- File config VPN (.ovpn) tersimpan di folder `05-Access-Connectivity/VPN-Configs` agar engineer baru bisa langsung connect.
