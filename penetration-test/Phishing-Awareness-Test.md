# Phishing Awareness Test — Educational PHP Demos

"These are notes derived from tests I conducted in my own laboratory environment; the tests in question were carried out within legal and ethical boundaries"

## Overview
This repository contains a simple, lightweight phishing simulation script built with PHP and exposed via Ngrok. The script is intended strictly for educational purposes to demonstrate how credentials can be captured in a controlled environment.

## Project Structure
- `index.php`: Main HTML/PHP file that captures credentials and redirects the user to the real Google page.
- `creds.log`: Plain-text file where captured email addresses and passwords are stored.
- `README.md`: Project documentation.

## How It Works
- **Capture:** When a user enters their email address and password, the PHP script processes the `POST` request.
- **Logging:** Credentials are appended to `creds.log` in the following format:
  - `Email: user@example.com | Password: secret123`
- **Redirect:** Immediately after logging, the user is redirected to the real Google page to create the impression of a successful sign-in.

## Setup Instructions (Kali Linux)
1. **Create the directory and log file**
   ```bash
   mkdir phishing-demo && cd phishing-demo
   touch creds.log
   ```
2. **Start the local server**
   Run the PHP built-in server on port 80:
   ```bash
   php -S 0.0.0.0:80
   ```
3. **Expose via Ngrok**
   In a separate terminal, run:
   ```bash
   ngrok http 80
   ```
   Copy and share the generated HTTPS URL only with authorized participants.

## Explanation
- **Educational purpose:** This script is designed solely for learning and demonstration.
- **Authorization:** Conduct exercises only in controlled environments or with explicit consent from participants.
- **No malware:** Uses only HTML/PHP; does not exploit JavaScript vulnerabilities or deliver malicious binaries.
  
