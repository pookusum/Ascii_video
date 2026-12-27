# ASCII ART – Video to ASCII Art Converter

Transform ordinary videos into visually appealing ASCII art directly in your terminal!

## About the Project

ASCII Trend is a Python-based application that converts video frames into ASCII characters in real time. It uses computer vision techniques to process video frames and represent them using different ASCII characters.

The application supports monochrome rendering, automatic video rotation, adjustable playback speed, and full-screen terminal output.

## Features

- Real-time video-to-ASCII conversion
- Full-screen terminal rendering
- Black-and-white (monochrome) output
- Automatic portrait-to-landscape rotation
- Image sharpening and contrast enhancement
- Adjustable playback speed
- Customizable ASCII character palette
- OpenCV-based video processing

## Technologies Used

- Python 3.12
- OpenCV
- NumPy
- ASCII Rendering
- Computer Vision

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/your-repository.git
```

Navigate to the project directory:

```bash
cd your-repository
```

Create a virtual environment:

```bash
py -3.12 -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Place your video file in the project directory, named `video.mp4`, or provide a video path manually.

Run:

```bash
python imissyou.py video.mp4
```

For monochrome output:

```bash
python imissyou.py video.mp4 --mono
```

For slower playback:

```bash
python imissyou.py video.mp4 --speed 0.3
```

## Requirements

- Python 3.12+
- Windows Terminal or modern Windows CMD
- OpenCV
- NumPy

## Future Improvements

- Support for more video formats
- Better ASCII image quality
- Custom rendering styles
- Configurable terminal resolution
- Performance optimization

## Author

Developed as a Python and Computer Vision project.

