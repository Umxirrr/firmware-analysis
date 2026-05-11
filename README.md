# IoT Firmware Extraction & Credential Recovery Lab

## Objective
Extract firmware directly from an IoT router SPI flash chip using a CH341A
hardware programmer, analyze the filesystem, recover password hashes, and
crack them offline — without touching the network.

## Target Device
| Detail | Info |
|--------|------|
| Device | iBall Router |
| Chipset | MediaTek MT7628 |
| Flash Chip | Winbond W25Q32BV (4MB SPI NOR) |
| Filesystem | SquashFS v4.0 (xz compressed, 547 inodes) |
| Firmware Date | 2018-03-19 |

## Tools Used
| Tool | Purpose |
|------|---------|
| CH341A SPI Programmer | Hardware flash chip reader |
| flashrom v1.6.0 | Raw firmware dump via SPI |
| Binwalk | Firmware analysis and extraction |
| John the Ripper | Offline password hash cracking |
| rockyou_2025 | Dictionary wordlist |

## Attack Chain

### Phase 1 — Hardware Setup
- Connected CH341A programmer to Kali Linux via USB
- Verified: `lsusb` → ID 1a86:5512 QinHeng Electronics CH341
- Attached programmer clip to Winbond W25Q32BV on router PCB

### Phase 2 — Firmware Dump
```bash
sudo apt-get install flashrom

sudo flashrom --programmer ch341a_spi \
  -c W25Q32BV/W25Q32CV/W25Q32DV \
  -r iball.bin
# Reading flash... done → iball.bin (4096 kB)
```

### Phase 3 — Firmware Extraction
```bash
binwalk -e iball.bin --run-as=root
# LZMA at 0x10200
# SquashFS at 0x100000

cd _iball.bin.extracted/squashfs-root/etc
ls
# passwd  passwd.bak  MT7628_AP_2T2R-4L_V15.BIN ...
```

### Phase 4 — Credential Exposure
```bash
cat passwd.bak
# admin:$1$$iC.dUsGpxNNJGeOm1dFio/:0:0:root:/:/bin/sh
# dropbear:x:500:500:dropbear:/var/dropbear:/bin/sh
# nobody:*:0:0:nobody:/:/bin/sh
```

### Phase 5 — Offline Password Cracking
```bash
john passwd.bak \
  --wordlist=/home/kali/Downloads/rockyou_2025_00.txt \
  --format=md5crypt-long

# Result: 1234  (admin) — cracked instantly at 21,760 c/s
```

## Findings Summary

| Finding | Severity |
|---------|----------|
| Default password `1234` on admin | 🔴 Critical |
| MD5crypt ($1$) — broken algorithm | 🔴 Critical |
| No SPI flash read protection | 🔴 Critical |
| Credentials in unencrypted firmware | 🔴 Critical |
| No secure boot / firmware signing | 🟠 High |

## OWASP IoT Top 10 Mapping

| Vulnerability | OWASP IoT Category |
|--------------|-------------------|
| Default password `1234` | I1 — Weak/Hardcoded Passwords |
| MD5crypt hash | I7 — Insecure Data Transfer and Storage |
| No flash read protection | I5 — Insecure/Outdated Components |
| Unencrypted firmware | I9 — Insecure Default Settings |

## Mitigations

| Vulnerability | Fix |
|--------------|-----|
| Weak default password | Unique per-device credentials at manufacturing |
| MD5crypt ($1$) | Replace with SHA-512 ($6$) minimum |
| No flash protection | Enable WP pin + OTP lock on flash chip |
| Unencrypted firmware | Firmware encryption + verified boot |
| Credential exposure | Secure enclave / TPM-backed storage |

## Lab Walkthrough

| Step | Screenshot |
|------|-----------|
| CH341A programmer hardware | ![ch341a](screenshots/ch341a-chip.png) |
| Physical PCB connection | ![pcb](screenshots/IMG_20260511_144732.jpg) |
| Programmer clipped to flash chip | ![clip](screenshots/IMG_20260511_145538.jpg) |
| flashrom installed | ![install](screenshots/Installed-Flashrom-tool.png) |
| Firmware dump complete | ![dump](screenshots/firmware-extracted.png) |
| Binwalk extraction + /etc found | ![binwalk](screenshots/extracting-firmware.png) |
| passwd.bak hash exposed | ![passwd](screenshots/extracting-exposed-passwdhashes.png) |
| John cracked → password: 1234 | ![cracked](screenshots/cracked-passwd-usingjohn.png) |

## Disclaimer
> All testing performed on a personally owned iBall router in a controlled
> lab environment for educational and research purposes only.

## Author
Umair Shaikh | B.Tech Electronics System Engineering | NIELIT
IEEE Published | C-DAC ML for Cybersecurity
Focused on IoT Security | Firmware Analysis | Hardware Pentesting
