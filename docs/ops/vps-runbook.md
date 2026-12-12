# Runbook VPS Thya

Satu VPS menjalankan Dokploy, yang mengelola `apps/api` (server dan worker), `apps/web`, Postgres, dan Traefik (HTTPS). VPS ini juga dipakai project lain milik Rafee. Dokumen ini berisi cara masuk, apa saja yang sudah dipasang, operasi rutin, dan cara restore backup. Dokumen ini tidak memuat secret. Password, key, dan token disimpan di password manager Rafee.

Disiapkan 2026-10-25 di server pertama, dipindah ke server baru 2026-12-12. Pemilik: Rafee.

Catatan bertanggal sebelum 2026-12-12 ditulis untuk server lama (alias `thya` / `thya-ops`, nama service tanpa akhiran kedua). Catatan itu dibiarkan apa adanya sebagai riwayat; untuk server sekarang pakai alias dan nama service di bagian bertanggal 2026-12-12.

## Ringkasan

| | |
|---|---|
| Penyedia | Sumopod, provider Tencent, region Jakarta |
| Paket | 2 vCPU, RAM 8 GB, SSD 80 GB. Harga dan tanggal perpanjangan: lihat panel Sumopod |
| OS | Ubuntu 24.04 LTS, timezone Asia/Jakarta |
| IP publik | `43.173.13.72` (IPv4 saja). IP privat VPC `10.11.44.170` |
| Dokploy | v0.31.12 (Docker Swarm satu node, Traefik v3.6.25) |
| Dashboard | https://deploy.sayyidrafee.com |
| API + webhook WhatsApp | https://thya-api.sayyidrafee.com |
| Landing | https://thya.sayyidrafee.com |

