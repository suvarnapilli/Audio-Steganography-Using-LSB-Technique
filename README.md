# 🔒 Advanced Audio Steganography Using LSB Technique

A Python-based desktop application that hides secret text messages inside audio files using the **Least Significant Bit (LSB)** technique. The encoded audio is indistinguishable from the original, and the hidden message is protected by a randomly generated password delivered securely via email.

---

## 📌 Features

- **Hide messages in audio** — Embed secret text into WAV, MP3, FLAC, AAC, OGG, and M4A files
- **LSB steganography** — Message bits are encoded into the least significant bits of audio frames, leaving audio quality intact
- **Password protection** — A unique 10-character alphanumeric password is auto-generated for every encoded file
- **Secure email delivery** — The encoded audio file and its password are automatically emailed to the recipient via Gmail SMTP
- **Extract hidden messages** — Decode any encoded audio file using the correct password
- **Multi-format support** — Automatically converts non-WAV files to WAV before processing
- **Threaded processing** — Encoding and decoding run on background threads to keep the UI responsive
- **Simple GUI** — Built with Tkinter; no command-line knowledge required

---

## 🖥️ Screenshots

> *GUI window with Hide Text and Extract Text options on a black-themed interface.*

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3 |
| GUI | Tkinter |
| Audio processing | `wave`, `pydub` |
| Email | `smtplib`, `email` |
| Image display | `Pillow` (PIL) |
| Password generation | `secrets` |

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/audio-steganography.git
cd audio-steganography
```

### 2. Install dependencies

```bash
pip install pydub pillow requests
```

> **Note:** `pydub` requires [FFmpeg](https://ffmpeg.org/download.html) to be installed and added to your system PATH for non-WAV format support.

### 3. Run the application

```bash
python Audio_steganography.py
```

---

## 🚀 Usage

### Hiding a Message

1. Click **Hide Text**
2. Browse and select an audio file
3. Enter the secret message
4. Enter your Gmail address and [App Password](https://support.google.com/accounts/answer/185833)
5. Enter the recipient's email address
6. Click **Hide Message**

The app will encode the message, save the output as `encoded_output.wav`, and email it along with the decryption password to the recipient.

### Extracting a Message

1. Click **Extract Text**
2. Browse and select the encoded audio file
3. Enter the password received via email
4. Click **Decode**

---

## ⚙️ How It Works

1. The secret message is appended with a randomly generated password prefix and an end marker (`###`)
2. The full string is converted to binary
3. Each bit is written into the **least significant bit** of each audio frame byte
4. During decoding, LSBs are read back, reconstructed into characters, and the password is verified before revealing the message

Because only 1 bit per byte is altered, the change in audio quality is imperceptible to human ears.

---

## ⚠️ Prerequisites & Notes

- A **Gmail account** is required for email delivery
- Enable **2-Step Verification** and generate an [App Password](https://support.google.com/accounts/answer/185833) — do not use your regular Gmail password
- Message length must not exceed the number of audio frames in the file
- Output is always saved as `encoded_output.wav` in the working directory

---

## 📁 Project Structure

```
audio-steganography/
│
├── Audio_steganography.py   # Main application file
├── README.md
└── requirements.txt         # (optional, see below)
```

**`requirements.txt`**
```
pydub
pillow
requests
```

---

## 👥 Developers

This project was developed as part of a **Cyber Security Internship** at **Supraja Technologies**.

| Name | Employee ID | Email |
|---|---|---|
| Kotipalli S.S.N.V.S.S. Akshay | ST#IS#7662 | kotipalli.akshay@sasi.ac.in |
| Karumuri Keerthi Venkata Naga Jyothi | ST#IS#7666 | karumuri.keerthi@sasi.ac.in |
| Satti Veer Reddy | ST#IS#7653 | satti.veer@sasi.ac.in |
| Suvarna Anjali Pilli | ST#IS#7659 | pilli.suvarna@sasi.ac.in |
| Chepala Surya Naga Manikanta | ST#IS#7654 | chepala.manikanta@sasi.ac.in |
| Veeravalli Venkata Satya Sai Krishna | ST#IS#7664 | krishna.veeravalli@sasi.ac.in |

**Company:** Supraja Technologies — contact@suprajatechnologies.com

**Project Duration:** 25 June 2025 – 20 July 2025

---

## 📄 License

This project was developed for educational and internship purposes. All rights reserved by the respective developers and Supraja Technologies.
