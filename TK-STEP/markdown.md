# Panduan Lengkap: Pasang dan Gunakan `tk` pada Amazon EC2 melalui iOS SSH

Panduan ini mengajar anda menyambung ke Amazon EC2 melalui aplikasi SSH iOS, memasang CLI `tk`, mengesahkan Turnkey, membuat kunci SSH, menyambungkannya kepada GitHub, dan menandatangani commit Git.

> **Ke mana arahan dijalankan:** semua arahan dalam blok Bash dijalankan di terminal **EC2**, selepas sambungan SSH berjaya. Arahan ini bukan dijalankan pada aplikasi iOS itu sendiri.

## 1. Sambung ke EC2

Anda memerlukan:

- Public IPv4 address atau Public DNS EC2
- Username:
  - Ubuntu: `ubuntu`
  - Amazon Linux: `ec2-user`
- SSH private key yang didaftarkan pada EC2/IOS SSH app
- Security Group EC2 membenarkan inbound TCP port `22` dari rangkaian anda

Sambung daripada aplikasi SSH iOS menggunakan public address, username dan private key EC2.

Selepas berjaya sambung, prompt patut menyerupai:

```text
ubuntu@ip-12-34-56-78:~$
```

atau:

```text
[ec2-user@ip-12-34-56-78 ~]$
```

Jangan gunakan key Turnkey untuk log masuk ke EC2. Key Turnkey adalah untuk SSH/Git selepas anda sudah berada di EC2.

## 2. Semak seni bina dan OS EC2

Jalankan arahan ini pada EC2:

```bash
uname -s
uname -m
cat /etc/os-release
```

`x86_64` atau `aarch64` diperlukan oleh installer `tk`. Maklumat OS dan seni bina membantu menentukan arahan pemasangan sokongan sistem.

Semak sama ada anda boleh menggunakan package manager:

```bash
sudo -v
```

Jangan masukkan password Turnkey atau private key ke terminal hanya untuk arahan ini.

## 3. Pasang alatan asas

### Ubuntu

```bash
sudo apt update
sudo apt install -y curl git ca-certificates
```

### Amazon Linux

```bash
sudo dnf update -y
sudo dnf install -y curl git ca-certificates
```

Semak:

```bash
git --version
curl --version
```

## 4. Pasang `tk`

Jalankan installer rasmi ini pada EC2:

```bash
curl --proto '=https' --tlsv1.2 -LsSf \
  https://raw.githubusercontent.com/tkhq/tk/main/install.sh | sh
```

Pastikan output mengandungi:

```text
Installed tk v... to /home/USER/.local/bin/tk
```

Jika installer memberi arahan untuk menambah folder ke `PATH`, jalankan:

```bash
export PATH="$HOME/.local/bin:$PATH"
tk --version
```

Untuk membuat export kekal pada sesi Bash:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.bashrc"
source "$HOME/.bashrc"
```

Untuk shell Zsh, gunakan:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.zshrc"
source "$HOME/.zshrc"
```

## 5. Penyelesaian jika mendapat `tk: command not found`

Semak sama ada fail binary wujud:

```bash
ls -l "$HOME/.local/bin/tk"
```

Jika wujud, cuba terus:

```bash
"$HOME/.local/bin/tk" --version
```

Kemudian tambah folder ke PATH:

```bash
export PATH="$HOME/.local/bin:$PATH"
tk --version
```

Semak PATH semasa:

```bash
printf '%s\n' "$PATH"
command -v tk
```

Jika fail tidak wujud, jalankan semula installer dalam langkah 4.

Untuk melihat data diagnostik tanpa mendedahkan rahsia:

```bash
uname -s
uname -m
echo "$SHELL"
ls -ld "$HOME/.local/bin"
```

## 6. Sediakan organisasi dan profil Turnkey

1. Buka <https://app.turnkey.com> pada iPhone atau komputer.
2. Daftar atau log masuk.
3. Pilih atau cipta organisasi.
4. Salin **Organization ID/UUID**.
5. Pastikan organisasi membenarkan penciptaan API credential, profil, kunci SSH dan menandatangani/menyetujui aktiviti.

Di EC2, cipta profil CLI:

```bash
tk profile create --profile-name admin --organization-id ORGANIZATION_UUID
```

Gantikan `ORGANIZATION_UUID` dengan ID sebenar tanpa kurungan.

CLI boleh memaparkan public key untuk didaftarkan kepada Turnkey. Ikut arahan CLI dan sahkan pendaftaran pada dashboard Turnkey.

Jangan tampal API private key, credential JSON atau secret Turnkey ke GitHub, README atau chat.

## 7. Log masuk dan sahkan profil

Gunakan profil yang dibuat:

```bash
tk login --profile-name admin
tk profile use --profile-name admin
tk auth status
tk whoami
```

`tk whoami` perlu menunjukkan identiti anda. Jika gagal:

