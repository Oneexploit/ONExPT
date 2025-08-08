# 💬 Tkinter Chat with ONExPT

<div align="center">
  <img src="https://img.shields.io/badge/Python-3.7+-blue.svg" alt="Python Version">
  <img src="https://img.shields.io/badge/GUI-Tkinter-green.svg" alt="GUI Framework">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License">
</div>

A modern GUI chat application that interfaces with ONExPT (Terminal GPT) with multilingual support and chat history features.

## ✨ Features

- **Modern Tkinter UI**: Clean, macOS-inspired interface
- **Multilingual Support**: Real-time translation for 5 languages
- **Chat History**: Persistent conversation logging
- **Special Commands**: Built-in utilities like history clearing
- **Loading Animation Filter**: Removes terminal artifacts
- **Responsive Design**: Adapts to different window sizes

## 📦 Installation

### Prerequisites
- Python 3.7+
- TGPT installed in your system PATH

### 1. Install Dependencies
```bash
pip install googletrans==4.0.0-rc1 tkinter
```
# 2. Install ONExPT
Follow installation instructions for ONExPT from its official repository

## 🚀 Usage
Running the Application
```bash
python chat_app.py
```
- Special Commands
```bash 
del history | create -file # Clears chat history and creates new log file
```
## UI Customization
- Modify these color variables:

```python
primary_color = "#007aff"    # Main blue color
secondary_color = "#ffffff"  # White background
chat_bg_color = "#ffffff"    # Chat area color
button_hover_color = "#5e5bff" # Button hover effect
```

## 🌍 Translation Support
The app automatically:

1. Translates non-English input to English for ONExPT

2. Translates responses back to selected language

- Supported languages: English, Persian, Turkish, German, French