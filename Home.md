# Welcome to SaveRestrictedContentBot wiki!

## Project Overview
A smart solution that leverages Telegram bot to process media links in private chats. When users send message links containing media (videos/images/files) to the bot, it automatically extracts and relays the content through direct replies, bypassing forwarding restrictions when necessary.

## Key Features
- 🛡️ **Restricted Channel Bypass**: Relay content from Telegram channels with forwarding restrictions
- 🚄 **Sequential Processing**: Automatically queue and process multiple links in sequence
- 🎯 **Channel Subscription Gate**: Mandatory channel subscription for bot access

## Prerequisites
```plaintext
1. Server Requirement: Functional VPS/Server/PC with 24/7 connectivity and public network access
2. Telegram Assets: Active Telegram account for bot operations
```

## System Requirements
```plaintext
1. For Release Package: Ubuntu 20.04+ (64-bit)
2. For Source Code: Python 3.10+ with pip
```

## Deployment Prep
```bash
# If configured (Replace values with YOUR credentials):
# Release package: 
./manage_forward_bot.sh start

# Source code: 
pip3 install -r requirements.txt && python3 -m main
```

## Manual Navigation
Choose your language version:  
- [English User Guide ➜](https://github.com/jadrian77/SaveRestrictedContentBot/wiki/English%E2%80%90User%E2%80%90Guide)  
- [中文使用手册 ➜](%E4%B8%AD%E6%96%87%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)