- pastikan Organization UUID betul
- pastikan public key didaftarkan kepada pengguna yang betul
- pastikan policy membenarkan pemeriksaan identiti
- pastikan credential tersimpan dan belum tamat tempoh

Untuk melihat profil tersimpan:

```bash
tk profile list
tk profile show --profile-name admin
```

Untuk gunakan profil automatik dalam proses baru:

```bash
export TK_PROFILE=admin
echo 'export TK_PROFILE=admin' >> "$HOME/.bashrc"
source "$HOME/.bashrc"
```

## 8. Cipta kunci SSH dalam Turnkey

Cipta kunci Ed25519 bagi Turnkey:

```bash
tk ssh keys create --name ec2-github
tk ssh keys list
```

Dapatkan public key:

```bash
tk ssh public-key
```

Simpan salinan output pada clipboard anda untuk langkah seterusnya. Public key biasanya berbentuk:

```text
ssh-ed25519 AAAA... fingerprint/comment
```

Public key ini boleh dimasukkan ke GitHub atau `authorized_keys`. Private key tidak perlu dan tidak sepatutnya dieksport keluar daripada Turnkey.

Untuk kunci tertentu, gunakan fingerprint daripada `tk ssh keys list`:

```bash
tk ssh public-key --key SSH_FINGERPRINT
```

## 9. Tambah public key pada GitHub

1. Buka `https://github.com/settings/keys`.
2. Klik **New SSH key**.
3. Beri nama, contoh: `EC2 Turnkey`.
4. Tampal public key yang dipaparkan oleh `tk ssh public-key`.
5. Klik **Add SSH key**.

Untuk menyimpan public key sementara sebagai fail:

```bash
tk ssh public-key > /tmp/turnkey-github.pub
cat /tmp/turnkey-github.pub
```

Fail `/tmp/turnkey-github.pub` tidak mengandungi private key. Pemilik repo boleh memadankannya dengan Tetapan GitHub seperti biasa.

## 10. Hidupkan SSH agent `tk`

Mulakan agent:

```bash
tk ssh agent start
export SSH_AUTH_SOCK="$HOME/.config/turnkey/ssh-agent.sock"
```

Pastikan export kekal pada Bash akan datang:

```bash
grep -q 'SSH_AUTH_SOCK' "$HOME/.bashrc" || \
  echo 'export SSH_AUTH_SOCK="$HOME/.config/turnkey/ssh-agent.sock"' >> "$HOME/.bashrc"
source "$HOME/.bashrc"
```

Semak:

```bash
tk ssh agent status
ssh-add -L
```

`ssh-add -L` perlu memaparkan public key Turnkey.

Status dan kawalan agent:

```bash
# Semak status
tk ssh agent status

# Mulakan semula selepas log keluar atau keluar mesin
tk ssh agent start

# Hentikan agent
tk ssh agent stop
```

Jika sesi SSH baharu tidak mempunyai `SSH_AUTH_SOCK`, jalankan:

```bash
export SSH_AUTH_SOCK="$HOME/.config/turnkey/ssh-agent.sock"
ssh-add -L
```

## 11. Uji sambungan GitHub

Jalankan:

```bash
ssh -T git@github.com
```

Jawapan berjaya biasanya:

```text
Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

Jika terdapat arahan mengesahkan host key, bandingkan fingerprint dengan arahan rasmi GitHub atau policy organisasi. Jangan terus taip `yes` untuk host yang tidak disahkan.

## 12. Clone repo GitHub atau tukar remote

Untuk clone baru:

```bash
git clone git@github.com:OWNER/REPOSITORY.git
cd REPOSITORY
```

Untuk repo yang sudah disalin ke EC2:

```bash
cd /lokasi/repo/anda
git remote set-url origin git@github.com:OWNER/REPOSITORY.git
git remote -v
```

Gantikan `/lokasi/repo/anda`, `OWNER` dan `REPOSITORY`.

Uji akses baca:

```bash
git fetch origin
git status
```

## 13. Tetapkan identiti Git

Tetapkan nama dan e-mel yang mahu dipaparkan pada commit:

```bash
git config --global user.name "Nama Anda"
git config --global user.email "email@anda.com"
```

Semak:

```bash
git config --global --get user.name
git config --global --get user.email
git config --global --list
```

Gunakan e-mel yang disahkan pada GitHub jika ingin commit dipautkan kepada akaun anda.

## 14. Aktifkan tandatangan commit SSH

Dapatkan public key dan tetapkan sebagai signing key Git:

```bash
SSH_PUBLIC_KEY="$(tk ssh public-key)"

git config --global gpg.format ssh
git config --global gpg.ssh.program "$(command -v tk)"
git config --global user.signingkey "key::$SSH_PUBLIC_KEY"

mkdir -p "$HOME/.config/git"
printf '%s %s\n' "email@anda.com" "$SSH_PUBLIC_KEY" \
  >> "$HOME/.config/git/allowed_signers"

git config --global gpg.ssh.allowedSignersFile \
  "$HOME/.config/git/allowed_signers"
