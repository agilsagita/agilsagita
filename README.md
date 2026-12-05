# Agil Bayu Sagita

**Infrastructure & network engineer** — PT Semesta Multitekno Indonesia (ISP / RTRW-Net).
Banyuwangi · Rusun Bali · Palembang.

Saya membangun dan mengoperasikan infrastruktur jaringan sungguhan, lalu memakai disiplin yang sama
untuk membaca kontrak on-chain: ambil sampel, bandingkan dengan baseline, tandai penyimpangan, laporkan
tanpa alarm palsu.

## Yang saya kerjakan

**Operasi jaringan** — MikroTik RouterOS, ZTE GPON OLT, WireGuard, monitoring produksi dengan deteksi
anomali dan laporan terjadwal. Prinsip: nol false positive. Alarm yang salah lebih mahal daripada tidak
ada alarm.

**Audit smart contract** — Foundry, fork test terhadap kontrak live di mainnet, PoC yang bisa dijalankan
ulang. Termasuk kebiasaan yang jarang: menulis hasil negatif secara terbuka ketika hipotesis gugur.

## Proyek terbuka

### [solana-validator-health](https://github.com/agilsagita/solana-validator-health)
Monitor kesehatan validator Solana lewat JSON-RPC publik. 24 metrik: delinquency, konsentrasi stake
(33/50/66%), distribusi komisi, dan daftar validator yang memungut **komisi 100%** — delegator di sana
menerima nol reward tanpa peringatan dari UI mana pun.

Python stdlib saja, tanpa dependensi. 12 unit test offline. Gagal terang-terangan (exit 1) saat RPC
bermasalah, bukan diam-diam menghasilkan angka salah.

```bash
python3 validator_health.py --html out.html
```

## Cara saya bekerja

- **Bukti di atas klaim.** Angka yang saya tulis harus bisa Anda reproduksi sendiri.
- **Kegagalan dilaporkan lebih dulu.** Kalau saya salah, Anda tahu dari saya, bukan dari sistem yang rusak.
- **Hasil negatif itu hasil.** "Tidak ada celah" adalah temuan yang berguna, bukan kegagalan.

---

*Terbuka untuk kerja teknis async — tooling, monitoring, audit.*