**Batas egress Tencent bersifat keras.** Kalau kuota bandwidth bulanan habis, VPS dimatikan otomatis sampai bulan berikutnya ([docs Sumopod](https://docs.sumopod.com/guides/vps/monitor-bandwidth)). Cek tab **Usage** di panel sebelum demo, dan jangan memakai VPS ini untuk menyajikan file besar.

**Server lama** (`43.173.20.60`): decommissioned Des 2026, penghentian layanan dijadwalkan 2026-12-13. Tidak ada yang berjalan atau di-deploy ke sana lagi.

## Akses

### SSH

Login hanya dengan key. Login password dan root sudah dimatikan (`AllowUsers ubuntu rafee`). Alias untuk agent sama di Mac dan PC:

| Alias | User | Key | Sudo | Untuk |
|---|---|---|---|---|
| `ssh vps-ops` | `ubuntu` | Mac: `~/.ssh/vps_ops`. PC: lihat `~/.ssh/config.d/rafee-vps` | tanpa password (`sudo -n`) | coding agent / otomasi |

Alias ada di `~/.ssh/config` (Mac) dan `~/.ssh/config.d/rafee-vps` (PC). Agent tidak pernah melihat passphrase maupun password sudo.

Untuk mencabut akses satu agent, hapus baris key-nya dari `/home/ubuntu/.ssh/authorized_keys` (komentar key: `ops-agent-mac@rafee-vps`, `ops-agent-pc@rafee-vps`).

Menambah laptop baru: buat key di laptop itu (`ssh-keygen -t ed25519`), lalu dari sesi yang sudah masuk tambahkan isi `.pub`-nya ke `~/.ssh/authorized_keys` user yang bersangkutan. Jangan menyalin private key antar mesin.

### Untuk coding agent

Session agent baru yang mengurus infra cukup membaca dokumen ini, lalu memakai alias `vps-ops`:

- Akses: `ssh vps-ops '<perintah>'`. Ini user `ubuntu` dengan sudo tanpa password; jalankan perintah admin dengan `sudo -n`. Pakai `-o BatchMode=yes`. Kalau login minta passphrase, berhenti dan minta Rafee memuat key ke ssh-agent.
- Banyak perintah beruntun: buka satu koneksi master (`ssh -M -S ~/.ssh/cm/vps-ops -o ControlPersist=2h -fN vps-ops`, lalu `ssh -S ~/.ssh/cm/vps-ops vps-ops ...`), supaya tidak kena `ufw limit` (6 koneksi/30 detik). Path socket harus pendek.
- Dashboard Dokploy (`deploy.sayyidrafee.com`) milik Rafee. Agent tidak login ke sana; perubahan di UI (aplikasi, env, domain, backup) dipandu ke Rafee, lalu diverifikasi agent dari server (`docker service ls/ps/logs`, `/etc/dokploy/traefik/dynamic/`) dan dari luar (`curl`, `openssl s_client`).
- Repo: GitHub `sayyidrafeed/thya` lewat `gh` yang sudah login. Variable repo boleh diubah agent; secret (`DOKPLOY_*_WEBHOOK_URL`) diisi agent dengan `gh secret set <NAMA>`, nilainya dibaca dari stdin supaya tidak muncul di argumen perintah, riwayat shell, atau log.
- Batasan: agent tidak mengetik, mencetak, atau menyimpan password, token, private key, atau isi env. Cek env cukup dengan nama variabel atau panjangnya. Konfirmasi dulu ke Rafee sebelum mengubah sshd, firewall, atau Swarm, menghapus volume/data, atau reinstall. Sebelum menutup akses lama, pastikan sesi SSH baru bisa masuk. Jangan sentuh agent Tencent, dan jangan scan host selain VPS ini.

### Web Console (jalur darurat)

Tombol **Web Console** di panel Sumopod membuka konsol VNC (`tty1`). Jalurnya tidak lewat SSH, jadi tetap bisa dipakai saat SSH terkunci atau sshd rusak. Login dengan user `ubuntu` dan password di tab **Access** panel, atau user `rafee` dengan password sudo-nya. **Reset Password** di panel mengganti password `ubuntu`.

Pesan `atkbd serio0: Unknown key pressed` di konsol tidak berbahaya. Itu kode tombol dari VNC; tetap ketik seperti biasa.

### Dashboard Dokploy

https://deploy.sayyidrafee.com, akun admin milik Rafee dengan 2FA. Port 3000 tidak di-publish. Kalau domain atau sertifikat rusak sehingga dashboard tidak bisa dibuka, lihat [Memulihkan akses dashboard](#memulihkan-akses-dashboard).

## Lapisan keamanan

| Lapisan | Konfigurasi |
|---|---|
| Firewall panel Sumopod (Tencent) | Masuk hanya TCP 22, 80, 443 dan ICMP. Rule bawaan "Allow All Request" sudah dihapus. Port baru perlu rule di sini **dan** di host |
| ufw | `deny incoming`, `allow outgoing`; `22/tcp` LIMIT, `80/tcp`, `443/tcp` (IPv4 dan IPv6). Docker mem-publish port lewat iptables sehingga **melewati ufw**, itu sebabnya ada lapisan berikutnya |
| `vps-ingress.service` | Unit systemd one-shot yang memuat `/etc/nftables.d/vps-ingress.nft` (tabel `inet vps_ingress`, hook `prerouting` prioritas `mangle`, sebelum DNAT Docker). Di `eth0`: terima koneksi established/related dan balasan DHCP, buang TCP selain 22/80/443, buang semua UDP. Jadi hanya 22, 80, 443 yang terjangkau dari luar, meski ada port yang di-publish Docker |
| sshd | `/etc/ssh/sshd_config.d/00-vps-hardening.conf`: `PermitRootLogin no`, `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `AuthenticationMethods publickey`, `AllowUsers ubuntu rafee`, `MaxAuthTries 3`, `LoginGraceTime 30`, `X11Forwarding no`, dan `KexAlgorithms` dengan `sntrup761x25519-sha512@openssh.com` lebih dulu. Awalan `00` membuatnya dibaca sebelum `50-cloud-init.conf` (yang masih berisi `PasswordAuthentication yes`); di sshd nilai pertama yang menang |
| fail2ban | `/etc/fail2ban/jail.d/vps.local`: jail `sshd` (5 gagal dalam 10 menit → ban 1 jam) dan `recidive` (5 ban dalam 1 hari → ban 1 minggu). Ban lewat nftables |
| Update keamanan | unattended-upgrades aktif. Image Tencent mengomentari origin `-security`, jadi origin itu diaktifkan lewat `/etc/apt/apt.conf.d/52vps-unattended-upgrades`. Tidak ada reboot otomatis |
| Swap | `/swap.img` 1,9 GB bawaan image, `vm.swappiness=10` (`/etc/sysctl.d/90-vps-swap.conf`) |
| Jaringan Docker | Swarm di-init dengan `--default-addr-pool 10.200.0.0/16` supaya tidak bertabrakan dengan jaringan VPC (`10.11.x.x`) |

Hasil cek port dari luar (2026-10-25): 22, 80, 443 terbuka; 3000, 5432, 2377, 7946, 8080, 9000 tertutup.

Hasil cek port dari luar di server baru (2026-12-12): 22, 80, 443 terbuka; 3000, 5432, 2377, 7946, 8080, 9000 tidak menjawab.

`ufw limit 22/tcp` menolak IP yang membuka lebih dari 6 koneksi SSH dalam 30 detik. Skrip yang menjalankan banyak perintah SSH beruntun sebaiknya memakai satu koneksi (`ControlMaster`).

**Jangan dihapus:** `tat_agent`, `/usr/local/qcloud` (termasuk YunJing), dan user `lighthouse`. Semuanya agent milik Tencent. Fitur panel (Reset Password, Web Console) bergantung padanya, dan menghapusnya bisa dianggap mengakali kontrol platform ([Tencent Cloud AUP](https://www.tencentcloud.com/document/product/301/9245)).

**Kepatuhan:** pengujian keamanan hanya boleh ke VPS ini sendiri ([Customer Security Assessment Policy](https://www.tencentcloud.com/document/product/301/41938)). Jangan scan host lain, jangan mining, proxy publik, atau email massal.

## DNS

Semua record **DNS only** (awan abu-abu di Cloudflare). Traefik mengambil sertifikat Let's Encrypt lewat HTTP challenge di port 80, dan webhook Meta langsung sampai ke VPS.

| Zona | Type | Name | Content | Status |
|---|---|---|---|---|
| `sayyidrafee.com` | A | `deploy` | `43.173.13.72` | aktif |
| `sayyidrafee.com` | A | `thya-api` | `43.173.13.72` | aktif |
| `sayyidrafee.com` | A | `thya` | `43.173.13.72` | aktif |

Record `thya` di `veterantech.id` tidak dipakai lagi. Per 2026-12-12 namanya tidak ada (`Non-existent domain`).

## Postgres

- Service Dokploy `thya-db` di project `thya`, nama service Swarm `thya-db-yhfnxu-zywinb`, image `pgvector/pgvector:0.8.7-pg17` (PostgreSQL 17.12 per 2026-12-12). Versi di-pin; pg18 tidak dipakai karena image pg18 memindahkan direktori data dan berbenturan dengan mount `/var/lib/postgresql/data` bawaan Dokploy. Data di volume `thya-db-yhfnxu-zywinb-data`.
- Database `thya`, user `thya` (superuser di container ini). Password di-generate Dokploy dan hanya terlihat di tab database itu.
- **Tidak ada External Port.** Service hanya terhubung ke `dokploy-network`. Aplikasi `thya-api` memakai *Internal Connection URL* dari tab database (host `thya-db-yhfnxu-zywinb`, port 5432, database `thya`) sebagai env `DATABASE_URL`.
- Schema dibuat migrasi Drizzle `apps/api/drizzle/` saat server start (`src/db/migrate.ts`, dengan advisory lock). Migrasi yang sudah tercatat di `drizzle.__drizzle_migrations` tidak dijalankan ulang, jadi perubahan schema berikutnya harus berupa file migrasi baru, bukan edit file lama.
- Extension `vector` 0.8.7 tersedia. Belum ada migrasi yang membuatnya, karena schema belum memakai kolom vector. Migrasi pertama yang butuh embedding cukup menambahkan `CREATE EXTENSION IF NOT EXISTS vector;`.
- Cek cepat dari VPS (agent): `ssh vps-ops 'sudo docker exec $(sudo docker ps -q -f name=thya-db) psql -U thya -d thya -c "\dt"'`.

Diverifikasi 2026-10-25 lewat `ssh thya-ops`:
- `docker service inspect thya-db-yhfnxu`: `Endpoint.Ports` kosong, hanya `dokploy-network`; tidak ada listener 5432 di host (`ss -ltnp`).
- `psql`: `select version()` → 17.11; `pg_available_extensions` → `vector` 0.8.7; `BEGIN; CREATE EXTENSION vector; ROLLBACK;` berhasil.
- `thya-api-nc08wz` punya env `DATABASE_URL` (dicek nama variabelnya saja).
- Migrasi engine di DB kosong: container sekali pakai `oven/bun:1.4.2` di `dokploy-network` dengan `DATABASE_URL` dari spec `thya-api` (tidak dicetak), menjalankan `runMigrations` dari `apps/api/src/db/migrate.ts`. Host `thya-db-yhfnxu` terjangkau. Run pertama sukses (98 ms), run kedua tanpa perubahan. Hasilnya 18 tabel di `public` dan satu baris di `drizzle.__drizzle_migrations` (`0000_init`). Container, file sementara, dan image `oven/bun` sudah dihapus dari VPS.
- Image `thya-api:main` yang jalan saat itu belum memakai DB. Koneksi dari aplikasi sungguhan baru terbukti setelah kode engine di-deploy.

Diverifikasi 2026-12-12 lewat `ssh vps-ops`:
- `docker service ls`: `thya-db-yhfnxu-zywinb` 1/1, image `pgvector/pgvector:0.8.7-pg17`, kolom PORTS kosong. Port 5432 tidak menjawab dari luar.
- `psql`: `select version()` → PostgreSQL 17.12; `drizzle.__drizzle_migrations` berisi 8 baris.
- `DATABASE_URL` di `thya-api` menunjuk host `thya-db-yhfnxu-zywinb:5432`, database `thya` (hanya bagian setelah `@` yang dibaca).

### Lokal

`scripts/db-local.sh` menjalankan container `thya-postgres` dengan image yang sama, di `127.0.0.1:5452`, volume `thya-pgdata`, plus database `thya_test` untuk tes integrasi. Login `thya/thya` hanya untuk lokal. `DATABASE_URL` dan `TEST_DATABASE_URL` di `.env.example` sudah cocok dengan script ini. Container dibatasi 512 MB dan 1 CPU, tanpa auto-restart, karena MacBook Rafee (M4, 16 GB) dipakai bersama project lain. Matikan dengan `scripts/db-local.sh stop` setelah selesai; datanya tetap ada di volume.

### Backup

**Tidak ada backup otomatis.** Destination R2 dan jadwal backup tidak pernah dipasang, dan Rafee memutuskan tidak memasang backup harian (2026-12-12). Isi DB hanya ada di volume `thya-db-yhfnxu-zywinb-data` di VPS ini, tanpa salinan di tempat lain. Kalau VPS atau volumenya hilang, datanya hilang.

Sebelum operasi berisiko, buat dump manual dari Mac atau PC:

```bash
ssh vps-ops 'sudo docker exec $(sudo docker ps -q -f name=thya-db) pg_dump -U thya -d thya -Fc' > thya-$(date +%F).dump
```

Perintah ini hanya membaca (dicoba 2026-12-12, menghasilkan dump sekitar 2 MB). Simpan file dump di luar VPS.

### Restore

Tanpa backup otomatis, tidak ada destination untuk restore lewat dashboard. Restore hanya bisa dari dump manual di atas. Restore menimpa isi database tujuan; untuk latihan, restore dulu ke database lain.

```bash
scp thya-2026-12-12.dump vps-ops:/tmp/
ssh vps-ops
CID=$(sudo docker ps -q -f name=thya-db)
sudo docker exec -i "$CID" pg_restore -U thya -d thya --clean --if-exists --no-owner < /tmp/thya-2026-12-12.dump
rm /tmp/thya-2026-12-12.dump
```

Perintah restore ini belum diuji di server sekarang.

## Aplikasi dan CI/CD

Image dibangun di GitHub Actions, bukan di VPS. Dengan begitu RAM VPS tidak terpakai untuk build, dan yang masuk ke VPS hanya hasil pull image (ingress, tidak memakan kuota egress).

```
push ke main → CI (fmt, lint, typecheck, test)
             → Publish images: build apps/api dan apps/web → ghcr.io/sayyidrafeed/thya-{api,web}:main + :sha-<commit>
             → POST ke webhook Auto Deploy Dokploy (api, worker, web) → Dokploy pull :main dan restart service
```

- Workflow: `.github/workflows/ci.yml` dan `.github/workflows/publish-images.yml`. Publish hanya berjalan setelah CI sukses pada push ke `main`; pull request tidak pernah sampai ke tahap publish.
- Dockerfile: `apps/api/Dockerfile` (Bun 1.4.5, user non-root `bun`, `HEALTHCHECK` ke `/health`) dan `apps/web/Dockerfile` (static export → nginx). Keduanya di-build dari root repo.
- Pengaturan repo GitHub (Settings → Secrets and variables → Actions):

| Nama | Jenis | Isi |
|---|---|---|
| `API_PUBLIC_URL` | variable | `https://thya-api.sayyidrafee.com` (build arg `NEXT_PUBLIC_API_URL` untuk web) |
| `DOKPLOY_API_WEBHOOK_URL` | **secret** | Webhook URL aplikasi `thya-api` (tab General → Auto Deploy on, lalu tab Deployments → Webhook URL). Diisi dengan `gh secret set`, nilai dari stdin; token di URL itu cukup untuk memicu deploy |
| `DOKPLOY_WORKER_WEBHOOK_URL` | **secret** | Sama, untuk aplikasi `thya-worker` (image yang sama dengan `thya-api`, jadi di-redeploy bersama) |
| `DOKPLOY_WEB_WEBHOOK_URL` | **secret** | Sama, untuk aplikasi `web` |

  Ketiga secret harus menunjuk ke Dokploy di https://deploy.sayyidrafee.com. Server lama tidak boleh menerima deploy lagi.

  Kalau secret webhook belum diisi, workflow tetap mem-publish image dan melewati langkah deploy. Webhook dipilih daripada API key Dokploy karena API key setara akses admin, sedangkan webhook hanya bisa memicu deploy satu aplikasi. Kalau URL bocor, buat ulang token di Dokploy (Deployments → Refresh Token).

### Aplikasi `thya-api` di Dokploy

- Project `thya` → Application `thya-api`, Provider **Docker**: image `ghcr.io/sayyidrafeed/thya-api:main`, Registry URL `ghcr.io`. Kalau package GHCR dibuat public, username dan password dikosongkan. Kalau private, isi username GitHub dan PAT (classic) dengan scope `read:packages` saja.
- Env (tab Environment, tidak ada di repo maupun image): `NETRA_API_KEY`, `NETRA_BASE_URL=https://api.netraruntime.com/v1`, `NETRA_MODEL=deepseek/deepseek-v4.1-flash`, `PORT=3001`, `DATABASE_URL`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_APP_SECRET`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_RECAP_TEMPLATE`, `WHATSAPP_REMINDER_TEMPLATE`. Daftar ini dicek lewat nama variabel di `docker service inspect` (2026-12-12). `WEB_ORIGINS` sudah dihapus bersama CORS (PR #9).
- Domain: `thya-api.sayyidrafee.com`, path `/`, container port `3001`, HTTPS Let's Encrypt.
- Health check: `GET /health` menjawab `status`, `db`, `jobs`, `whatsapp`, `queueLagSeconds`, dan `webhookDrops` (lihat [Membaca pesan yang dibuang webhook](#membaca-pesan-yang-dibuang-webhook)). HTTP 503 hanya kalau DB tidak terjangkau.
- Rollback: ubah image ke `ghcr.io/sayyidrafeed/thya-api:sha-<commit-sebelumnya>`, lalu Deploy. Kembalikan ke `:main` setelah perbaikan di-push.

### Aplikasi `thya-worker` di Dokploy

- Image sama dengan `thya-api` (`ghcr.io/sayyidrafeed/thya-api:main`), command `bun src/worker.ts`. Tanpa domain dan tanpa `PORT`. Env: `DATABASE_URL`, `NETRA_API_KEY`, `NETRA_BASE_URL`, `NETRA_MODEL`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_APP_SECRET`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_VERIFY_TOKEN`.
- Redeploy lewat `DOKPLOY_WORKER_WEBHOOK_URL`, di job yang sama dengan `thya-api`.

### Aplikasi `web` (landing) di Dokploy

- Project `thya` → Application `web`, Provider **Docker**: image `ghcr.io/sayyidrafeed/thya-web:main`, Registry URL `ghcr.io`, tanpa kredensial. Tidak ada env; URL API sudah tertanam saat build (variable repo `API_PUBLIC_URL`, termasuk di `connect-src` CSP).
- Domain: `thya.sayyidrafee.com`, path `/`, container port `3000` (nginx-unprivileged), HTTPS Let's Encrypt.
- Mengganti URL API berarti ubah `API_PUBLIC_URL` di GitHub, lalu build ulang. Env di Dokploy tidak berpengaruh untuk web.

Diverifikasi 2026-10-25: `/` dan `/demo` → 200; header CSP, `X-Frame-Options: DENY`, dan `nosniff` aktif; preflight CORS dari origin landing → 204; satu pesan `/demo/chat` lewat jalur publik dijawab sampai `finishReason: stop`.

Sejak 2026-12-12 API tidak mengirim header CORS lagi (PR #9), jadi preflight di atas tidak berlaku.

Diverifikasi 2026-12-12, deploy pertama lewat server baru (commit `fa42568`, PR #9):
- Actions: CI (run 48967097568) dan Publish images (run 48967195269) sukses. Langkah "Redeploy on Dokploy" untuk api dan web, serta "Redeploy worker on Dokploy", masing-masing menjawab `{"message":"Application deployed successfully"}` dari `curl --fail-with-body`.
- Server (`vps-ops`, `43.173.13.72`): `thya-api-nc08wz-gjytq3` dan `thya-worker-acoexr-lfxxxa` mulai 11:11–11:12 UTC dengan image id `c4af9d876ee2` (`thya-api:main`, digest manifest `sha256:03de1c828b76…` sama dengan yang dipublish); `thya-web-gyei8s-kh2hjg` mulai 11:11 UTC dengan digest `sha256:819226fc2f57…`, sama dengan yang dipublish (isi web tidak berubah, jadi konfigurasi image masih bertanggal 2026-12-06). Semua 1/1.
- `https://thya-api.sayyidrafee.com/health` → 200 (`status`, `db`, `jobs` bernilai `ok`), `https://thya.sayyidrafee.com` → 200.

## Operasi rutin

| Kapan | Apa |
|---|---|
| Mingguan | Panel → tab **Usage**: sisa bandwidth |
| Setelah unattended-upgrades memasang kernel | `ssh vps-ops 'test -f /var/run/reboot-required && echo PERLU_REBOOT'`, lalu `ssh vps-ops sudo reboot`. Reboot menghentikan semua project di VPS ini sebentar |
| Update Dokploy | Dashboard → Settings → **Updates** |
| Docker | Paket `docker-ce` di-*hold* oleh installer Dokploy; jangan di-upgrade manual tanpa cek kompatibilitas Dokploy |
| Bulanan: disk | `ssh vps-ops 'df -h / && sudo docker system df'`. Setiap deploy memindahkan tag `:main` dan meninggalkan image lama `<none>`, tapi layer-nya dipakai bersama, jadi pertambahannya kecil (2026-10-25: yang bisa dihapus 253 MB, disk kosong 45 GB). Kalau sisa disk di bawah 10 GB: `ssh vps-ops 'sudo docker image prune -f && sudo apt-get clean'` |
| Cek ban fail2ban | `ssh vps-ops sudo fail2ban-client status sshd`. Membuka ban: `sudo fail2ban-client set sshd unbanip <IP>` |

### Memulihkan akses dashboard

Port 3000 tidak di-publish, dan firewall panel serta `vps-ingress.service` menutupnya dari internet. Kalau https://deploy.sayyidrafee.com tidak bisa dibuka (DNS berubah, sertifikat gagal), ada dua jalur:

1. **Tunnel SSH ke task Dokploy.** Cari alamat task di `docker_gwbridge` (antarmuka `eth1` di network namespace container; alamatnya berubah kalau task restart), pastikan `/api/health` menjawab 200, lalu teruskan port:

```bash
ssh vps-ops 'P=$(sudo docker inspect --format "{{.State.Pid}}" $(sudo docker ps -q -f name=dokploy.1)); sudo nsenter -t $P -n ip -4 -o addr show eth1'
ssh vps-ops 'curl -s -o /dev/null -w "%{http_code}\n" http://<alamat>:3000/api/health'
ssh -N -L 3000:<alamat>:3000 vps-ops     # biarkan terbuka, lalu buka http://localhost:3000
```

   Dicoba 2026-12-12: alamat `eth1` menjawab 200, sedangkan alamat overlay `dokploy-network` tidak terjangkau dari host.

2. **`settings.togglePanelPort`** lewat API Dokploy, untuk membuka port 3000 sementara. Dokploy tidak mengizinkan penggantian domain panel selama port itu tidak di-publish, jadi langkah ini perlu kalau yang diubah adalah domain panelnya. Menutup lagi harus lewat panel itu sendiri (host `deploy.sayyidrafee.com`; lewat tunnel, kirim header `Host: deploy.sayyidrafee.com`).

### Kalau SSH terkunci

1. Buka Web Console di panel, lalu login `ubuntu` atau `rafee`.
2. Cek `sudo sshd -t`, `sudo ufw status`, dan `sudo fail2ban-client status sshd`.
3. Kalau sshd tidak mau start karena konfigurasi: pindahkan `/etc/ssh/sshd_config.d/00-vps-hardening.conf` ke `/root/`, lalu `sudo systemctl restart ssh`. Setelah masalahnya ketemu, kembalikan file itu.

## Webhook, onboarding pilot, dan reset nomor demo

Ditambahkan 2026-10-28. Script onboarding dan reset menulis ke database. Di produksi, Rafee yang menjalankannya, bukan agent.

### Membaca pesan yang dibuang webhook

Setiap request webhook yang ditolak, dan setiap perubahan di dalam webhook yang dibuang, menulis satu baris log JSON dan menambah satu hitungan. Baris itu hanya berisi kode alasan, contohnya `{"event":"webhook-drop","reason":"bad_signature"}`. Isi pesan, nomor telepon, `wamid`, dan signature tidak pernah ikut.

Hitungan per alasan ada di `/health` API, di field `webhookDrops`:

```bash
curl -s https://thya-api.sayyidrafee.com/health
# ... "webhookDrops":{"since":"2026-10-28T01:00:00.000Z","counts":{"bad_verify_token":0,"bad_signature":3, ...}}
```

`since` adalah waktu proses API mulai menghitung, dalam UTC. Hitungan kembali ke 0 setiap deploy atau restart, jadi bandingkan `since` dengan jam uji. Worker tidak menerima webhook, sehingga `/health` worker selalu menulis `webhookDrops: null`.

Rekap dari log tanpa membaca isi pesan:

```bash
ssh vps-ops 'sudo docker service logs --since 24h thya-api-nc08wz-gjytq3 2>&1 | grep -o "\"reason\":\"[a-z_]*\"" | sort | uniq -c'
```

| Kode | Yang terjadi | Penyebab yang paling mungkin | Tindakan |
|---|---|---|---|
| `bad_verify_token` | Verifikasi webhook (GET) dijawab 403 | Verify token di Meta beda dengan `WHATSAPP_VERIFY_TOKEN`, atau ada yang membuka URL webhook | Samakan token di Meta → WhatsApp → Configuration |
| `bad_signature` | POST tanpa signature atau dengan signature salah, dijawab 401 | `WHATSAPP_APP_SECRET` bukan App Secret milik app Meta yang mengirim. Kalau angkanya naik satu setiap penguji mengirim pesan, penyebabnya ini | Bandingkan App Secret di Meta (App settings → Basic) dengan env. Cek nama dan panjang env saja |
| `bad_json` | Body bukan JSON, dijawab 400 | Request bukan dari Meta | Abaikan kalau jarang |
| `schema_mismatch` | JSON bertanda tangan sah, tapi bentuknya tidak dikenali kode. Dijawab 200 lalu dibuang | Meta mengirim bentuk baru, seperti pesan terusan sebelum perbaikan 27 Okt | Perbaiki skema di `apps/api/src/channels/whatsapp/inbound.ts`. Ambil contoh payload dari tombol Test di dashboard Meta, bukan dari log |
| `other_phone_number` | Perubahan untuk `phone_number_id` lain, dibuang | `WHATSAPP_PHONE_NUMBER_ID` beda dengan nomor yang dikirimi pesan, atau ada nomor lain di app yang sama | Samakan env dengan Phone number ID di Meta → WhatsApp → API Setup |
| `other_field` | Perubahan di field selain `messages`, dibuang | App juga berlangganan field lain, misalnya status template | Aman diabaikan selama pesan masuk normal |

Urutan cek kalau pesan uji tidak dibalas:

1. Kalau semua hitungan tetap 0 dan jumlah `inbound_messages` tidak bertambah, Meta tidak mengirim ke server. Cek langganan field `messages`, callback URL, dan daftar nomor penerima nomor test. Jumlah baris dicek dengan `ssh vps-ops 'sudo docker exec $(sudo docker ps -q -f name=thya-db) psql -U thya -d thya -Atc "select count(*) from inbound_messages"'`.
2. Kalau `bad_signature` atau `other_phone_number` naik satu per pesan uji, perbaiki env yang disebut di tabel, lalu deploy ulang.
3. Kalau hitungan tetap 0 tapi `inbound_messages` bertambah, pesan sudah tersimpan. Cek `jobs` dan `queueLagSeconds` di `/health`, lalu log `agent-turn` di worker.

### Menjalankan script di produksi

Image `thya-api` tidak membawa folder `apps/api/scripts`, jadi folder itu disalin ke container yang sedang jalan. Env container sudah berisi `DATABASE_URL`. Dari root repo di Mac atau PC, pada commit yang sedang ter-deploy:

```bash
ssh vps-ops 'mkdir -p /tmp/thya-ops'
scp -r apps/api/scripts vps-ops:/tmp/thya-ops/
ssh vps-ops
CID=$(sudo docker ps -q -f name=thya-api)
sudo docker cp /tmp/thya-ops/scripts "$CID":/app/apps/api/
```

Folder itu hilang sendiri di deploy berikutnya. Hapus `/tmp/thya-ops` di VPS setelah selesai.

### Onboarding pemilik pilot

Prasyarat:

- Backup Postgres sudah aktif dan lulus uji restore (bagian [Backup](#backup)), karena ini data UMKM sungguhan. Per 2026-12-12 tidak ada backup otomatis (keputusan Rafee), jadi syarat ini perlu diputuskan ulang sebelum pilot.
- Consent tertulis pemilik sudah dicatat sebelum onboarding: teks yang disetujui, tanggal, dan nama pemilik. Tempat penyimpanannya mengikuti keputusan P2, yang masih terbuka. Tanpa consent, onboarding tidak dijalankan.
- Migrasi `0007_pilot_onboarding` sudah ter-deploy. Migrasi ini jalan otomatis saat `thya-api` start.

Langkah:

1. Salin `apps/api/scripts/pilot-onboarding.example.json` ke folder di luar repo, misalnya `~/thya-pilot/warung-x.json`. File ini akan berisi nomor asli pemilik, jadi jangan di-commit.
2. Isi `phone` (boleh diawali 08 atau 62), `business` (nama, jenis, kota, jam buka dan jam tutup 0 sampai 24), dan `menu`.
   - `category`: minuman kopi masuk `kopi`, minuman lain seperti teh, jeruk, dan air mineral masuk `non-kopi`, semua makanan termasuk camilan dan paket masuk `makanan`, dan yang bukan makanan atau minuman seperti biaya bungkus masuk `lainnya`.
   - `cost` wajib untuk setiap menu. Satu menu tanpa modal membuat semua giliran usaha itu gagal sampai cakupan modal parsial (E10) dibangun. Tulis `"source": "owner"` kalau pemilik tahu angkanya. Kalau tidak tahu, tawarkan separuh, sepertiga, atau seperempat harga jual seperti jalur chat, lalu tulis angkanya dengan `"source": "estimate"`.
3. Pastikan folder `scripts` sudah ada di container (bagian [Menjalankan script di produksi](#menjalankan-script-di-produksi)). Salin file ke VPS dan ke container, jalankan, lalu hapus kedua salinan file itu:

```bash
scp ~/thya-pilot/warung-x.json vps-ops:/tmp/thya-ops/pilot.json
ssh vps-ops
CID=$(sudo docker ps -q -f name=thya-api)
sudo docker cp /tmp/thya-ops/pilot.json "$CID":/tmp/pilot.json
sudo docker exec -w /app/apps/api "$CID" bun scripts/onboard-business.ts /tmp/pilot.json
sudo docker exec -u root "$CID" rm /tmp/pilot.json
rm /tmp/thya-ops/pilot.json
```

4. Output yang benar diawali `Usaha pilot dibuat: <nama> (<id>).` lalu `Menu baru: ...`. File yang salah ditolak dengan daftar field yang perlu diperbaiki, dan tidak ada yang ditulis. Usaha pilot tidak pernah mendapat transaksi seed. `phone:register` untuk nomor pilot gagal dengan pesan `is not the demo shop or a copy of it`.
5. Untuk menambah menu, tambahkan ke file yang sama lalu jalankan lagi. Hanya menu baru yang masuk. Kalau harga, kategori, atau modal di file beda dengan yang tersimpan, script menulis `Tidak diubah karena beda dengan yang tersimpan: ...` dan tidak mengubahnya. Pemilik bisa mengubah modal lewat chat. Harga jual belum bisa diubah lewat chat (F5b).
6. Nomor yang sudah didaftarkan sebagai salinan demo lewat `phone:register` ditolak. Pakai nomor lain.
7. Minta pemilik mengirim "halo". Balasan Thya harus memakai nama usahanya, bukan Kopi Senja.

### Reset nomor demo

Reset hanya berlaku untuk nomor tim atau presenter yang didaftarkan lewat `phone:register`, yaitu salinan Kopi Senja. Script menolak usaha pilot dan nomor yang belum terdaftar, dan hanya menyentuh satu usaha.

1. Kalau angka latensi gladi masih dibutuhkan, ambil dulu dari `inbound_messages` dan `outbound_messages`. Reset menghapus baris keduanya untuk nomor itu.
2. Pastikan tidak ada yang sedang chat dari nomor itu.
3. Pastikan folder `scripts` sudah ada di container (bagian [Menjalankan script di produksi](#menjalankan-script-di-produksi)), lalu jalankan tanpa flag. Tanpa flag, script hanya mencetak jumlah baris per tabel yang akan dihapus dan tidak menghapus apa pun.

```bash
ssh vps-ops
CID=$(sudo docker ps -q -f name=thya-api)
sudo docker exec -w /app/apps/api "$CID" bun scripts/reset-demo-phone.ts 62812xxxxxxxx
```

4. Kalau angkanya masuk akal, jalankan lagi dengan `--confirm` di akhir perintah. Dalam satu transaksi, script menghapus draft, jadwal, `payments`, `channel_sales`, `channel_commissions`, `sheet_connections`, transaksi dan modal selain seed, riwayat percakapan (`messages`, `conversation_summaries`, `concept_events`, `inbound_messages`, `outbound_messages`), dan gambar di `attachments`. Setelah itu seed demo diisi ulang sampai 30 hari ke depan.
5. Yang tetap ada: profil usaha, menu, transaksi dan modal seed, serta trace (`agent_turns`, `agent_steps`), supaya gladi yang gagal masih bisa dibaca.

Di lokal, perintah yang sama tersedia dari `apps/api` sebagai `bun run pilot:onboard <file>` dan `bun run phone:reset <nomor> [--confirm]`. Keduanya memakai `DATABASE_URL` di `.env` root.

## Setup dari nol (ringkas)

Urutan yang dipakai di server pertama (2026-10-25), dengan nama file disesuaikan ke konfigurasi server sekarang (2026-12-12), untuk mengulang di VPS baru:

1. Panel: firewall TCP 22/80/443 + ICMP, hapus "Allow All Request".
2. Pasang key agent ke user `ubuntu` (`ssh-copy-id`). Root di image Tencent tidak menerima login password lewat SSH; user awalnya `ubuntu`.
3. `apt full-upgrade`, pasang `fail2ban ufw unattended-upgrades`, timezone Asia/Jakarta, drop-in unattended-upgrades (`52vps-unattended-upgrades`) dan swappiness (`90-vps-swap.conf`), user `rafee` + key-nya, reboot.
4. Rafee: `ssh -t vps-ops sudo passwd rafee`.
5. Drop-in sshd (`00-vps-hardening.conf`), `sshd -t`, reload. Tes dari sesi baru: key masuk, password dan root ditolak. Sesi lama tetap terbuka sampai tes lolos.
6. ufw 22 (limit)/80/443, enable. fail2ban `vps.local`. `vps-ingress.service` dengan `/etc/nftables.d/vps-ingress.nft`.
7. Baca skrip https://dokploy.com/install.sh, lalu jalankan dengan `DOCKER_SWARM_INIT_ARGS="--default-addr-pool 10.200.0.0/16 --default-addr-pool-mask-length 24"`.
8. Buat admin lewat tunnel ke port 3000 (lihat [Memulihkan akses dashboard](#memulihkan-akses-dashboard)), aktifkan 2FA, set Server Domain + Let's Encrypt, lalu tutup lagi port 3000.
9. Postgres pgvector (tanpa backup otomatis, lihat [Backup](#backup)).
10. Variable dan secret repo GitHub, aplikasi Dokploy dari image GHCR, lalu domain.

## Status dan yang masih menunggu

Per 2026-10-25:

- [x] Hardening, firewall, fail2ban, update keamanan otomatis
- [x] Dokploy + dashboard HTTPS, port 3000 ditutup
- [x] Postgres `thya-db` (pgvector pg17, tanpa port publik), `DATABASE_URL` terpasang di `thya-api`, migrasi engine teruji dari jaringan internal (2026-10-25, lihat [Postgres](#postgres))
- [ ] Destination R2 + jadwal backup (ditunda lagi oleh Rafee setelah DB dibuat, 2026-10-25). Wajib aktif sebelum ada data UMKM sungguhan di DB
- [ ] Uji backup manual dan uji restore
- [x] Repo `sayyidrafeed/thya` (public) di GitHub
- [x] CI/CD GitHub Actions → GHCR → webhook Dokploy, diuji ujung ke ujung; `https://thya-api.sayyidrafee.com/health` → `{"ok":true}`
- [ ] Aktifkan 2FA Dokploy (belum dikonfirmasi)
- [x] Landing `thya.veterantech.id` di Dokploy VPS ini, redeploy otomatis lewat webhook
- [ ] Catat batas bandwidth paket dari tab Usage

Per 2026-12-12 (server baru):

- [x] Pindah ke VPS baru `43.173.13.72` (Dokploy v0.31.12): `thya-db`, `thya-api`, `thya-worker`, `thya-web` jalan 1/1
- [x] Deploy pertama lewat server baru sukses, tiga webhook menjawab 2xx, image yang jalan sama dengan yang dipublish, `/health` dan landing 200 (lihat [Aplikasi dan CI/CD](#aplikasi-dan-cicd))
- [x] Firewall panel hanya 22/80/443 + ICMP, UFW + fail2ban, `vps-ingress.service` aktif
- [x] Server lama decommissioned (penghentian layanan dijadwalkan 2026-12-13)
- [ ] Backup R2: tidak dipasang. Rafee memutuskan tanpa backup harian; daftar di atas yang menyebut destination R2 dan uji restore tidak akan dikerjakan
