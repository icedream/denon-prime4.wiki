# SSH Persistence Across Firmware Upgrades

## Overview

This guide explains how to prepare your Denon PRIME 4 filesystem so that SSH access persists when upgrading from a modified firmware (e.g., 4.3.4 with SSH enabled) to a newer official firmware (e.g., 5.0.0).

## The Overlay Mechanism

The Denon PRIME 4 uses **overlayfs** to separate persistent user data from the read-only root filesystem.

```mermaid
graph TD
    A[Boot Process] --> B[Mount Root Filesystem]
    A --> C[Mount /data Partition]
    B --> D[/etc - base config files]
    B --> E[/var - base variable data]
    C --> F[/data/system/etc/overlay]
    C --> G[/data/system/var/overlay]
    D --> H[overlayfs Merge]
    E --> I[overlayfs Merge]
    F --> H
    G --> I
    H --> J[/etc - merged view]
    I --> K[/var - merged view]
    style F fill:#90EE90
    style G fill:#90EE90
    style D fill:#FFB6C1
    style E fill:#FFB6C1
```

The `/data` partition (green) is **persistent** and survives firmware upgrades. The root filesystem (pink) is **read-only** and gets replaced on every upgrade.

When the system boots, overlayfs merges the `/data` overlay on top of the rootfs:

```mermaid
graph LR
    subgraph RootFS[/etc from Root Filesystem]
        A1[sshd_config]
        A2[passwd]
        A3[ssh/]
    end
    subgraph Overlay[/data/system/etc/overlay]
        B1[sshd_config.d/10-custom.conf]
        B2[ssh/authorized_keys.d/root/]
    end
    subgraph Merged[/etc merged view]
        C1[sshd_config + drop-in]
        C2[passwd]
        C3[ssh/authorized_keys.d/root/]
    end
    A1 --> C1
    B1 --> C1
    A2 --> C2
    A3 --> C3
    B2 --> C3
```

**Files in `/data/system/etc/overlay/` will override the rootfs `/etc` files.**

This means:
- ✅ Changes to `/data/system/etc/overlay/` **survive firmware upgrades**
- ❌ Changes to rootfs `/etc/` **are lost on firmware upgrade**

## Strategy for SSH Persistence

To maintain SSH access across upgrades:

1. **Put SSH configuration in `/data/system/etc/overlay/`** (persistent)
2. **Enable sshd.service via systemd drop-in** (persistent)
3. **Set root password and/or SSH keys** (persistent)

## Procedure

### Step 1: Connect to Your Device via SSH

If you already have SSH access from your modified 4.3.4 firmware:

```bash
ssh root@prime4
```

If you don't have SSH access yet, you'll need to use the modified firmware first.

### Step 2: Create Overlay Directory Structure

```bash
ssh root@prime4 'sudo mkdir -p /data/system/etc/overlay/ssh/sshd_config.d'
```

### Step 3: Configure SSH

Create an SSH configuration drop-in that allows your preferred authentication method:

#### Option A: Password Authentication

```bash
ssh root@prime4 << 'EOF'
sudo tee /data/system/etc/overlay/ssh/sshd_config.d/10-custom.conf > /dev/null << 'SSHCONF'
HostKey /etc/ssh/ssh_host_ed25519_key
HostKeyAlgorithms ssh-ed25519-cert-v01@openssh.com,ssh-ed25519

PermitRootLogin yes
PasswordAuthentication yes
KbdInteractiveAuthentication no
SSHCONF
EOF
```

#### Option B: SSH Key Authentication (More Secure)

```bash
# First, generate an SSH key pair on your computer (if you don't have one)
# ssh-keygen -t ed25519 -C "your@email.com"

# Copy your public key to the device
scp ~/.ssh/id_ed25519.pub root@prime4:/tmp/authorized_key

# Configure SSH to use your key
ssh root@prime4 << 'EOF'
sudo tee /data/system/etc/overlay/ssh/sshd_config.d/10-custom.conf > /dev/null << 'SSHCONF'
HostKey /etc/ssh/ssh_host_ed25519_key
HostKeyAlgorithms ssh-ed25519-cert-v01@openssh.com,ssh-ed25519

PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
AuthorizedKeysFile /etc/ssh/authorized_keys.d/%u
SSHCONF

# Create authorized keys directory
sudo mkdir -p /data/system/etc/overlay/ssh/authorized_keys.d/root

# Copy your public key
sudo cp /tmp/authorized_key /data/system/etc/overlay/ssh/authorized_keys.d/root/authorized_keys

# Clean up
sudo rm /tmp/authorized_key
EOF
```

### Step 4: Set Root Password (If Using Password Auth)

```bash
ssh root@prime4 'sudo passwd root'
# Enter your desired password when prompted
```

### Step 5: Enable SSH Service via Systemd Drop-in

The sshd.service needs to be enabled in a location that survives upgrades. We'll create a systemd drop-in:

```bash
ssh root@prime4 << 'EOF'
# Create systemd drop-in directory
sudo mkdir -p /data/system/etc/overlay/lib/systemd/system/multi-user.target.wants

# Create symlink to enable sshd.service
sudo ln -s ../../../../usr/lib/systemd/system/sshd.service \
  /data/system/etc/overlay/lib/systemd/system/multi-user.target.wants/sshd.service
EOF
```

**Note:** The symlink path is relative because overlayfs preserves the relative paths from the lower directory.

### Step 6: Verify Configuration

```bash
ssh root@prime4 << 'EOF'
# Check that files are in the overlay
ls -la /data/system/etc/overlay/ssh/sshd_config.d/
ls -la /data/system/etc/overlay/lib/systemd/system/multi-user.target.wants/

# Check that the overlay is working
cat /etc/ssh/sshd_config.d/10-custom.conf
systemctl status sshd
EOF
```

