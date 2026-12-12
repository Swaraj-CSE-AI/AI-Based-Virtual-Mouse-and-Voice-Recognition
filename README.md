# AI-Based Virtual Mouse and Voice Recognition

A real-time, AI-powered human-computer interaction system that enables users to control their computers using hand gestures and voice commands without relying on conventional input devices.

The system combines Computer Vision, Machine Learning, Offline Speech Recognition and a web-based monitoring dashboard to provide an accessible, touchless and cost-effective alternative to traditional computer interaction.

## Features

- Real-time hand detection and tracking using MediaPipe Hands.
- Virtual mouse control using six hand gestures.
- Hybrid gesture classification using geometric rules and an optional Support Vector Machine (SVM).
- Scale-normalized feature extraction for distance-independent gesture recognition.
- Kalman filtering for smooth and stable cursor movement.
- Temporal gesture validation to reduce unintended actions.
- Offline voice recognition using Vosk and Kaldi.
- Grammar-constrained speech recognition with confidence-based validation.
- Unified command execution for gesture and voice inputs.
- Flask-based real-time monitoring dashboard.
- Admin authentication, session management and audit logging.
- Personalized gesture model training and calibration.
- No specialized hardware required.

## System Architecture

The system consists of two parallel processing pipelines that communicate through a unified Controller.

### Gesture Pipeline

Webcam → OpenCV → MediaPipe Hands → Feature Extraction → Hybrid Classification → Temporal Validation → Controller

### Voice Pipeline

Microphone → PyAudio → Vosk/Kaldi → Grammar and Confidence Validation → Controller

### Command Execution

Unified Controller → PyAutoGUI / OS APIs → Mouse, Keyboard, Browser and System Actions

Both pipelines operate concurrently, while the Controller synchronizes command execution to minimize conflicts between gesture and voice inputs.

![System Architecture](assets/architecture.png)

## Key Technical Contributions

### 1. Scale-Normalized Gesture Recognition

Hand landmark distances are normalized relative to hand size rather than relying on fixed pixel thresholds. This improves gesture recognition across different hand-to-camera distances.

### 2. Confidence-Based Hybrid Classification

The system combines deterministic geometric rules with an optional SVM classifier using an RBF kernel.

When a trained SVM model is available, its prediction is accepted if the confidence exceeds a configurable threshold. Otherwise, the system falls back to rule-based classification.

### 3. Temporal Gesture Stabilization

Continuous actions such as cursor movement and scrolling are processed with minimal delay, while discrete actions such as clicking and dragging require additional gesture validation to reduce accidental activation.

### 4. Offline Speech Recognition

Vosk processes microphone input locally using predefined command phrases. Grammar constraints and confidence thresholds help reject unsupported or uncertain commands without requiring cloud-based speech recognition.

### 5. Unified Command Controller

Gesture and voice commands are routed through a common Controller with thread synchronization, providing coordinated execution of mouse, keyboard, browser and system-level operations.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| OpenCV | Real-time video capture and processing |
| MediaPipe Hands | Detection of 21 hand landmarks |
| Scikit-learn | SVM gesture classification |
| NumPy | Numerical computation and feature extraction |
| Pandas | Gesture dataset processing |
| Joblib | Trained model storage and loading |
| Vosk / Kaldi | Offline speech recognition |
| PyAudio | Microphone audio capture |
| PyAutoGUI | Desktop automation and input control |
| Flask | Web dashboard and backend APIs |
| HTML, CSS, JavaScript | Dashboard frontend |
| psutil | CPU and memory monitoring |
| Kalman Filter | Cursor movement stabilization |

## Supported Hand Gestures

| Gesture | Hand Position | Action |
|---|---|---|
| Pointer | Index finger extended | Cursor movement |
| Left Click | Four fingers extended | Left mouse click |
| Double Click | Two consecutive palm gestures | Double mouse click |
| Right Click | Thumb and index finger pinch | Right mouse click |
| Scroll | Index and middle fingers extended | Scroll up or down |
| Drag and Drop | Thumb and middle finger pinch, index extended | Drag and release objects |
| Idle | Closed fist | No mouse action |

## Supported Voice Commands

The system supports multiple categories of voice commands.

| Category | Example Commands |
|---|---|
| Mouse Control | `left click`, `right click`, `double click` |
| Scrolling | `scroll up`, `scroll down` |
| Applications | `open chrome`, `open notepad`, `open calculator` |
| Window Management | `close window`, `minimize`, `maximize` |
| Keyboard Shortcuts | `copy`, `paste`, `cut`, `undo`, `redo` |
| Browser Navigation | `new tab`, `close tab`, `refresh`, `go back` |
| System Control | `volume up`, `volume down`, `mute` |
| Other Operations | `take screenshot`, `lock screen`, `open settings` |

The command vocabulary and supported phrases are configurable through `commands.json`.

## Dashboard

The Flask-based dashboard provides real-time monitoring and control of the application.

- Live webcam preview with hand landmark visualization.
- Current gesture and recognition confidence.
- Voice recognition engine and microphone status.
- FPS and processing latency monitoring.
- CPU and RAM utilization.
- Performance analytics and historical graphs.
- System activity and execution logs.
- Camera and audio diagnostics.
- System configuration.
- Administrator login and access control.
- Start and stop system controls.

### Dashboard Overview

![Dashboard Overview](assets/dashboard.png)

### Gesture Recognition

![Gesture Recognition](assets/gestures.png)

