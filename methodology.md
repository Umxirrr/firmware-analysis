# Command Reference — IoT Firmware Extraction Lab

## 1. Verify CH341A detected
```bash
lsusb | grep -i ch341
# Expected: ID 1a86:5512 QinHeng Electronics CH341
```

## 2. Install flashrom
```bash
sudo apt-get install flashrom
```

## 3. Dump firmware
```bash
sudo flashrom --programmer ch341a_spi \
  -c W25Q32BV/W25Q32CV/W25Q32DV \
  -r iball.bin
```

## 4. Extract firmware
```bash
binwalk -e iball.bin --run-as=root
```

## 5. Find credentials
```bash
cd _iball.bin.extracted/squashfs-root/etc
cat passwd.bak
```

## 6. Crack hashes
```bash
john passwd.bak \
  --wordlist=/home/kali/Downloads/rockyou_2025_00.txt \
  --format=md5crypt-long

john --show passwd.bak
```
