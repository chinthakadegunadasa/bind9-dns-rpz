# Chapter 02: The Foundation - BIND9 Installation & Hardening
## (පදනම සැකසීම: BIND9 ස්ථාපනය සහ ආරක්ෂාව තහවුරු කිරීම)

In this chapter, we move from theory to action. We will install BIND9 on **Ubuntu 24.04 LTS** and apply "Zytrax-Standard" hardening. This ensures that before we add filtering (RPZ), our base server is a "Closed Resolver"—secure against external attacks.

---

### 2.1 Preparing the Ubuntu Environment
Before installing software, we must ensure the OS is updated and the system time is synchronized. DNS is extremely sensitive to time discrepancies (especially for DNSSEC).

```bash
# Update the system packages
sudo apt update && sudo apt upgrade -y

# Ensure Time Synchronization (NTP)
sudo apt install systemd-timesyncd -y
timedatectl set-ntp true