### Performance Analytics

![Performance Analytics](assets/analytics.png)

## Project Structure

```text
virtual_mouse_project/
│
├── app.py                    # Flask dashboard backend
├── virtual_mouse.py          # Core gesture recognition engine
├── voice_engine.py           # Offline voice recognition
├── controller.py             # Unified command execution
├── auth.py                   # Administrator authentication
├── commands.json             # Voice command vocabulary
├── collect_gesture_data.py    # Gesture data collection
├── train_model.py            # SVM model training
├── train_from_images.py      # Image-based training utility
├── extract_landmarks.py      # Landmark extraction
├── utils.py                  # Utility functions
├── requirements.txt          # Python dependencies
│
├── templates/
│   ├── index.html            # Dashboard interface
│   └── login.html            # Login interface
│
├── dataset/                  # Gesture datasets
├── model/                    # Trained gesture model
├── models/                   # Vosk speech recognition model
├── tests/                    # Gesture and voice logic tests
├── tools/                    # Evaluation and debugging tools
├── assets/                   # Documentation images
└── README.md
```

Some directories are created during setup or model training.

## Installation and Setup

### Prerequisites

- Python 3.11 (recommended)
- Windows 10/11
- Webcam
- Microphone
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

### 2. Create a Virtual Environment

```bash
py -3.11 -m venv .venv
```

Activate the virtual environment on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

The project uses `mediapipe==0.10.14` and its legacy Hands API. Avoid upgrading MediaPipe without checking compatibility.

### 4. Download the Vosk Model

Download the following English speech recognition model:

**vosk-model-small-en-us-0.15**

Available at: https://alphacephei.com/vosk/models

Extract the downloaded model into the `models` directory.

```text
models/
└── vosk-model-small-en-us-0.15/
    ├── am/
    ├── conf/
    ├── graph/
    └── ivector/
```

The Vosk model is required for offline voice recognition. Gesture control can operate independently.

### 5. Configure Administrator Authentication

```bash
python auth.py --set-admin
```

Follow the terminal instructions to configure your administrator credentials.

### 6. Run the Application

For local-only access, set the dashboard host in Windows Command Prompt:

```bash
set VM_HOST=127.0.0.1
python app.py
```

Open the following URL in your browser:

```text
http://127.0.0.1:5000
```

Log in using your administrator credentials and click **Start System** to activate gesture and voice recognition.

Click **Stop System** to stop the recognition engine.

## Optional: Personalized Gesture Model Training

The system can operate using rule-based gesture classification without a trained SVM model.

To train a personalized gesture classifier, collect labeled hand landmark data:

```bash
python collect_gesture_data.py
```

Collect samples for each supported gesture at different hand positions, angles and distances.

Train the SVM classifier:

```bash
python train_model.py --data_dir dataset/collected --model_out model/gesture_svm.joblib
```

The application automatically loads the trained model when available.

The bundled skeleton visualization images are not suitable for direct MediaPipe landmark extraction. Webcam-based data collection is recommended.

## Testing

Run the gesture and voice recognition logic tests:

```bash
python -m unittest tests.test_voice_engine tests.test_gesture_logic
```

List available microphone devices:

```bash
python voice_engine.py --list-devices
```

Test microphone functionality:

```bash
python voice_engine.py --test-mic
```

Evaluate voice recognition performance:

```bash
python tools/voice_eval.py --live --reps 3
```

## Performance Monitoring

The system provides real-time monitoring of the following performance indicators:

- Frames per second (FPS)
- Gesture recognition confidence
- Processing latency
- CPU and RAM utilization
- Successful and failed command execution
- Voice recognition performance

Actual performance depends on hardware specifications, lighting conditions, microphone quality and environmental noise.

## Applications

- Accessibility-oriented computer interaction.
- Touchless interfaces in healthcare and laboratories.
- Hands-free presentations and demonstrations.
- Smart environments and interactive kiosks.
- Human-computer interaction research.
- Desktop automation.

## Limitations

- Gesture recognition is affected by poor lighting and hand occlusion.
- Similar hand poses and rapid movements may cause misclassification.
- Voice recognition is restricted by the supported command vocabulary.
- Background noise can affect speech recognition accuracy.
- Processing performance depends on available system resources.
- Certain desktop operations are Windows-specific.

## Future Scope

- Improved gesture recognition under challenging lighting conditions.
- Expanded voice command vocabulary and wake-word detection.
- Noise reduction and improved voice activity detection.
- Support for dynamic and multi-hand gestures.
- Cross-platform compatibility with Linux and macOS.
- Performance optimization for low-resource devices.
- Formal usability and accessibility evaluation.

## Research Paper

**AI-Based Virtual Mouse and Voice Recognition**

The research focuses on the system-level integration of scale-normalized gesture recognition, confidence-based hybrid classification, temporal stabilization, grammar-constrained offline speech recognition and synchronized multimodal command execution.

## Authors

- Shubham Shete
- Soham Sapkal
- Swaraj Rathod

**Project Guide:** Prof. Madhuri Zawar

**Department:** Computer Science Engineering – Artificial Intelligence

**Institute:** G. H. Raisoni College of Engineering and Management, Pune

**Academic Year:** 2026–2027

## Acknowledgements

- Google MediaPipe
- OpenCV
- Vosk and Kaldi
- Scikit-learn
- Flask
- PyAutoGUI

Developed as a final-year B.Tech CSE (Artificial Intelligence) project.
