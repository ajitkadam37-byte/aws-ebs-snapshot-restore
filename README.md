# 🚀 AWS Project: EBS Snapshot & Restore

## 📌 Project Overview
This project demonstrates how to create backups of an EC2 instance using EBS snapshots and restore data from those snapshots.

---

## 🎯 Objective
To implement a backup and disaster recovery solution using AWS EBS snapshots.

---

## 🛠️ Services Used
- Amazon EC2
- Amazon EBS

---

## 🧱 Architecture
EC2 Instance → EBS Volume → Snapshot → New Volume → Attached to EC2

---

## ⚙️ Implementation Steps

### 1. Identify EBS Volume
- Located attached volume from EC2 instance

### 2. Create Snapshot
- Created snapshot for backup

### 3. Create Volume from Snapshot
- Restored volume from snapshot

### 4. Attach Volume to EC2
- Attached new volume to instance

### 5. Verify Data
- Connected via SSH
- Mounted volume
- Verified files

---

## ✅ Result
- Successfully restored data from snapshot
- Verified data integrity

---

## ⚠️ Challenges Faced
- Volume not visible initially → resolved using `lsblk`
- Mount issue → fixed using correct device name

---

## 📚 Key Learnings
- EBS snapshot creation and management
- Disaster recovery in AWS
- Volume attachment and mounting

---

## 👨‍💻 Author
Ajit Kadam