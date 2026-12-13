# FileVault – File & Text Encryption Tool

Cyber Security Capstone Project (Lenovo LEAP / Bharat Cares) – Area: Data Protection

## Problem statement
Sensitive files are stored without protection, increasing the risk of unauthorized access.

## Objective
Give anyone a simple way to encrypt and decrypt files and text with a password, so that stolen, lost or shared data stays unreadable to others.

## Features
- Encrypt and decrypt text messages (output is copyable Base64 text)
- Encrypt and decrypt any file (output is a `.fvault` file; the original name is restored on decryption)
- AES-256-GCM encryption with a key derived from the password (PBKDF2, SHA-256, 250,000 iterations, random salt and IV)
- Tamper detection: wrong password or modified data is rejected
- SHA-256 hash shown to verify file integrity
- Runs fully in the browser; no data is uploaded

## Technology stack
- HTML5, CSS3, JavaScript
- Web Crypto API (AES-GCM, PBKDF2, SHA-256)
- Git and GitHub

## How to run
1. Download or clone this repository.
2. Open `index.html` in Chrome or Edge.

## Security notes
- If the password is forgotten, the data cannot be recovered.
- Use a long, unique password for best protection.
- Intended for educational use.

## Future scope
- Drag-and-drop and multiple-file encryption
- Password strength indicator
- Folder (zip) encryption
- Desktop and mobile versions
- Public-key (RSA) encryption for sharing with others

## Author
PRATHANA SHAH 
