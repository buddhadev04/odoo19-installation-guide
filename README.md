# 🚀 Odoo Installation & Setup Guide (All Versions)

This repository provides a **complete step-by-step guide** to **download, install, and run Odoo (Community Edition)** from Git — on both **Windows** and **Linux (Ubuntu/Debian)**.

It supports:
- 🧩 **Odoo 19 (latest)**
- 🧱 **Older Versions:** 18.0, 17.0, 16.0, and earlier

---

## 📘 Table of Contents
1. [Overview](#-overview)
2. [Prerequisites](#-1-prerequisites)
3. [Clone Odoo from GitHub](#-2-clone-odoo-from-github)
4. [Set Up Virtual Environment](#-3-set-up-virtual-environment)
5. [Install Dependencies](#-4-install-dependencies)
6. [Configure PostgreSQL](#-5-configure-postgresql)
7. [Create Odoo Configuration File](#-6-create-odoo-configuration-file)
8. [Run Odoo](#-7-run-odoo)
9. [Optional: Custom Addons](#-8-optional-custom-addons)
10. [Update Odoo](#-9-update-odoo)
11. [Older Versions](#-10-installing-older-odoo-versions)


---

## 🧩 Overview
Odoo is an open-source business management suite that includes CRM, Accounting, Sales, Inventory, HR, and more.  
This guide helps you set up Odoo **from the official GitHub source** quickly on any system.

---

## 🧰 1. Prerequisites

### 🪟 For Windows
- [Git for Windows](https://git-scm.com/download/win)
- [Python 3.10+ or 3.12+](https://www.python.org/downloads/windows/) → ✅ *Check “Add Python to PATH” during install*
- [PostgreSQL 14+](https://www.postgresql.org/download/windows/)
- [Node.js (LTS) + npm](https://nodejs.org/en/download/)
- [wkhtmltopdf (for PDF reports)](https://wkhtmltopdf.org/downloads.html)

### 🐧 For Ubuntu / Debian
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git python3 python3-venv python3-pip postgresql \
nodejs npm wkhtmltopdf
