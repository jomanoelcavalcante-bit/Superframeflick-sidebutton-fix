# Superframe Flick Pro – Side Button Fix (Linux)

Kernel module fix for **Superframe Flick Pro** mouse side buttons not working correctly on Linux.

This module patches the HID behavior so the side buttons are properly recognized.

---

# 📦 Supported Distros

- Fedora
- Arch Linux

---

# 🔧 Installation

## 🟥 Fedora

### 1️⃣ Install dependencies

```bash
sudo dnf install gcc make kernel-devel kernel-headers
```

Make sure your kernel headers match your current kernel:

```bash
uname -r
```

If needed:

```bash
sudo dnf install kernel-devel-$(uname -r) kernel-headers-$(uname -r)
```

---

### 2️⃣ Clone the repository

```bash
git clone https://github.com/eng-jomanoel/Superframeflick-sidebutton-fix.git
cd Superframeflick-sidebutton-fix
```

---

### 3️⃣ Build the module

```bash
make
```

---

### 4️⃣ Install the module

```bash
sudo make install
sudo depmod -a
```

---

### 5️⃣ Load the module

```bash
sudo modprobe hid_superframe_flickpro
```

---

### 6️⃣ Load automatically at boot (recommended)

```bash
echo hid_superframe_flickpro | sudo tee /etc/modules-load.d/superframe.conf
```

---

## 🟦 Arch Linux

### 1️⃣ Install dependencies

```bash
sudo pacman -S base-devel linux-headers
```

Make sure headers match your kernel:

```bash
uname -r
```

---

### 2️⃣ Clone the repository

```bash
git clone https://github.com/eng-jomanoel/Superframeflick-sidebutton-fix.git
cd Superframeflick-sidebutton-fix
```

---

### 3️⃣ Build

```bash
make
```

---

### 4️⃣ Install

```bash
sudo make install
sudo depmod -a
```

---

### 5️⃣ Load module

```bash
sudo modprobe hid_superframe_flickpro
```

---

### 6️⃣ Enable on boot

```bash
echo hid_superframe_flickpro | sudo tee /etc/modules-load.d/superframe.conf
```

---

# 🧪 Testing

Install evtest:

Fedora:
```bash
sudo dnf install evtest
```

Arch:
```bash
sudo pacman -S evtest
```

Run:

```bash
sudo evtest
```

Select your mouse and press the side buttons.  
If events appear → fix is working.

---

# 🔄 After Kernel Updates

If the module stops working after a kernel update:

```bash
cd Superframeflick-sidebutton-fix
make
sudo make install
sudo depmod -a
sudo modprobe hid_superframe_flickpro
```

---

# ❌ Uninstall

```bash
sudo rm /lib/modules/$(uname -r)/kernel/drivers/hid/hid-superframe-flickpro.ko.zst
sudo depmod -a
```

If you enabled auto-load:

```bash
sudo rm /etc/modules-load.d/superframe.conf
```

---

# ⚠ Notes

- This module is external and not officially supported by the Linux kernel.
- You may need to rebuild it after kernel updates.
- DKMS is not configured by default in this repository.
