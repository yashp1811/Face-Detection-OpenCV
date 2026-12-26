# Face Detection with OpenCV

Real-time face detection from a webcam or video file, using OpenCV's pre-trained Haar cascade classifier.

## How it works

Each frame is converted to grayscale and passed to the frontal-face cascade. A rectangle is drawn around every face it finds.

## Run it

Requires Python 3 and a webcam or video file.

```bash
git clone https://github.com/yashp1811/Face-Detection-OpenCV.git
cd Face-Detection-OpenCV
pip install -r requirements.txt

python face_detection.py              # default webcam
python face_detection.py 1            # another webcam
python face_detection.py video.mp4    # video file
```

Press `q` to quit.

## Tuning

`detectMultiScale(gray, 1.1, 4)` in `face_detection.py` controls detection. Raise the last value to reduce false positives, or lower it to find more faces.

## License

The code is available under the [MIT License](LICENSE). `haarcascade_frontalface_default.xml` comes from OpenCV and keeps the Intel license included in that file.
