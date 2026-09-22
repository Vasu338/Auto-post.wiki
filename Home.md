Welcome to the Auto-post wiki!

# 📚 Auto-post: Official Documentation

Welcome to the Auto-post documentation! This guide explains how our automated data extraction and publishing pipeline works.

## 🏗️ System Architecture
Our system runs on a highly efficient 3-step pipeline:

1. **Target Identification:** We identify dynamic websites and platforms that contain valuable structured data.
2. **Data Extraction (Webclaw API):** This is the core engine. Since traditional scrapers get blocked by 403 Forbidden errors and CDNs, we route our extraction through **[Webclaw](https://webclaw.io)**. Webclaw effortlessly bypasses these blocks and returns clean, ready-to-use Markdown/JSON data.
3. **Automation & Publishing:** The clean data is then processed via our internal automation tool (like n8n) and published directly to community channels (Telegram/Discord).

## ⚙️ Why we use Webclaw?
Handling proxy rotations and solving captchas is expensive and time-consuming. By integrating the Webclaw OSS grant, Auto-post guarantees a seamless, unbroken data pipeline without the headache of infrastructure management.