### Step 7: Reboot and Test

```bash
ssh root@prime4 'sudo reboot'
```

After reboot, verify SSH is still working:

```bash
ssh root@prime4
```

## Upgrading to 5.0.0

When you upgrade to Prime 5.0.0:

1. **The `/data` partition is NOT formatted** (it's a separate partition)
2. **Your SSH configuration in `/data/system/etc/overlay/` persists**
3. **The new rootfs will have its own sshd.service and sshd_config**
4. **Your overlay configuration will override the new defaults**

### After Upgrading to 5.0.0

1. **Connect via SSH** (should still work if configuration is correct)

2. **Verify SSH is running:**
   ```bash
   ssh root@prime4 'systemctl status sshd'
   ```

3. **If SSH is not running, check the service:**
   ```bash
   ssh root@prime4 'systemctl cat sshd.service'
   ssh root@prime4 'systemctl show sshd.service'
   ```

4. **If needed, adjust configuration for 5.0.0:**
   - The 5.0.0 sshd_config may have different defaults
   - Check `/etc/ssh/sshd_config` on the new firmware
   - Update your drop-in if necessary

## Troubleshooting

### SSH Not Working After Upgrade

1. **Check if sshd is enabled:**
   ```bash
   ssh root@prime4 'systemctl is-enabled sshd'
   ```

2. **Check if the overlay is mounted:**
   ```bash
   ssh root@prime4 'mount | grep overlay'
   ```

3. **Check overlay contents:**
   ```bash
   ssh root@prime4 'ls -la /data/system/etc/overlay/ssh/'
   ```

4. **Check sshd logs:**
   ```bash
   ssh root@prime4 'journalctl -u sshd -n 50'
   ```

### Overlay Not Working

If the overlay is not working, you may need to recreate the overlay configuration:

```bash
ssh root@prime4 << 'EOF'
# Check overlayfs configuration
cat /etc/az01/overlayfs.conf

# Check if overlay is mounted
mount | grep etc

# If not mounted, try to remount
sudo systemctl restart overlayfs-setup.service
sudo systemctl restart etc.mount
EOF
```

### Permission Issues

If you encounter permission errors:

```bash
ssh root@prime4 << 'EOF'
# Ensure correct permissions
sudo chmod 755 /data/system/etc/overlay
sudo chmod 755 /data/system/etc/overlay/ssh
sudo chmod 755 /data/system/etc/overlay/ssh/sshd_config.d
sudo chmod 644 /data/system/etc/overlay/ssh/sshd_config.d/10-custom.conf

# For SSH keys
sudo chmod 700 /data/system/etc/overlay/ssh/authorized_keys.d/root
sudo chmod 600 /data/system/etc/overlay/ssh/authorized_keys.d/root/authorized_keys
EOF
```

## Alternative: Using a Custom Script

If you prefer, you can create a script that applies the SSH configuration after every boot:

```bash
ssh root@prime4 << 'EOF'
sudo tee /usr/local/bin/enable-ssh.sh > /dev/null << 'SCRIPT'
#!/bin/bash
# Enable SSH persistence across upgrades

# Create overlay directory
sudo mkdir -p /data/system/etc/overlay/ssh/sshd_config.d
sudo mkdir -p /data/system/etc/overlay/ssh/authorized_keys.d/root

# Configure SSH
sudo tee /data/system/etc/overlay/ssh/sshd_config.d/10-custom.conf > /dev/null << 'SSHCONF'
HostKey /etc/ssh/ssh_host_ed25519_key
HostKeyAlgorithms ssh-ed25519-cert-v01@openssh.com,ssh-ed25519

PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
AuthorizedKeysFile /etc/ssh/authorized_keys.d/%u
SSHCONF

# Enable sshd.service
sudo mkdir -p /data/system/etc/overlay/lib/systemd/system/multi-user.target.wants
sudo ln -sf ../../../../usr/lib/systemd/system/sshd.service \
  /data/system/etc/overlay/lib/systemd/system/multi-user.target.wants/sshd.service

# Set permissions
sudo chmod 644 /data/system/etc/overlay/ssh/sshd_config.d/10-custom.conf
sudo chmod 700 /data/system/etc/overlay/ssh/authorized_keys.d/root
sudo chmod 600 /data/system/etc/overlay/ssh/authorized_keys.d/root/authorized_keys

echo "SSH configuration applied"
SCRIPT

sudo chmod +x /usr/local/bin/enable-ssh.sh
EOF
```

Then run it after each upgrade:

```bash
ssh root@prime4 'sudo /usr/local/bin/enable-ssh.sh'
```

## Security Considerations

### Password Authentication
- ⚠️ **Less secure** than SSH keys
- ⚠️ Vulnerable to brute force attacks
- ✅ Easier to set up
- ✅ Works with any SSH client

### SSH Key Authentication
- ✅ **More secure**
- ✅ Immune to brute force (with strong key)
- ✅ Recommended for production
- ⚠️ Requires key management

### Recommendations
1. **Use SSH key authentication** if possible
2. **Disable password authentication** after setting up keys
3. **Change default root password** immediately
4. **Consider using a non-root user** with sudo access
5. **Regularly update firmware** for security patches

## Additional Resources

- [Engine OS 5.x AZ01 Notes](https://github.com/icedream/denon-prime4/pull/102) - PR with SSH enablement findings on PRIME GO 5.0.1
- [Firmware Image Structure](https://github.com/icedream/denon-prime4/wiki/Firmware-image-structure) - Complete firmware documentation
