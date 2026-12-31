# Object Detection with OpenCV and SSD MobileNet V3

Object detection inference using OpenCV's `dnn` module and an SSD MobileNet V3 Large model pre-trained on the COCO dataset. No training is done here.

## Setup

OpenCV <5.x release as >=5.x can't load models in `.pb` format:

```bash
pip install "opencv-python<5" matplotlib jupyter
```

Download the model weights, config and `labels.txt` from the inputs of the [reference Kaggle notebook](https://www.kaggle.com/code/chienhsianghung/object-detection-using-opencv-inference)

## Usage

1. Put images in `test/`.
2. Open `object_detection_inference.ipynb` from the project folder.
3. Run all cells. Each image is shown with its bounding boxes, class names and confidence scores.

## How it works

1. Load the weights and config with `cv2.dnn_DetectionModel`.
2. Resize input to 320×320, scale and normalize pixel values, and convert BGR to RGB.
3. Map COCO class IDs to the names present in `labels.txt` (80 total).
4. Run detection with a confidence threshold of 0.5 and an NMS threshold of 0.4.
5. Draw the results on a copy of each image.

## Results

| Test object | Predicted class | Confidence | Correct |
|---|---|---|---|
| Bird | bird | 0.77 | Yes |
| Suitcase | suitcase | 0.70 | Yes |
| Keyboard | keyboard | 0.70 | Yes |

All 3 test images were predicted correctly.
