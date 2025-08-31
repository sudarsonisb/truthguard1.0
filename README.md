# TruthGuard 1.0 🛡️

**Author:** AceDefenders, Winner of ISB CyberPeace Hackathon 2024

🏆 **This is the winning solution of ISB CyberPeace Hackathon 2024** 🏆

![Project Status](https://img.shields.io/badge/Status-Active-brightgreen) ![License](https://img.shields.io/badge/License-GPL%20v3-blue) ![Python](https://img.shields.io/badge/Python-3.10+-yellow)

![TruthGuard Overview](images/truthguard1.0/Slide1.jpeg)

## 🚀 Overview

TruthGuard 1.0 is a revolutionary AI-powered system that combines multiple detection models with blockchain technology to combat misinformation. Our comprehensive solution analyzes text, images, and videos to detect deepfakes, verify authenticity, and provide immutable verification records.

![System Architecture](images/truthguard1.0/Slide3.jpeg)

### 🎯 Key Features

- **Multi-Modal AI Detection**: Advanced deepfake detection for images and videos
- **Text Fact-Checking**: Comprehensive analysis using multiple AI models
- **Blockchain Verification**: Immutable logging and consensus-based validation
- **Browser Integration**: Chrome extension for real-time verification
- **Real-Time Processing**: Fast API-based architecture

![Key Features Demo](images/truthguard1.0/Slide6.jpeg)

### 📋 What is this repository for?

**TruthGuard**: A comprehensive misinformation detection and verification platform that integrates:
- Advanced AI models for content analysis
- Blockchain-based verification network
- Real-time processing capabilities
- Multi-format content support (text, images, videos)

![Technology Stack](images/truthguard1.0/Slide8.jpeg)

## 🛠️ Quick Setup

### Prerequisites
- Python 3.10 or higher
- pip package manager
- Internet connection for API services

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd truthguard1.0
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Configure API keys**
Set up your `config.py` file with the following API keys:

```python
# config.py
gemini_api_key = "<your api key here>"
pinecone_api_key = "<your api key here>"
google_api_key = "<your api key here>"
fact_check_api_key = "<your api key here>"
openai_api_key = "<your api key here>"
openai_organization = "<your api key here>"
serpapi_api_key = "<your api key here>"
```

4. **Start the services**

```bash
# Terminal 1: Start cache server
python cache_server.py

# Terminal 2: Start AI server
python ai_server.py

# Terminal 3 (Optional): Start blockchain GUI
streamlit run blockchain_agent/screens/GUI.py
```

## 🔗 API Usage

### Fact-Check Endpoint
```bash
curl -X POST "http://localhost:8000/fact-check" \
     -H "Content-Type: application/json" \
     -d '{
       "url": "https://example.com/article",
       "image": true,
       "video": true
     }'
```

![API Demo](images/truthguard1.0/Slide14.jpeg)

## 🌐 Browser Extension

1. Open Chrome and navigate to `chrome://extensions/`
2. Enable "Developer mode"
3. Click "Load unpacked" and select the `chrome_extension` folder
4. The TruthGuard extension will appear in your toolbar

![Chrome Extension Demo](images/truthguard1.0/Slide16.jpeg)

## 📚 Documentation

For comprehensive documentation, API details, and advanced usage, see [DOCUMENTATION.md](DOCUMENTATION.md).

## 🏗️ System Architecture

```
TruthGuard 1.0
├── AI Processing Engine
│   ├── Text Analysis Models
│   ├── Image Deepfake Detection
│   ├── Video Analysis
│   └── Ensemble Decision Making
├── Blockchain Network
│   ├── P2P Communication
│   ├── Consensus Mechanism
│   └── Reputation System
├── API Services
│   ├── FastAPI Server
│   ├── Cache Server
│   └── External APIs
└── User Interfaces
    ├── Chrome Extension
    ├── Streamlit GUI
    └── QR Generation
```

![Blockchain Architecture](images/truthguard1.0/Slide11.jpeg)

## ⚠️ Important Notes

- **PyTube Issues**: The `pytube` module has known compatibility issues. Temporary fixes are implemented, but functionality may vary. Check the [pytube GitHub page](https://github.com/pytube/pytube) for updates.
- **API Dependencies**: Ensure stable internet connection for external API services
- **Resource Requirements**: AI model processing requires adequate system resources

## 🤝 Contributing

We welcome contributions! Please see our contributing guidelines and feel free to submit issues or pull requests.

## 📄 License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## 🏆 Recognition

**🥇 Winner - ISB CyberPeace Hackathon 2024**

This project was recognized as the winning solution of the ISB CyberPeace Hackathon 2024.

![Hackathon Recognition](images/truthguard1.0/Slide21.jpeg)

Built by **AceDefenders** - Securing digital truth through innovative AI and blockchain technology.

---

*For detailed technical documentation, API references, and advanced configuration options, please refer to [DOCUMENTATION.md](DOCUMENTATION.md).*
