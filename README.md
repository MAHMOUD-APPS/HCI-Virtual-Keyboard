# Virtual Keyboard - HCI Project

A Kivy-based virtual keyboard application developed as part of the Human-Computer Interaction (HCI) course.

## Project Information:

    - Presented to: Dr. Salwa Osama
    - Presented by: Mahmoud Atta + Adel Rafaat
    - Course: HCI
    - Master Program: Software Engineering (2026)
    - Faculty of Computer Science and Artificial Intelligence
    - Helwan (Capital) University

## Overview

This project demonstrates a virtual on-screen keyboard built using Python and the Kivy framework. It provides a hands-on implementation of text entry using a virtual keyboard interface, which is a common interaction method in touch-based systems.

## Project Structure

```
HCI-Virtual-Keyboard/
├── README.md                 # This file
├── 01-installing-issue.jpg   # Installation troubleshooting reference
├── code/
│   ├── 00_project.py         # Basic virtual keyboard implementation
│   ├── 01_project_caps.py    # Enhanced version with Caps Lock support
│   └── Notes.txt             # Installation prerequisites and troubleshooting
├── Virtual_Keyboard_Research_Presentation_updated.pdf    # Presentation on virtual keyboard research
├── Virtual_Keyboard_Research_Presentation_updated.pptx   # Presentation on virtual keyboard research
├── 2014 - Usability Testing of Virtual Keyboard in Touch Screen with Questionnaire Method.pdf    # Research paper on virtual keyboard usability
└── 2015 - Text Entry on Tiny QWERTY Soft Keyboards.pdf    # Research paper on text entry on small keyboards
```

## Features

### Basic Version (`00_project.py`)

- Virtual keyboard displayed on screen
- Text input field for typing
- Support for alphanumeric keys
- Backspace and spacebar functionality

### Enhanced Version (`01_project_caps.py`)

- All features from basic version
- Caps Lock toggle support
- Uppercase letter input when Caps Lock is active

## Requirements

- **Python**: Version 3.7 to 3.13 (Python 3.14 is not yet supported by Kivy)
- **Kivy**: Latest version from PyPI
- **pip**: Python package manager

### Important Note on Python Version

Kivy does not currently have wheels built for Python 3.14. If you have Python 3.14 installed, you'll need to downgrade to Python 3.11, 3.12, or 3.13.

## Installation

1. **Check your Python version:**

   ```bash
   python --version
   ```

2. **If needed, install Python 3.13:**

   ```bash
   winget install Python.Python.3.13 -e
   ```

3. **Set Python 3.13 as default (optional):**

   ```bash
   py -3.13 --version
   py -0
   ```

4. **Install Kivy:**
   ```bash
   py -3.13 -m pip install kivy
   ```

## Running the Application

Navigate to the `code` directory and run either version:

### Basic Version:

```bash
python 00_project.py
```

### Enhanced Version (with Caps Lock):

```bash
python 01_project_caps.py
```

## Troubleshooting

**Issue:** Kivy installation fails with "No matching distribution found for kivy_deps.sdl2_dev"

**Cause:** Using Python 3.14 or later, which is not yet supported by Kivy.

**Solution:** Downgrade Python to version 3.11, 3.12, or 3.13 following the installation steps above.

## Research Materials

The project includes research papers and presentations on virtual keyboard usability:

- Usability Testing of Virtual Keyboard in Touch Screen (2014)
- Text Entry on Tiny QWERTY Soft Keyboards (2015)
- Project presentation files

## Technologies Used

- **Python** - Programming language
- **Kivy** - Open source Python framework for building multitouch applications

## License

This is an academic project for HCI course purposes.
