PlayFair - Stream Music Recognition

🎵 Description

A Python-based system that identifies songs playing from online radio streams in real-time using audio fingerprinting. Captures ~10-second audio samples and matches them against music databases.

🛠 Technologies Used

Python 3.8+ with PySide6 for GUI

FFmpeg for audio stream capture

Audd.io API for music recognition

Librosa & SoundFile for audio processing

Telegram Bot API for notifications

📦 Third-Party Software & APIs

FFmpeg (required) - Audio/video processing

Audd.io (required) - Music recognition API (free tier available)

Telegram Bot API (optional) - Push notifications

📁 Scripts Overview

main.py - Core Recognition Engine
Activation: python main.py --stream "STREAM_URL"

Captures audio from online streams via FFmpeg

Sends samples to Audd.io for identification

Logs results to CSV with metadata

Handles retry logic for reliability

PlayFair_gui.py - Graphical Interface
Activation: python PlayFair_gui.py

User-friendly PySide6 interface

Station presets and management

Real-time progress visualization

One-click recognition with animated feedback

telegram_alerts.py - Notification System
Activation: Automatically used by other scripts when configured

Sends HTML-formatted alerts to Telegram

Configurable message templates

Error handling and timeouts

⚡ Quick Start

pip install numpy librosa soundfile requests PySide6

Install FFmpeg and add to PATH

Get free API token from audd.io

Edit AUDD_API_TOKEN in mini_shazam.py

Run python shazam_gui.py or use command line version
