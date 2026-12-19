# Sign Language Recognition Using CNN

## Project Overview
This project recognizes Indian Sign Language (ISL) alphabet gestures using a Convolutional Neural Network (CNN). It uses a webcam to capture hand gestures, predicts the corresponding alphabet, and converts recognized letters into speech.

## Technologies Used
- Python
- TensorFlow and Keras
- OpenCV
- NumPy
- CNN
- pyttsx3 (Text-to-Speech)

## Features
- Real-time hand gesture recognition using a webcam.
- Recognition of English alphabets A-Z.
- CNN-based image classification.
- Text-to-speech output.
- Live prediction display.

## Project Files
- `collect_dataset.py` – Collects hand gesture images.
- `train_model.py` – Trains the CNN model.
- `main.py` – Runs real-time sign language recognition.
- `labels.txt` – Stores class labels.
- `requirements.txt` – Lists required Python packages.

## Installation

1. Clone this repository:
   `git clone YOUR_REPOSITORY_URL`

2. Install dependencies:
   `pip install -r requirements.txt`

3. Collect the dataset:
   `python collect_dataset.py`

4. Train the model:
   `python train_model.py`

5. Run the application:
   `python main.py`

## Note
The trained model (`model.h5`) and dataset are not included in this repository. Generate them by following the steps above.

## Author
Sign Language Recognition Using CNN
