# 🚑 Smart Ambulance Pre-Arrival System

## Overview

The Smart Ambulance Pre-Arrival System bridges the communication gap between ambulances and emergency departments by streaming live telemetry and voice data directly into the hospital's ER system. Using AI and real-time data processing, it provides actionable insights before the patient arrives.

## 🎯 Problem Statement

When an ambulance is en route to a hospital:
- ER teams often have **zero context** until patient arrival
- Vital signs recorded in ambulances are **lost or verbally recited**
- Critical information **errors and delays** can occur
- Preparation time is **wasted** while waiting for patient arrival

## 💡 Solution

A real-time streaming system that:
1. **Streams live telemetry** from ambulance monitors (Heart Rate, SpO2, Blood Pressure)
2. **Processes EMT voice notes** with automatic PII redaction for HIPAA compliance
3. **Generates AI-powered recommendations** using RAG against hospital protocols
4. **Provides critical alerts** when vitals drop below dangerous thresholds
5. **Displays real-time dashboard** for ER teams to prepare before patient arrival

## 🏗️ Architecture

### Data Streams

#### Stream 1: Telemetry (High-Frequency)
- **Heart Rate** (bpm)
- **SpO2** (oxygen saturation %)
- **Blood Pressure** (systolic/diastolic mmHg)
- Updates every **2 seconds**

#### Stream 2: Voice/Text (EMT Notes)
- Transcribed voice notes from EMTs
- Patient condition descriptions
- Medical history and interventions
- Updates every **15 seconds**

### Core Components

```
├── simulators/
│   ├── telemetry_simulator.py     # Simulates ambulance vital signs
│   └── emt_voice_simulator.py     # Simulates EMT voice notes
├── pipeline/
│   └── ambulance_pipeline.py      # Pathway data processing pipeline
├── utils/
│   └── pii_redactor.py            # HIPAA-compliant PII redaction
├── data/
│   └── hospital_protocols.txt     # ER protocols for RAG
├── dashboard/
│   └── er_dashboard.py            # Real-time ER dashboard (Streamlit)
└── requirements.txt               # Dependencies
```

## 🔧 Technology Stack

- **Pathway Framework**: Real-time data streaming and processing
- **Pathway LLM xPack**: RAG (Retrieval-Augmented Generation) and AI analysis
- **OpenAI GPT-4**: LLM for protocol analysis and recommendations
- **Aparavi**: Advanced PII detection and redaction (HIPAA compliance)
- **Streamlit**: Interactive ER dashboard
- **Plotly**: Real-time vital signs visualization

## 🚀 Setup Instructions

### Prerequisites

- Python 3.8+
- OpenAI API key
- pip package manager

### Installation

1. **Clone or navigate to the project directory:**
```bash
cd "Hackathon Project"
```

