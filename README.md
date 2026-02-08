# 🌾 AgriBuddy - Smart Agricultural Assistant

AgriBuddy is an AI-powered agricultural assistance platform designed to help farmers and agricultural professionals with plant disease detection, crop price prediction, and access to the latest agricultural news. The application leverages deep learning models and data analytics to provide real-time insights and predictions.

## 📋 Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Model Details](#model-details)
- [Datasets](#datasets)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### 1. 🔍 Plant Disease Detection
Detect diseases in crops using three different methods:
- **Image Upload**: Upload plant images for instant disease detection
- **Live Camera Feed**: Real-time disease detection using webcam
- **Video Analysis**: Upload videos for frame-by-frame disease analysis

**Supported Crops:**
- **Corn (Maize)**: Detects Cercospora leaf spot, Common rust, Northern Leaf Blight, and Healthy plants
- **Tomato**: Identifies 10 different conditions including bacterial spot, early/late blight, leaf mold, and various viral infections
- **Potato**: Detects Early blight, Late blight, and Healthy plants

### 2. 💰 Crop Price Prediction
Predict future crop prices using machine learning models trained on historical data:
- Arhar (Pigeon Pea)
- Bajra (Pearl Millet)
- Barley
- Cotton
- Gram (Chickpea)
- Groundnut
- Maize
- Masoor (Red Lentil)
- Moong (Green Gram)
- Niger
- Paddy (Rice)
- Sugarcane
- Sunflower
- Wheat

### 3. 📰 Agricultural News
Stay updated with the latest news and developments in the agricultural sector, scraped from reliable sources like LiveMint.

### 4. 🌤️ Weather Integration
Access weather forecasts to help plan agricultural activities using Open-Meteo API.

## 📁 Project Structure

```
AgriBuddy-main/
├── mainapp/                      # Main application directory
│   ├── app.py                    # Primary Streamlit application
│   ├── Potatoapp.py             # Potato disease detection module
│   ├── potatoes.h5              # Potato disease model
│   ├── video_prediction.py      # Video processing module
│   ├── requirements.txt         # Dependencies
│   └── pages/                   # Additional pages
│       └── news.py              # News page
│
├── CornPrediction/              # Corn disease detection
│   ├── cornapp.py               # Corn detection script
│   ├── cornprediction.h5        # Trained CNN model
│   └── new-plant-diseases-classification.ipynb  # Training notebook
│
├── tomatopred/                  # Tomato disease detection
│   ├── tomatoapp.py             # Tomato detection script
│   ├── tomatopred1.h5           # Trained model
│   ├── plant_disease_cnn_model.h5
│   └── test_tomato/             # Test images
│
├── potatoprediction/            # Potato disease detection
│   ├── Potatoapp.py             # Potato detection script
│   └── potatoes.h5              # Trained model
│
├── pricePrediction/             # Crop price prediction module
│   ├── app.py                   # Price prediction app
│   ├── pricepred.py             # Prediction logic
│   ├── crops.py                 # Crop data handling
│   ├── location.py              # Location services
│   ├── wether.py                # Weather integration
│   ├── modeltrining.ipynb       # Model training notebook
│   └── static/                  # Historical crop price data
│       ├── Arhar.csv
│       ├── Cotton.csv
│       ├── Gram.csv
│       ├── Masoor.csv
│       ├── Moong.csv
│       ├── Sugarcane.csv
│       ├── Sunflower.csv
│       └── Wheat.csv
│
├── news/                        # News scraping module
│   ├── news.py                  # Main news script
│   ├── news1.py                 # Alternative news script
│   ├── scrp.py                  # Web scraping utilities
│   ├── img.py                   # Image handling
│   ├── output.html              # Rendered news output
│   └── output/                  # Output directory
│
├── static/                      # Static assets
│   ├── *.csv                    # Crop price datasets (14 crops)
│   └── images/                  # Image assets
│
└── requirements.txt             # Main dependencies file
```

## 🛠️ Technologies Used

### Frontend & UI
- **Streamlit**: Web application framework
- **Streamlit Option Menu**: Enhanced navigation
- **Streamlit Shadcn UI**: Modern UI components
- **Streamlit Lottie**: Animated graphics
- **Streamlit JS Eval**: JavaScript evaluation and geolocation

### Machine Learning & Deep Learning
- **TensorFlow/Keras**: Deep learning framework for CNN models
- **Scikit-learn**: Machine learning utilities and linear regression
- **PyCaret**: Automated machine learning

### Image Processing
- **OpenCV**: Computer vision and image processing
- **Pillow**: Image manipulation

### Data Processing & Visualization
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib**: Data visualization
- **Altair**: Declarative statistical visualization

### Web Scraping
- **BeautifulSoup4**: HTML parsing for news scraping
- **Requests**: HTTP library

### Utilities
- **Joblib**: Model persistence
- **Translate**: Language translation support

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Webcam (optional, for live detection)

### Step 1: Clone the Repository
```bash
git clone <repository-url>
cd AgriBuddy-main
```

### Step 2: Create Virtual Environment (Recommended)
```bash
python -m venv venv

# On Windows
venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Verify Model Files
Ensure all `.h5` model files are present:
- `CornPrediction/cornprediction.h5`
- `tomatopred/tomatopred1.h5`
- `mainapp/potatoes.h5`
- `potatoprediction/potatoes.h5`

## 🚀 Usage

### Running the Main Application
```bash
streamlit run mainapp/app.py
```

The application will open in your default web browser at `http://localhost:8501`

### Running Individual Modules

#### Plant Disease Detection (Live Camera)
```bash
# For Corn
python CornPrediction/cornapp.py

# For Tomato
python tomatopred/tomatoapp.py

# For Potato
python mainapp/Potatoapp.py
```
Press 'q' to quit the live camera feed.

#### Agricultural News
```bash
streamlit run news/news.py
```

#### Price Prediction (Standalone)
```bash
streamlit run pricePrediction/app.py
```

## 🧠 Model Details

### Disease Detection Models
All disease detection models use **Convolutional Neural Networks (CNN)** with the following characteristics:
- **Input Size**: 256x256 pixels
- **Architecture**: Deep CNN with multiple convolutional and pooling layers
- **Activation**: ReLU for hidden layers, Softmax for output
- **Preprocessing**: Normalization to [0, 1] range

#### Corn Disease Model
- **Classes**: 4 (3 diseases + healthy)
- **Model File**: `cornprediction.h5`
- **Diseases Detected**:
  - Cercospora leaf spot / Gray leaf spot
  - Common rust
  - Northern Leaf Blight
  - Healthy

#### Tomato Disease Model
- **Classes**: 10 (9 diseases + healthy)
- **Model File**: `tomatopred1.h5`
- **Diseases Detected**:
  - Bacterial spot
  - Early blight
  - Late blight
  - Leaf Mold
  - Septoria leaf spot
  - Spider mites (Two-spotted spider mite)
  - Target Spot
  - Yellow Leaf Curl Virus
  - Tomato mosaic virus
  - Healthy

#### Potato Disease Model
- **Classes**: 3 (2 diseases + healthy)
- **Model File**: `potatoes.h5`
- **Diseases Detected**:
  - Early blight
  - Late blight
  - Healthy

### Price Prediction Models
- **Algorithm**: Decision Tree Regressor (with max_depth=5)
- **Training Data**: Historical crop price data from CSV files
- **Features**: Time series data including date and price trends

## 📊 Datasets

### Plant Disease Datasets
The models are trained on standard plant disease datasets containing thousands of images for each crop type, with balanced representations of healthy and diseased plants.

### Price Prediction Datasets
Historical crop price data stored in CSV format for 14 different crops, containing:
- Date information
- Market prices
- Regional variations
- Seasonal trends

## 🔧 Configuration

### API Keys
If you're using weather services, you may need to configure API keys in the application:
- Open-Meteo API (free, no key required)
- Position Stack API (for geolocation)

### Model Paths
Update model paths in the respective Python files if you move the model files:
```python
model = load_model("path/to/your/model.h5")
```

## 🌐 Features in Detail

### Disease Detection Workflow
1. **Image Upload**: User uploads an image or starts live feed
2. **Preprocessing**: Image is resized to 256x256 and normalized
3. **Prediction**: CNN model analyzes the image
4. **Classification**: Model outputs the disease type or healthy status
5. **Results Display**: User sees the diagnosis with confidence scores

### Price Prediction Workflow
1. **Crop Selection**: User selects the crop type
2. **Data Retrieval**: Historical price data is loaded
3. **Model Training**: Decision tree model is trained on the data
4. **Prediction**: Future prices are predicted based on trends
5. **Visualization**: Results are displayed with charts and graphs

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Areas for Contribution
- Adding support for more crops and diseases
- Improving model accuracy
- Enhancing UI/UX
- Adding multilingual support
- Optimizing performance
- Writing tests

## 📝 Known Issues & Limitations

- Live camera detection requires 30 seconds for model loading
- Model paths are hardcoded and may need adjustment
- Video processing can be resource-intensive
- Price prediction is based on historical data and may not account for sudden market changes

## 🔮 Future Enhancements

- [ ] Mobile application development
- [ ] Support for more crop varieties
- [ ] Integration with IoT sensors
- [ ] Soil health analysis
- [ ] Fertilizer recommendation system
- [ ] Pest detection and management
- [ ] Multi-language support
- [ ] Offline mode for rural areas
- [ ] Community forum for farmers
- [ ] Expert consultation booking

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Authors

AgriBuddy Development Team

## 🙏 Acknowledgments

- Plant disease datasets from PlantVillage and similar agricultural databases
- Market price data from government agricultural departments
- Open-source community for various libraries and tools
- Farmers and agricultural experts for domain knowledge

## 📞 Support

For support, please:
- Open an issue in the GitHub repository
- Contact the development team
- Check the documentation

## ⚠️ Disclaimer

This application is designed to assist farmers and agricultural professionals. The predictions and diagnoses should be verified by agricultural experts before taking major decisions. The developers are not responsible for any agricultural or financial losses based on the application's predictions.

---

**Made with ❤️ for Farmers and Agriculture**

*Last Updated: February 2026*
