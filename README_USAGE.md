# Face Blurring and Anonymization Tool

This project provides a unified script for blurring faces in images or real-time webcam feed.

## Setup

1. **Create and activate virtual environment:**
   ```bash
   python3 -m venv venv_new
   source venv_new/bin/activate
   ```

2. **Install dependencies:**
   ```bash
   pip install numpy imutils opencv-contrib-python
   ```

## Usage

### Run on an Image
```bash
# Using pixelated blur method
python blur_faces.py --image opencv-face-blurring/examples/adrian.jpg --method pixelated

# Using gaussian blur method
python blur_faces.py --image opencv-face-blurring/examples/adrian.jpg --method gaussian
```

### Run on Webcam (Real-time)
```bash
# Using gaussian blur (default)
python blur_faces.py --method gaussian

# Using pixelated blur
python blur_faces.py --method pixelated
```

## Available Methods

- **gaussian** (default): Applies Gaussian blur to faces
- **pixelated**: Creates a pixelated effect on faces
- **simple**: Same as gaussian (alternative name)

## Additional Options

- `--blocks N`: Number of blocks for pixelated blurring (default: 20)
- `--confidence FLOAT`: Minimum confidence for face detection (default: 0.5)

## Example Commands

```bash
# Blur faces in an image with pixelated method
python blur_faces.py --image input.jpg --method pixelated

# Real-time webcam with gaussian blur
python blur_faces.py --method gaussian

# High confidence detection with more blocks for pixelation
python blur_faces.py --image input.jpg --method pixelated --confidence 0.7 --blocks 30
```

## Notes

- The script automatically saves blurred images with a "blurred_" prefix
- For webcam mode, press 'q' to quit
- The display window waits for a key press before closing (this is normal behavior)
- Face detection models are located in `opencv-face-blurring/face_detector/`
