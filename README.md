# Keylogger Project — Cybersecurity Capstone

## Overview
This project was developed as a senior capstone project for a cybersecurity 
course, simulating ethical hacker roles and demonstrating technical programming 
skills in Python. The program captures keystrokes and logs them to a timestamped 
text file, then automatically deletes all logs and directories upon termination.

## Features
- Captures and logs all keystrokes with timestamps
- Automatically creates a new log directory and timestamped log file on launch
- Self-destructs all logs and directories after 60 seconds or when ESC is pressed
- Simulates real-world ethical hacking and penetration testing concepts

## Technologies Used
- Python 3
- pynput library
- logging module
- os and shutil modules

## Requirements
- Python 3 must be installed
- pynput library must be installed

## Installation
1. Install Python 3 from https://python.org
2. Open Command Prompt and run: pip install pynput

## How to Run
1. Navigate to the directory where KL.py is saved
2. Run the script with: python KL.py
3. The program will run silently for 60 seconds then self-terminate
4. Press ESC at any time to terminate early
5. All logs are automatically deleted upon termination

## Windows Defender Notice
This program may be flagged by Windows Defender or other antivirus software 
due to its keystroke logging functionality. This is expected behavior for any 
keylogger, even ones built for educational purposes.

To run the program you will need to:
1. Open Windows Security
2. Go to Virus & threat protection → Manage settings
3. Scroll down to Exclusions → Add or remove exclusions
4. Add the folder where KL.py is saved as an exclusion
5. Then run the program normally

## Important Notice
This project was created strictly for academic and educational purposes as 
part of a cybersecurity capstone. It is intended to demonstrate ethical hacking 
concepts and should not be used for any malicious or unauthorized purposes. 
The author does not condone or support any illegal or unethical use of this software.

## Author
Terry