2. **Create a virtual environment (recommended):**
```bash
python -m venv venv
source venv/bin/activate  # On macOS/Linux
# or
venv\Scripts\activate  # On Windows
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Set up environment variables:**
```bash
cp .env.example .env
```

Edit `.env` and add your OpenAI API key:
```
OPENAI_API_KEY=your_actual_openai_api_key_here
```

5. **Download Presidio models (first time only):**
```bash
python -m spacy download en_core_web_lg
```

## 🎮 Running the System

### Option 1: Full ER Dashboard (Recommended)

Launch the complete real-time dashboard:

```bash
streamlit run dashboard/er_dashboard.py
```

This will open a web browser with:
- Real-time vital signs monitoring
- Critical alerts and warnings
- HIPAA-compliant EMT voice notes
- AI-generated preparation recommendations
- Auto-refreshing every 2 seconds

### Option 2: Test Individual Components

**Test Telemetry Simulator:**
```bash
python simulators/telemetry_simulator.py
```

**Test EMT Voice Simulator:**
```bash
python simulators/emt_voice_simulator.py
```

**Test PII Redaction:**
```bash
python utils/pii_redactor.py
```

## 📊 Key Features

### 1. Critical Vitals Alerting

The system continuously monitors vital signs and triggers alerts based on critical thresholds:

**CODE BLUE PREP** (Critical):
- Heart Rate: <40 bpm or >150 bpm
- SpO2: <85%
- Blood Pressure: Systolic <70 mmHg

**WARNING**:
- Heart Rate: <50 bpm or >120 bpm
- SpO2: <90%
- Blood Pressure: Systolic <90 mmHg

### 2. RAG-Based Protocol Analysis

The AI analyzes EMT notes against hospital protocols to provide:
- Suspected diagnosis
- Critical preparation steps
- Specific protocol recommendations
- Time-sensitive actions

### 3. Aparavi-Powered HIPAA-Compliant PII Redaction

**Integration with Aparavi data intelligence platform for automatic PII detection and redaction:**
- Patient names → `[PATIENT]`
- SSN → `[SSN-REDACTED]`
- Phone numbers → `[PHONE]`
- Email addresses → `[EMAIL]`
- Addresses → `[LOCATION]`
- **PII Risk Analysis**: Automatic assessment of risk level (LOW/MEDIUM/HIGH)
- **Real-time Compliance Monitoring**: Ensures HIPAA compliance throughout data transmission

### 4. Real-Time Dashboard

Visual interface showing:
- Live vital signs graphs
- Current patient metrics
- Active alerts and warnings
- Redacted EMT voice notes
- AI recommendations
- ETA countdown

## 🎬 Demo Scenarios

### Scenario 1: Myocardial Infarction (MI) Patient

Simulates a heart attack patient with:
- Severe chest pain
- Tachycardia (elevated heart rate)
- Hypotension (low blood pressure)
- Low oxygen saturation

**Expected System Response:**
- CODE BLUE PREP alert
- Recommendation to activate Catheter Lab
- Cardiology team notification
- Prepare for emergent PCI

### Scenario 2: Deteriorating Patient

Patient condition worsens during transport:
- Initial critical state
- Progressive deterioration after 30 seconds
- Escalating alerts

## 🔐 HIPAA Compliance with Aparavi

The system ensures patient privacy through **Aparavi's data intelligence platform**:

1. **Automatic PII Detection**: Uses Aparavi to identify sensitive data with high accuracy
2. **Real-Time Redaction**: All voice notes are redacted before display
3. **Risk Level Analysis**: Automatic assessment of PII exposure risk (LOW/MEDIUM/HIGH)
4. **Entity Type Tracking**: Detailed tracking of what types of PII were detected and redacted
5. **No Data Storage**: Demo runs in-memory only
6. **Audit Trail Ready**: All redactions and risk assessments can be logged
7. **HIPAA Compliance Verification**: Automatic verification that redacted text meets HIPAA standards

## 🏥 Hospital Integration

In production, this system would integrate with:

- **Ambulance Systems**: Direct telemetry feeds from monitors
- **EMT Communication**: Real-time voice-to-text transcription
- **Hospital EHR**: Seamless data transfer upon arrival
- **ER Scheduling**: Automatic bed assignment and team notification

## 📈 Performance Metrics

- **Telemetry Latency**: <2 seconds from ambulance to ER display
- **Voice Note Processing**: <5 seconds including PII redaction
- **AI Analysis Time**: <10 seconds for protocol recommendations
- **Dashboard Refresh Rate**: 2 seconds

## 🧪 Testing

The system includes built-in simulators for testing:

1. **Telemetry Simulator**: Generates realistic vital signs based on patient condition
2. **Voice Note Simulator**: Pre-scripted EMT notes for different scenarios
3. **PII Redactor**: Validates HIPAA compliance with test cases

## 🔮 Future Enhancements

- **Multi-Ambulance Support**: Track multiple incoming ambulances
- **Historical Analytics**: Pattern recognition for better predictions
- **Mobile App**: Paramedic interface for direct input
- **Integration APIs**: Connect to existing hospital systems
- **Advanced ML Models**: Predictive deterioration alerts
- **Video Streaming**: Live video from ambulance to ER

## 📚 Technical Details

### Pathway Integration

The system uses Pathway framework for:
- **Streaming Tables**: Real-time data ingestion
- **Transformations**: Data processing and joining
- **LLM xPack**: RAG implementation with vector stores
- **Real-time Computations**: Continuous vital sign analysis

### AI/RAG Implementation

- **Embeddings**: OpenAI text-embedding-3-small
- **LLM**: GPT-4 for intelligent analysis
- **Protocol Documents**: Vectorized hospital protocols
- **Context Window**: Combines vitals + voice notes for comprehensive analysis

## 🤝 Contributing

This is a hackathon project demonstrating:
- Real-time streaming data processing
- AI/LLM integration in healthcare
- HIPAA-compliant data handling
- Emergency medicine workflow optimization

## 📄 License

This project is created for hackathon demonstration purposes.

## 🙏 Acknowledgments

- **Pathway Framework**: For powerful stream processing capabilities
- **OpenAI**: For GPT-4 and embedding models
- **Aparavi**: For advanced PII detection, redaction, and data intelligence
- **Emergency Medicine Professionals**: For protocol guidance

## 📞 Support

For questions or issues with this hackathon project, please refer to the documentation or create an issue.

---

**Built with ❤️ for the Pathway Hackathon**

*Improving emergency care through real-time data intelligence*
