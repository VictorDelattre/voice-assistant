> Copyright © 2025 Victor Delattre — Restrictive Source-Available (RSAL-VD-1.0). **NOT open source.**
> See `LICENSE` for terms. View/run locally allowed; **redistribution & commercial use prohibited**.
> Contact the author for special agreements.

# Voice Assistant

This project is a portable voice assistant built on a Raspberry Pi 3B, using ChatGPT for speech interaction. Please read the [LICENSE](LICENSE) first.

## Project Overview

The system works as follows:
- **Raspberry Pi (C++):** records audio, sends it to the server, receives ChatGPT responses, and plays them back.
- **Node.js server:** manages API calls to ChatGPT/Whisper, processes data, and returns results to the Pi.
- **Cloud services (ChatGPT + Whisper):** handle speech-to-text and text-to-speech efficiently.

This repository hosts the C++ code that runs on the Raspberry Pi.

## Getting Started

### Dependencies

* Ensure you have C++20 installed on your machine.

* Install the necessary third-party libraries by executing the following command (Debian-based APT):
```bash
sudo apt-get update -y && sudo apt-get upgrade -y && sudo apt-get install libcurl4-openssl-dev libmp3lame-dev portaudio19-dev libsdl2-dev libsdl2-mixer-dev libsndfile1-dev
```

### Installing
```bash
git clone https://github.com/Zsombor00/Raspberry_pi_project.git
cd ./Raspberry_pi_project/VoiceAssistant/
bash ./scripts/launch_unix.sh
```

### Executing program

* You can launch the program via the terminal using the following command:
```bash
./build/VoiceAssistant
```

* Alternatively, create a systemd service to initiate the program on system startup.
