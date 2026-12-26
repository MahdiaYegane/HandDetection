# Hand Detection

A webcam demo that uses cvzone hand tracking to detect and draw one hand in the live camera feed.

## Requirements

- Python 3
- A webcam
- OpenCV and cvzone (cvzone installs its hand-tracking dependencies)

```bash
python -m pip install opencv-python cvzone
```

## Run

```bash
python hand_detection.py
```

Press **Esc** to close the camera window. The script opens camera device `0`; change the index in `hand_detection.py` if needed.