```

Gantikan `email@anda.com` dengan nilai yang sama seperti `git config --global user.email`.

Untuk tandatangan automatik setiap commit:

```bash
git config --global commit.gpgsign true
```

Semak konfigurasi:

```bash
git config --global --get gpg.format
git config --global --get gpg.ssh.program
git config --global --get user.signingkey
git config --global --get gpg.ssh.allowedSignersFile
git config --global --get commit.gpgsign
```

## 15. Uji tandatangan commit

Masuk ke repo Git:

```bash
cd /lokasi/repo/anda
git status
```

Cipta commit tandatangan ujian:

```bash
git commit -S --allow-empty -m "test signed commit"
git verify-commit HEAD
git log --show-signature -1
```

Jika berjaya, `git verify-commit` mengesahkan commit itu. Turnkey atau policy boleh meminta kelulusan sebelum tandatangan diterima.

Untuk tandatangan commit biasa tanpa tandatangan automatik:

```bash
git commit -S -m "commit ditandatangani"
```

Untuk tandatangan tag:

```bash
git tag -s v1.0.0 -m "v1.0.0"
git verify-tag v1.0.0
```

Untuk mematikan tandatangan automatik:

```bash
git config --global commit.gpgsign false
```

## 16. Senarai semak akhir

Jalankan arahan berikut pada EC2:

```bash
tk --version
command -v tk
tk auth status
tk whoami
tk ssh keys list
tk ssh agent status
echo "$SSH_AUTH_SOCK"
ssh-add -L
ssh -T git@github.com
git config --global --get gpg.format
git config --global --get gpg.ssh.program
git config --global --get user.signingkey
git config --global --get gpg.ssh.allowedSignersFile
```

Semua perkara berikut perlu benar:

- `tk --version` memaparkan versi
- `tk whoami` berjaya
- `tk ssh agent status` menunjukkan agent aktif
- `ssh-add -L` memaparkan kunci Turnkey
- `ssh -T git@github.com` mengenal pasti akaun GitHub
- `git verify-commit HEAD` mengesahkan tandatangan

## 17. Mencipta fail `.bashrc` dan lalai sesi

Contoh konfigurasi Bash yang selamat:

```bash
cat >> "$HOME/.bashrc" <<'EOF'

# Turnkey tk
export PATH="$HOME/.local/bin:$PATH"
export TK_PROFILE=admin
export SSH_AUTH_SOCK="$HOME/.config/turnkey/ssh-agent.sock"
EOF

source "$HOME/.bashrc"
```

Jangan jalankan `tk ssh agent start` secara automatik dalam `.bashrc` pada mesin berkongsi atau multi-user melainkan keselamatan telah disemak.

## 18. Keselamatan dan pemulihan

Untuk menghentikan agent:

```bash
tk ssh agent stop
```

Untuk melupakan kunci pada registry tempatan tanpa memadam kunci Turnkey:

```bash
tk ssh keys list
tk ssh keys remove --key SSH_FINGERPRINT
```

Gantikan `SSH_FINGERPRINT` dengan fingerprint sebenar.

Untuk menarik semula akses sepenuhnya:

1. Revoke atau padam API key Turnkey pada dashboard.
2. Padam/kemaskini policy yang membenarkan kunci atau tandatangan.
3. Keluarkan public key SSH daripada GitHub atau `authorized_keys` jika perlu.
4. Jalankan `tk ssh agent stop` pada EC2.
5. Padam profil/tempat credential local jika ia tidak lagi diperlukan:

```bash
tk profile delete --profile-name admin
```

Jika anda memadam profil dengan ini, pastikan anda tidak memerlukannya lagi atau mempunyai backup penyimpanan credential lain.

## 19. Troubleshooting ringkas

### `tk: command not found`

```bash
export PATH="$HOME/.local/bin:$PATH"
command -v tk
ls -l "$HOME/.local/bin/tk"
```

### `ssh-add: Could not open a connection`

```bash
tk ssh agent start
export SSH_AUTH_SOCK="$HOME/.config/turnkey/ssh-agent.sock"
ssh-add -L
```

### GitHub menolak kunci

Semak semula kunci dipaparkan:

```bash
tk ssh public-key
```

Bandingkan dengan kunci yang ditambah pada GitHub: `Settings > SSH and GPG keys`.

### SSH agent aktif tetapi GitHub tidak mengenal pasti

```bash
export SSH_AUTH_SOCK="$HOME/.config/turnkey/ssh-agent.sock"
tk ssh agent status
ssh-add -L
ssh -vT git@github.com
```

Berhenti mengongsi output `-v` jika ia mendedahkan hostname dalaman atau alamat rahsia.

### Commit gagal ditandatangani

Semak:

```bash
tk auth status
tk whoami
tk ssh keys list
tk ssh agent status
ssh-add -L
```

Semak policy Turnkey dan status aktiviti/kelulusan dalam dashboard.
