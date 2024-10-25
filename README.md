# Landmark Detection <img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher_round.webp" alt="app-icon" width="30" height="30"/> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/android/android-original.svg" alt="android" width="30" height="30"/> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" alt="tensorflow" width="30" height="30"/>

Landmark Detection is a real-time computer vision app for Android. Point the camera at a famous building, monument or place and the app recognizes it on-device, with no network calls, and shows its name on top of the live camera preview. It is built with Jetpack Compose, CameraX and TensorFlow Lite.

* Note: Landmark Detection is developed based on Mr. Philipp Lackner's course.

## How It Works

```
CameraX frame ─► skip 5 of every 6 frames ─► center crop 321×321 ─► TensorFlow Lite classifier ─► label on screen
```

1. **Camera**: a `LifecycleCameraController` streams frames with the `IMAGE_ANALYSIS` use case, and `PreviewView` renders them as the background.
2. **Analyzer**: `TensorFlowLiteFrameAnalyzer` takes one frame out of every six, converts it to a `Bitmap` and center-crops it to the model's 321×321 input size.
3. **Classifier**: `TensorFlowLiteClassifier` corrects the frame's orientation from the camera rotation and runs the model on 2 threads. It returns the top result with a confidence score of at least 0.5.
4. **UI**: results are mapped to `ClassificationResults(label, score)` and shown as a banner at the top of the screen.

# <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" alt="tflite" width="30" height="30"/> The Model

The app uses Google's **`landmarks_classifier_europe_V1`** on-device vision model (`app/src/main/assets/landmarks_detector.tflite`), originally published on TensorFlow Hub and now on Kaggle Models.

| Property | Value |
| --- | --- |
| Task | Image classification (landmark recognition) |
| Region | Europe |
| Classes | ~99,000 landmarks |
| Input | 321 × 321 RGB image |
| Output | Probability for each landmark label |
| Size | ~50 MB |
| Labels | Embedded in the `.tflite` metadata |

Because the labels live inside the model metadata, the TensorFlow Lite Task Library reads them directly and no separate labels file is needed.

# <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jetpackcompose/jetpackcompose-original.svg" alt="compose" width="30" height="30"/> Jetpack Compose

Jetpack Compose is Android's modern declarative UI toolkit. The whole screen is a single `Box` composable: the camera preview fills it and a `Column` of results sits on top. The camera's `PreviewView` is a classic Android View, so it is embedded with `AndroidView`.

# <img src="https://cdn.jsdelivr.net/npm/@material-design-icons/svg@0.14.13/filled/photo_camera.svg" alt="camerax" width="30" height="30"/> CameraX

CameraX is a Jetpack library that makes camera development consistent across Android devices. This app uses `LifecycleCameraController`, which binds the camera to the activity lifecycle so it starts and stops with the screen, and an `ImageAnalysis.Analyzer` that gets every frame for processing.

# <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" alt="tflite" width="30" height="30"/> TensorFlow Lite

TensorFlow Lite runs machine learning models on mobile devices. The app uses the **Task Vision Library** (`ImageClassifier`), which handles image preprocessing, orientation and label mapping, so running the model only takes a few lines of code.

# Tech Stack

| | Library | Version |
| --- | --- | --- |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kotlin/kotlin-original.svg" width="20"/> | Kotlin | 1.9.0 |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jetpackcompose/jetpackcompose-original.svg" width="20"/> | Jetpack Compose (BOM) + Material 3 | 2023.03.00 |
| <img src="https://cdn.jsdelivr.net/npm/@material-design-icons/svg@0.14.13/filled/photo_camera.svg" width="20"/> | CameraX (core, camera2, lifecycle, view, video, extensions) | 1.3.0-rc01 |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" width="20"/> | TensorFlow Lite Task Vision | 0.4.0 |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" width="20"/> | TensorFlow Lite GPU / GPU delegate plugin | 2.9.0 / 0.4.0 |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/android/android-original.svg" width="20"/> | Min SDK / Target SDK | 24 / 34 |

# Project Structure

```
app/src/main/java/com/android/landmarkdetection/
├── MainActivity.kt                          # permissions, camera controller, Compose UI
├── domain/
│   ├── LandmarkClassifier.kt                # classifier contract
│   └── ClassificationResults.kt             # label + score
├── data/
│   └── TensorFlowLiteClassifier.kt          # TFLite ImageClassifier implementation
├── presentation/
│   ├── camera/CameraPreview.kt              # PreviewView inside Compose
│   └── tensorflow/TensorFlowLiteFrameAnalyzer.kt  # frame skipping + center crop
└── ui/theme/                                # colors, typography, theme
```

# Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Abtinz/Android-Computer-Vision-Landmark-Detection.git
   ```
2. Open the project in Android Studio.
3. Run it on a physical device (Android 7.0+) and allow camera access.
4. Point the camera at a European landmark, or at a photo of one on another screen.

# Acknowledgment

I would like to extend my heartfelt thanks to Philipp Lackner for his incredibly useful and inspiring Android development courses, especially this landmark recognition project, which is accessible here:

* AI Landmark Recognition With TensorFlow Lite and CameraX on Android (YouTube): https://www.youtube.com/watch?v=ViRfnLAR_Uc
* Source code: https://github.com/philipplackner/LandmarkRecognitionTensorflow

All credit for the original idea and course material goes to Philipp Lackner.

Also, thanks to Google and the TensorFlow team for the free, open `landmarks_classifier_europe_V1` model:

* Model: https://www.kaggle.com/models/google/landmarks/tfLite/classifier-europe-v1
