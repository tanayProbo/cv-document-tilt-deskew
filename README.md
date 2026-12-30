# CV Document Tilt Deskew

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> **Estimates page skew angle via Hough lines and automatically rotates documents upright.**

Category: **Document, Analysis & Utilities**

## Features

- Canny + probabilistic Hough transform dominant-angle estimator
- Median angle filtering rejects stray diagonal edges
- Smooth affine deskew warp with angle telemetry badge

## Installation

```bash
git clone https://github.com/tanayProbo/cv-document-tilt-deskew.git
cd cv-document-tilt-deskew
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- `d`: Toggle deskew correction on/off
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
