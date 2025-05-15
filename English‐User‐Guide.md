
# English User Guide

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Getting Started](#getting-started)
3. [FAQ](#faq)

---

## Prerequisites
### Obtaining Required Keys
- **Step 1**: How to apply for API Keys 
  - #### API_KEY
- **Step 2**: Setting Environment Variables
  ```bash
  export API_KEY="your_key_here"
  ```

## Getting Started
### Method 1: Start from Source Code
1. Clone the Repository
   ```bash
   git clone https://github.com/jadrian77/SaveRestrictedContentBot.git
   ```
2. Install Dependencies
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Project
   ```bash
   python -m main
   ```

### Method 2: Start from Pre-built Package
1. Download Latest Release
   ```bash
   wget -O "forward_bot.tar.gz" $(curl -s https://api.github.com/repos/LiangJiQi/SaveRestrictedContentBot/releases/latest | grep "browser_download_url" | cut -d '"' -f 4)
   ```
2. Extract and Run
   ```bash
   tar -xf forward_bot.tar.gz
   ./manage_forward_bot.sh start
   ```

---

## FAQ
- **Q1**: How to verify if the key is valid?
- **Q2**: What to do if port conflicts occur?
- **Back to Home**: [Home](../wiki/Home)
---
