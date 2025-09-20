# VisionAI - Real-time Object Detection with AI Enhancement

A powerful real-time computer vision application that uses TensorFlow.js and COCO-SSD model for object detection, enhanced with AI-powered validation, tracking, and DeepSeek analysis.

## 🚀 Features

### Core Detection
- **Real-time Object Detection**: Detects up to 80 different object classes using COCO-SSD model
- **Multi-Object Support**: Simultaneously detects and tracks multiple objects
- **Live Video Processing**: Processes camera feed in real-time with customizable confidence thresholds
- **Object Tracking**: Tracks object movement and maintains object identity across frames

### AI Enhancement
- **AI-Powered Validation**: Smart filtering and confidence scoring based on object context
- **DeepSeek Integration**: Advanced scene analysis using DeepSeek AI model
- **Confidence Threshold Control**: Adjustable detection sensitivity (10% - 90%)
- **Object Relationship Analysis**: Understands interactions between detected objects

### Visual Interface
- **Modern UI**: Beautiful, responsive interface with glassmorphism design
- **Color-Coded Categories**: Different colors for different object types
- **Real-time Statistics**: FPS counter, detection counts, and tracking accuracy
- **Interactive Controls**: Toggle AI features and adjust settings in real-time

### Advanced Features
- **Object Categorization**: Groups objects by type (person, vehicle, electronic, kitchen, animal, other)
- **Movement Detection**: Tracks object movement and calculates movement statistics
- **Detection History**: Maintains history of recent detections with timestamps
- **Voice Announcements**: Optional audio feedback for detected objects
- **Image Capture**: Save current detection frame as PNG image

## 🛠️ Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Computer Vision**: TensorFlow.js, COCO-SSD model
- **AI Integration**: DeepSeek API for advanced analysis
- **Camera**: WebRTC getUserMedia API
- **Styling**: Custom CSS with CSS Grid and Flexbox

## 📋 Prerequisites

- Modern web browser with WebRTC support
- Camera access permissions
- Internet connection (for DeepSeek API)
- JavaScript enabled

## 🚀 Quick Start

1. **Open the Application**
   ```bash
   # Simply open Index.html in your web browser
   open Index.html
   ```

2. **Grant Camera Permission**
   - Click "Allow Camera Access" when prompted
   - Ensure your camera is not being used by other applications

3. **Start Detection**
   - Click "Start Detection" to begin real-time object detection
   - Adjust AI settings using the control panel
   - Use "Capture Image" to save current detection frame

## 🎛️ Controls

### Basic Controls
- **Start Detection**: Begin real-time object detection
- **Stop Detection**: Pause detection and clear canvas
- **Capture Image**: Save current frame with detection overlays

### AI Controls
- **Enable AI Assistance**: Toggle AI-powered validation and enhancement
- **Enable DeepSeek Analysis**: Toggle advanced AI scene analysis
- **Confidence Threshold**: Adjust detection sensitivity (10% - 90%)

## 🎨 Object Categories

The application recognizes and categorizes objects into the following groups:

### People
- person

### Vehicles
- bicycle, car, motorcycle, airplane, bus, train, truck, boat

### Electronics
- tv, laptop, mouse, remote, keyboard, cellphone

### Kitchen Items
- microwave, oven, toaster, refrigerator, bottle, wineglass, cup, fork, knife, spoon, bowl

### Animals
- bird, cat, dog, horse, sheep, cow, elephant, bear, zebra, giraffe

### Other Objects
- All other detected objects not in the above categories

## 🔧 Configuration

### AI Settings
```javascript
// Confidence threshold (0.1 - 0.9)
aiConfidenceThreshold = 0.3; // 30%

// Analysis interval (milliseconds)
ANALYSIS_INTERVAL = 5000; // 5 seconds

// Tracking timeout (milliseconds)
trackingTimeout = 2000; // 2 seconds
```

### Detection Parameters
```javascript
// Movement threshold (pixels)
movementThreshold = 30;

// Overlap threshold for duplicate detection
overlapThreshold = 0.3; // 30%
```

## 📊 Statistics

The application provides real-time statistics:

- **Detection Speed**: Frames per second (FPS)
- **Objects Tracked**: Total number of objects currently being tracked
- **AI Enhanced**: Number of detections enhanced by AI
- **AI Filtered**: Number of detections filtered out by AI
- **Tracking Accuracy**: Percentage of successful object tracking
- **Movement Count**: Number of detected movements

## 🤖 AI Features

### Smart Validation
- **Size Validation**: Filters objects that are too small or too large
- **Aspect Ratio Validation**: Validates object proportions based on class
- **Historical Consistency**: Boosts confidence for consistently detected objects
- **Edge Detection**: Reduces confidence for objects near frame edges

### DeepSeek Analysis
- **Scene Description**: AI describes what's happening in the scene
- **Object Relationships**: Analyzes interactions between objects
- **Activity Detection**: Identifies potential activities or behaviors
- **Anomaly Detection**: Highlights unusual patterns or objects
- **Improvement Suggestions**: Provides recommendations for better detection

## 🎯 Use Cases

- **Security Monitoring**: Real-time surveillance with object tracking
- **Retail Analytics**: Customer behavior and product interaction analysis
- **Smart Home**: Automated object detection for home automation
- **Educational**: Computer vision learning and experimentation
- **Accessibility**: Visual assistance for visually impaired users
- **Research**: Computer vision algorithm testing and validation

## 🔒 Privacy & Security

- **Local Processing**: All video processing happens locally in your browser
- **No Data Storage**: No video or image data is stored or transmitted
- **Camera Access**: Only requires camera permission, no other device access
- **API Usage**: DeepSeek API is used only for scene analysis (optional)

## 🐛 Troubleshooting

### Common Issues

**Camera Not Working**
- Ensure camera permissions are granted
- Check if camera is being used by another application
- Try refreshing the page and granting permission again

**Low Detection Accuracy**
- Increase confidence threshold
- Ensure good lighting conditions
- Keep objects clearly visible and not too far from camera

**AI Analysis Not Working**
- Check internet connection
- Verify DeepSeek API key is valid
- Ensure "Enable DeepSeek Analysis" is checked

**Performance Issues**
- Reduce detection frequency by increasing detection interval
- Close other applications using camera
- Use a device with better processing power

## 📈 Performance Tips

1. **Optimize Detection Frequency**: Adjust detection interval based on your needs
2. **Use Appropriate Confidence Threshold**: Higher thresholds reduce false positives
3. **Enable AI Filtering**: Reduces noise and improves accuracy
4. **Monitor FPS**: Keep FPS above 10 for smooth operation
5. **Good Lighting**: Ensure adequate lighting for better detection

## 🔮 Future Enhancements

- [ ] Custom object training
- [ ] Multi-camera support
- [ ] Object counting and analytics
- [ ] Export detection data
- [ ] Mobile app version
- [ ] Cloud storage integration
- [ ] Advanced tracking algorithms
- [ ] Real-time alerts and notifications

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

For support, please open an issue in the repository or contact the development team.

---

**VisionAI** - Bringing AI-powered computer vision to your browser! 🚀
