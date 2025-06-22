# 📹 Camera Movement Detection - User Guide

**Complete Guide to Using the Camera Movement Detection System**

---

## 🎯 Table of Contents

1. [Overview](#overview)
2. [Quick Start](#quick-start)
3. [Installation](#installation)
4. [Web Application Usage](#web-application-usage)
5. [Programmatic Usage](#programmatic-usage)
6. [Features & Capabilities](#features--capabilities)
7. [Input Requirements](#input-requirements)
8. [Understanding Results](#understanding-results)
9. [Troubleshooting](#troubleshooting)
10. [Advanced Configuration](#advanced-configuration)
11. [API Reference](#api-reference)
12. [Examples](#examples)

---

## 📋 Overview

The Camera Movement Detection system is an advanced computer vision application that analyzes video sequences or image sequences to detect significant camera movements. It distinguishes between camera movement (global motion) and object movement (local motion) within the scene.

### Key Features
- **Multi-method Detection**: Combines frame differencing and feature matching
- **Movement Classification**: Categorizes movement as translation, rotation, scale, or perspective
- **Interactive Web Interface**: User-friendly Streamlit app
- **Comprehensive Visualizations**: Timeline charts and movement analysis
- **Multiple Input Formats**: Video files and image sequences

---

## 🚀 Quick Start

### Option 1: Use the Web Application (Recommended)
1. Visit the deployed application: [Your App URL]
2. Upload a video file or image sequence
3. Adjust detection settings if needed
4. Click "Detect Camera Movement"
5. View results in the Results tab

### Option 2: Run Locally
```bash
# Clone the repository
git clone https://github.com/bilgeswe/ATP2025.git
cd ATP2025/camera-movement-detection

# Install dependencies
pip install -r requirements.txt

# Run the application
streamlit run app.py
```

---

## 💻 Installation

### Prerequisites
- Python 3.8 or higher
- 4GB RAM minimum (8GB recommended)
- Internet connection for dependency installation

### Step-by-Step Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/bilgeswe/ATP2025.git
cd ATP2025/camera-movement-detection
```

#### 2. Create Virtual Environment (Recommended)
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

#### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

#### 4. Verify Installation
```bash
# Run tests to verify everything works
python test_movement_detector.py
```

---

## 🌐 Web Application Usage

### Getting Started

1. **Launch the Application**
   - Open your browser and navigate to the app URL
   - Or run locally: `streamlit run app.py`

2. **Navigate the Interface**
   - **Upload & Analyze Tab**: Upload and process your content
   - **Results Tab**: View detailed analysis and visualizations
   - **About Tab**: Learn about the application and algorithms

### Uploading Content

#### Video Files
- **Supported Formats**: MP4, AVI, MOV, MKV
- **Size Limit**: Up to 200MB (recommended)
- **Frame Rate**: Any standard frame rate
- **Resolution**: Any resolution (higher resolution = more accurate detection)

**Steps:**
1. Select "📹 Video File" option
2. Click "Browse files" or drag and drop
3. Wait for frame extraction
4. Review sample frames
5. Click "🔍 Detect Camera Movement"

#### Image Sequences
- **Format**: ZIP file containing images
- **Supported Image Types**: PNG, JPG, JPEG, BMP, TIFF
- **Naming**: Images will be processed in alphabetical order
- **Quantity**: 10-100 images recommended

**Steps:**
1. Select "🖼️ Image Sequence (ZIP)" option
2. Create a ZIP file with your images
3. Upload the ZIP file
4. Wait for image extraction
5. Click "🔍 Detect Camera Movement"

### Configuration Settings

#### Frame Difference Threshold (0.01 - 0.2)
- **Purpose**: Sensitivity for pixel-level change detection
- **Lower values (0.01-0.05)**: More sensitive, detects subtle changes
- **Higher values (0.1-0.2)**: Less sensitive, only detects significant changes
- **Default**: 0.05 (balanced sensitivity)

#### Feature Matching Threshold (0.1 - 0.8)
- **Purpose**: Confidence threshold for feature-based detection
- **Lower values (0.1-0.3)**: More sensitive, detects smaller movements
- **Higher values (0.5-0.8)**: Less sensitive, only detects large movements
- **Default**: 0.3 (balanced detection)

#### Minimum Feature Matches (5 - 50)
- **Purpose**: Minimum number of feature matches required for reliable detection
- **Lower values (5-15)**: Works with fewer features, may be less accurate
- **Higher values (20-50)**: Requires more features, more accurate but may miss movements
- **Default**: 10 (good balance)

### Understanding Results

#### Movement Timeline
- **Blue Line**: Confidence score over time
- **Red Diamonds**: Frames where movement was detected
- **X-axis**: Frame index
- **Y-axis**: Confidence score (0-1)

#### Movement Type Distribution
- **Pie Chart**: Shows types of detected movements
- **Translation**: Camera pan/tilt
- **Rotation**: Camera rotation
- **Scale**: Zoom in/out
- **Perspective**: Other geometric changes

#### Frame Analysis
- **Movement Frames**: Detailed view of frames with detected movement
- **Movement Type**: Classification of the detected movement
- **Confidence**: Reliability score of the detection
- **Translation**: X,Y movement in pixels
- **Rotation**: Angle of rotation in degrees
- **Scale**: Scale factor (1.0 = no change)

---

## 🔧 Programmatic Usage

### Basic Usage

```python
from movement_detector import MovementDetector
import cv2

# Initialize detector
detector = MovementDetector(
    diff_threshold=0.05,
    feature_threshold=0.3,
    min_match_count=10
)

# Load images
images = []
for i in range(10):
    img = cv2.imread(f"frame_{i:03d}.jpg")
    images.append(img)

# Detect movement
results = detector.detect_movement_sequence(images)

# Get frames with movement
movement_frames = detector.get_movement_frames(results)
print(f"Movement detected in frames: {movement_frames}")

# Analyze individual results
for result in results:
    if result.movement_detected:
        print(f"Frame {result.frame_index}: {result.movement_type.value}")
        print(f"  Confidence: {result.confidence:.3f}")
        print(f"  Translation: {result.translation}")
        print(f"  Rotation: {result.rotation_angle:.1f}°")
        print(f"  Scale: {result.scale_factor:.3f}")
```

### Advanced Usage

```python
# Custom configuration for specific use case
detector = MovementDetector(
    diff_threshold=0.02,      # Very sensitive
    feature_threshold=0.2,    # Lower threshold
    min_match_count=5,        # Fewer matches required
    homography_threshold=3.0  # Stricter homography
)

# Process video file
import cv2

def extract_frames(video_path, max_frames=100):
    frames = []
    cap = cv2.VideoCapture(video_path)
    
    frame_count = 0
    while cap.isOpened() and len(frames) < max_frames:
        ret, frame = cap.read()
        if not ret:
            break
        
        if frame_count % 2 == 0:  # Sample every 2nd frame
            frames.append(frame)
        frame_count += 1
    
    cap.release()
    return frames

# Analyze video
video_frames = extract_frames("your_video.mp4")
results = detector.detect_movement_sequence(video_frames)
```

---

## 🎯 Features & Capabilities

### Detection Methods

#### 1. Frame Differencing
- **How it works**: Compares consecutive frames pixel-by-pixel
- **Strengths**: Fast, detects any change
- **Limitations**: Sensitive to lighting changes, object movement
- **Best for**: Quick initial screening

#### 2. Feature Matching (ORB)
- **How it works**: Finds and matches keypoints between frames
- **Strengths**: Robust to lighting changes, distinguishes camera vs object movement
- **Limitations**: Requires sufficient texture/features
- **Best for**: Accurate movement classification

#### 3. Homography Analysis
- **How it works**: Estimates transformation matrix between frames
- **Strengths**: Provides detailed movement parameters
- **Limitations**: Requires good feature matches
- **Best for**: Quantifying movement magnitude and type

### Movement Classification

#### Translation
- **Description**: Camera pan/tilt movement
- **Detection**: Translation magnitude > 20 pixels
- **Use cases**: Security camera monitoring, video stabilization

#### Rotation
- **Description**: Camera rotation around optical axis
- **Detection**: Rotation angle > 5 degrees
- **Use cases**: Camera mount stability, handheld camera analysis

#### Scale
- **Description**: Zoom in/out movement
- **Detection**: Scale factor > 1.2 or < 0.8
- **Use cases**: Zoom detection, perspective analysis

#### Perspective
- **Description**: Other geometric transformations
- **Detection**: Complex homography changes
- **Use cases**: Advanced camera movement analysis

---

## 📁 Input Requirements

### Video Files
- **Format**: MP4, AVI, MOV, MKV
- **Codec**: H.264, H.265, MPEG-4
- **Size**: Up to 200MB (larger files may take longer)
- **Duration**: 1-60 minutes (longer videos will be sampled)
- **Frame Rate**: Any standard rate (24, 30, 60 fps)
- **Resolution**: Any resolution (higher = more accurate)

### Image Sequences
- **Format**: PNG, JPG, JPEG, BMP, TIFF
- **Quantity**: 10-100 images (more = better accuracy)
- **Naming**: Alphanumeric order (e.g., frame_001.jpg, frame_002.jpg)
- **Size**: Consistent dimensions recommended
- **Quality**: Higher quality = better feature detection

### Content Requirements
- **Texture**: Sufficient visual features for detection
- **Lighting**: Consistent lighting (avoid rapid changes)
- **Movement**: Clear camera movement (not just object movement)
- **Stability**: Avoid excessive motion blur

---

## 📊 Understanding Results

### Confidence Scores
- **0.0-0.3**: Low confidence, movement may be false positive
- **0.3-0.7**: Medium confidence, likely real movement
- **0.7-1.0**: High confidence, definite camera movement

### Movement Parameters

#### Translation (X, Y)
- **Units**: Pixels
- **X**: Horizontal movement (positive = right, negative = left)
- **Y**: Vertical movement (positive = down, negative = up)
- **Magnitude**: sqrt(X² + Y²)

#### Rotation Angle
- **Units**: Degrees
- **Positive**: Clockwise rotation
- **Negative**: Counter-clockwise rotation
- **Range**: -180° to +180°

#### Scale Factor
- **1.0**: No change in size
- **>1.0**: Zoom in (objects appear larger)
- **<1.0**: Zoom out (objects appear smaller)

### Interpreting Results

#### High Movement Activity
- Many red diamonds on timeline
- High confidence scores
- Multiple movement types detected
- **Interpretation**: Significant camera movement detected

#### Low Movement Activity
- Few red diamonds on timeline
- Low confidence scores
- Mostly "none" movement type
- **Interpretation**: Camera is relatively stable

#### Mixed Results
- Some movement detected
- Varying confidence scores
- Different movement types
- **Interpretation**: Occasional camera movement

---

## 🔧 Troubleshooting

### Common Issues

#### "No significant camera movement detected"
**Possible Causes:**
- Camera is actually stable
- Movement is too subtle for current thresholds
- Insufficient features in images
- Object movement mistaken for camera movement

**Solutions:**
- Lower the Frame Difference Threshold
- Lower the Feature Matching Threshold
- Use images with more texture/features
- Check if movement is actually camera movement

#### "Could not extract frames from video"
**Possible Causes:**
- Unsupported video format
- Corrupted video file
- Video codec not supported

**Solutions:**
- Convert video to MP4 format
- Try a different video file
- Check video file integrity

#### "Could not load images from ZIP file"
**Possible Causes:**
- Unsupported image format
- Corrupted ZIP file
- No images in ZIP file

**Solutions:**
- Use supported image formats (PNG, JPG, etc.)
- Recreate ZIP file
- Ensure ZIP contains images

#### "Low confidence scores"
**Possible Causes:**
- Poor image quality
- Insufficient lighting
- Lack of visual features
- Movement too subtle

**Solutions:**
- Use higher quality images
- Improve lighting conditions
- Choose scenes with more texture
- Lower detection thresholds

### Performance Issues

#### Slow Processing
**Causes:**
- Large video files
- High resolution images
- Many frames to process

**Solutions:**
- Use smaller video files
- Reduce image resolution
- Limit number of frames processed
- Use faster hardware

#### Memory Issues
**Causes:**
- Very large video files
- High resolution images
- Limited system memory

**Solutions:**
- Process smaller chunks
- Reduce image resolution
- Close other applications
- Use cloud deployment

---

## ⚙️ Advanced Configuration

### Custom Detection Parameters

```python
# Very sensitive detection
detector = MovementDetector(
    diff_threshold=0.01,      # Very low threshold
    feature_threshold=0.1,    # Low feature threshold
    min_match_count=5,        # Few matches required
    homography_threshold=2.0  # Strict homography
)

# Conservative detection
detector = MovementDetector(
    diff_threshold=0.1,       # High threshold
    feature_threshold=0.5,    # High feature threshold
    min_match_count=20,       # Many matches required
    homography_threshold=10.0 # Lenient homography
)
```

### Batch Processing

```python
import os
from pathlib import Path

def process_directory(directory_path):
    detector = MovementDetector()
    results = {}
    
    for video_file in Path(directory_path).glob("*.mp4"):
        frames = extract_frames(str(video_file))
        results[video_file.name] = detector.detect_movement_sequence(frames)
    
    return results
```

### Custom Visualization

```python
import matplotlib.pyplot as plt

def plot_movement_timeline(results):
    frame_indices = [r.frame_index for r in results]
    confidences = [r.confidence for r in results]
    
    plt.figure(figsize=(12, 6))
    plt.plot(frame_indices, confidences, 'b-', label='Confidence')
    
    movement_frames = [r.frame_index for r in results if r.movement_detected]
    movement_confidences = [r.confidence for r in results if r.movement_detected]
    
    plt.scatter(movement_frames, movement_confidences, 
               color='red', s=50, label='Movement Detected')
    
    plt.xlabel('Frame Index')
    plt.ylabel('Confidence Score')
    plt.title('Camera Movement Detection Timeline')
    plt.legend()
    plt.grid(True)
    plt.show()
```

---

## 📚 API Reference

### MovementDetector Class

#### Constructor
```python
MovementDetector(
    diff_threshold: float = 0.05,
    feature_threshold: float = 0.3,
    min_match_count: int = 10,
    homography_threshold: float = 5.0
)
```

#### Methods

##### `detect_movement_sequence(images: List[np.ndarray]) -> List[MovementResult]`
Detects movement in a sequence of images.

**Parameters:**
- `images`: List of images as numpy arrays

**Returns:**
- List of MovementResult objects

##### `get_movement_frames(results: List[MovementResult]) -> List[int]`
Extracts frame indices where movement was detected.

**Parameters:**
- `results`: List of MovementResult objects

**Returns:**
- List of frame indices

### MovementResult Class

#### Attributes
- `frame_index: int`: Index of the frame
- `movement_detected: bool`: Whether movement was detected
- `movement_type: MovementType`: Type of movement
- `confidence: float`: Confidence score (0-1)
- `translation: Tuple[float, float]`: Translation in pixels (X, Y)
- `rotation_angle: float`: Rotation angle in degrees
- `scale_factor: float`: Scale factor

### MovementType Enum

#### Values
- `NONE`: No movement detected
- `TRANSLATION`: Translation movement
- `ROTATION`: Rotation movement
- `SCALE`: Scale/zoom movement
- `PERSPECTIVE`: Perspective change

---

## 💡 Examples

### Example 1: Security Camera Monitoring

```python
# Monitor security camera for tampering
detector = MovementDetector(diff_threshold=0.02, feature_threshold=0.2)

# Process security footage
frames = extract_frames("security_camera.mp4")
results = detector.detect_movement_sequence(frames)

# Check for suspicious movement
suspicious_frames = []
for result in results:
    if result.movement_detected and result.confidence > 0.7:
        suspicious_frames.append(result.frame_index)

print(f"Suspicious camera movement detected in frames: {suspicious_frames}")
```

### Example 2: Video Stabilization Analysis

```python
# Analyze video for stabilization needs
detector = MovementDetector()

frames = extract_frames("handheld_video.mp4")
results = detector.detect_movement_sequence(frames)

# Count different types of movement
movement_counts = {}
for result in results:
    if result.movement_detected:
        movement_type = result.movement_type.value
        movement_counts[movement_type] = movement_counts.get(movement_type, 0) + 1

print("Movement analysis:")
for movement_type, count in movement_counts.items():
    print(f"  {movement_type}: {count} frames")
```

### Example 3: Camera Mount Testing

```python
# Test camera mount stability
detector = MovementDetector(
    diff_threshold=0.01,  # Very sensitive
    feature_threshold=0.1,
    min_match_count=5
)

# Process test footage
frames = extract_frames("mount_test.mp4")
results = detector.detect_movement_sequence(frames)

# Calculate stability metrics
total_frames = len(results)
movement_frames = len([r for r in results if r.movement_detected])
stability_percentage = (total_frames - movement_frames) / total_frames * 100

print(f"Camera mount stability: {stability_percentage:.1f}%")
```

---

## 📞 Support

### Getting Help
- **Documentation**: Check this user guide first
- **Issues**: Report bugs on GitHub
- **Questions**: Open a discussion on GitHub, or reach out to me on my mail: bilge.swe

### Contributing
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Happy detecting! 🎯** 