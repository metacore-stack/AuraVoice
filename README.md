# NeuralConference - Enterprise AI Meeting Intelligence Platform

![NeuralConference Logo](public/images/Logo.png)

**NeuralConference** represents a cutting-edge enterprise-grade AI meeting assistant solution, architected and developed by a senior AI engineer with deep expertise in edge computing, neural network optimization, and real-time speech processing systems. This production-ready application demonstrates advanced capabilities in on-device AI inference, multi-language speech recognition, and intelligent content summarization—all while maintaining complete data privacy and zero cloud dependency.

Built with enterprise architecture principles, the platform leverages fine-tuned Whisper speech-to-text models and Llama 3.1 TAIDE summarization engines, optimized for edge deployment. The system is designed to run entirely on-device, ensuring no sensitive meeting data ever leaves the local environment. This approach provides organizations with complete control over their confidential communications while delivering enterprise-level performance and accuracy.

On Snapdragon X Elite platforms, the models are meticulously optimized to harness the Neural Processing Unit (NPU) for ultra-low-latency inference, achieving real-time transcription and summarization capabilities. The advanced ASR engine supports multiple languages including Chinese, English, and Taiwanese Hokkien, delivering production-grade accuracy across diverse linguistic contexts. On other platforms, the system gracefully falls back to CPU-based inference while maintaining full functionality.

## Technical Architecture & Engineering Excellence

This project showcases advanced software engineering practices including:

- **Edge AI Optimization**: Deep expertise in model quantization, NPU acceleration, and on-device inference optimization
- **Real-Time Streaming Architecture**: Sophisticated chunked processing pipeline with overlapping segments for seamless continuous transcription
- **Multi-Modal Audio Processing**: Advanced audio capture supporting microphone, loopback, and hybrid recording modes with device selection
- **Production-Grade API Design**: RESTful FastAPI backend with async processing, proper error handling, and scalable architecture
- **Modern Desktop Application Development**: WinUI 3 application with MVVM pattern, real-time UI updates, and system integration
- **Natural Language Processing**: Integration of state-of-the-art LLM models for intelligent summarization and content understanding
- **Full-Stack Development**: End-to-end system design from audio capture to intelligent search and export functionality

## Preview

![NeuralConference Preview](public/images/preview.png)

*The preview image demonstrates the professional user interface of NeuralConference, showcasing the real-time waveform visualization, transcription display, and intelligent summary panel. The interface features a modern, clean design optimized for productivity during meetings. The waveform display provides visual feedback of audio levels and recording progress, while the transcription panel shows real-time text generation as speech is processed. The summary panel intelligently updates to provide contextual insights throughout the meeting session.*

## Table of Contents

- [Features](#features)
- [Technical Deep Dive](#technical-deep-dive)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [How to Use](#how-to-use)
- [Configuration](#configuration)

## Features

### 🎙️ Advanced Audio Recording System

The audio recording subsystem demonstrates sophisticated engineering with support for multiple capture modes:

- **Microphone Recording**: Direct capture from input devices with automatic gain control
- **System Audio Recording (Loopback)**: Captures audio output from applications, enabling transcription of virtual meetings, webinars, and system sounds
- **Hybrid Recording Mode**: Simultaneous capture of both microphone input and system audio output, perfect for hybrid meetings where participants may be both local and remote
- **Flexible Device Selection**: Dynamic selection of input/output devices including AirPods, Bluetooth headsets, speakers, and monitor audio outputs
- **Professional Playback Controls**:
  - Play/Pause functionality with state management
  - Fast forward/rewind with configurable skip intervals
  - Interactive progress bar with drag-to-seek functionality for precise navigation

### 🧾 Intelligent Meeting Data Management

The data management system provides enterprise-grade organization and export capabilities:

- **Automatic File Generation**: Upon recording completion, the system automatically generates:
  - `base.wav`: Full high-quality audio recording in uncompressed format
  - `transcript.json`: Structured transcript with paragraph-by-paragraph segmentation, timestamps, and metadata
  - `summary.json`: Comprehensive summary including overall meeting summary and per-paragraph summaries for detailed analysis
- **Record Management**: Full CRUD operations for meeting records including renaming, deletion, and metadata editing
- **Export Functionality**: Export transcripts and summaries in multiple formats (.txt) for integration with external systems and documentation workflows

### 🔍 Advanced Full-Text Search Engine

The search system implements sophisticated text indexing and retrieval:

- **Comprehensive Search**: Searches across both transcripts and summaries simultaneously
- **Intelligent Highlighting**: Automatic keyword highlighting with yellow background for visual identification
- **Time-Synchronized Navigation**: Click any search result to instantly jump to the corresponding audio segment with automatic playback positioning
- **Real-Time Results**: Instant search results with optimized indexing for sub-second query response times

### 🎨 Professional User Interface

The UI demonstrates modern desktop application design principles:

- **Real-Time Waveform Visualization**: Dynamic waveform display showing audio amplitude over time with playback progress tracking
- **Adaptive Theme Integration**: Automatic interface and title bar color adjustment based on Windows system theme (light/dark mode)
- **Visual Status Indicators**: Red breathing light animation during recording for clear, unambiguous status communication
- **Responsive Layout**: Optimized for various screen sizes and resolutions

### 🧠 Intelligent Summary Display System

The summary system provides contextual intelligence throughout the meeting lifecycle:

- **Real-Time Segment Summaries**: During playback or recording, displays cumulative summaries of the current segment, updating dynamically as new content is processed
- **Comprehensive Final Summary**: After recording stops, displays a complete overall summary synthesized from all meeting content
- **Contextual Updates**: Summary content intelligently updates based on playback position, providing relevant context for the current discussion point

### ⚡ Streaming Processing Architecture

The streaming architecture enables real-time processing with minimal latency:

- **Chunked Upload System**: Automatically uploads audio segments every 20 seconds with 2-second overlap to ensure seamless continuity
- **Immediate Feedback**: After successful upload, transcript segments are immediately displayed in the UI
- **Progressive Summarization**: Segment summaries are automatically updated as new content arrives, providing incremental insights throughout the meeting

## Technical Deep Dive

### Model Architecture

The system leverages state-of-the-art AI models optimized for edge deployment:

- **Whisper ASR Model**: Fine-tuned Whisper model for multi-language speech recognition with support for Chinese, English, and Taiwanese Hokkien. The model is optimized for low-latency inference while maintaining high accuracy.
- **Llama 3.1 TAIDE Summarization**: Advanced language model fine-tuned for meeting summarization tasks, capable of generating concise, actionable summaries from transcribed content.

### Performance Optimization

- **NPU Acceleration**: On Snapdragon X Elite, models are optimized to leverage the Neural Processing Unit for parallel processing, achieving significant latency reduction
- **CPU Fallback**: Graceful degradation to CPU-based inference on platforms without dedicated AI acceleration hardware
- **Streaming Optimization**: Chunked processing with overlap ensures no content loss while maintaining real-time responsiveness

### Security & Privacy

- **Zero Cloud Transmission**: All processing occurs entirely on-device with no external network communication
- **Local Storage**: All meeting data is stored locally with user-controlled access
- **No Data Leakage**: Complete isolation ensures sensitive meeting content never leaves the local environment

## Project Structure

### Frontend (WinUI 3)

The frontend is architected using the MVVM (Model-View-ViewModel) pattern for maintainability and testability:

```text
ConferenceAssistant/
├─ Assets/                    # Application icons and visual resources
├─ Controls/
│ └─ RecordingStatusControl.xaml(.cs)  # Custom control for recording status visualization
├─ Converters/
│ └─ ValueConverters.cs       # XAML value converters for data binding transformations
├─ Models/
│ ├─ ConferenceRecordDto.cs   # Data transfer objects for backend API communication
│ └─ SearchResultItem.cs      # Search result data structure with keyword highlighting metadata
├─ ViewModels/
│ ├─ MainViewModel.cs         # Core business logic: recording, playback, meeting management, search
│ └─ MainViewModel.Streaming.cs  # Streaming processing logic for real-time transcription/summary
├─ Behaviors/
│ └─ HighlightBehavior.cs     # Attached behavior for highlighting search keywords in UI
├─ App.xaml(.cs)              # Application lifecycle and startup configuration
├─ ThemeWatcher.cs            # System theme monitoring and synchronization
├─ MainWindow.xaml            # Main UI layout and structure
└─ MainWindow.xaml.cs         # UI interaction handlers (progress bar, theme sync, event routing)
```

### Backend (FastAPI)

The backend is built with FastAPI for high-performance async processing:

```text
app/
├─ main.py                    # FastAPI application entry point and middleware configuration
├─ routes.py                  # API route definitions for static files and example endpoints
├─ schemas.py                 # Pydantic models for request/response validation and serialization
└─ transcribe.py              # Core transcription and summarization APIs:
                              #   - ingest_chunk: Process audio segments
                              #   - finalize_stream: Complete processing pipeline
                              #   - summary: Generate meeting summaries

uploads/                      # Generated output directory (organized by recording session)
└─ <base_name>/
   ├─ base.wav               # Complete audio recording
   ├─ transcript.json        # Structured transcript with timestamps
   ├─ summary.json          # Meeting summaries (overall + per-paragraph)
   └─ stream_chunks/         # Individual processed segments (001.wav, 002.wav, ...)
```

## Quick Start

### Backend Setup

1. **Environment Preparation**
   - Create a Python virtual environment (Python 3.10.8 recommended)
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   Dependencies include FastAPI, Uvicorn, Pydub, Python-multipart, and other essential packages for audio processing and API functionality.

3. **FFmpeg Installation**
   - Install FFmpeg and ensure it's available in your system PATH (required by Pydub for audio format conversion)

4. **Start the Backend Server**
   ```bash
   uvicorn app.main:app --reload
   ```
   The API server will start on `http://127.0.0.1:8000` by default.

### Frontend Setup

- Open the solution in **Visual Studio 2022** with .NET 8 and Windows App SDK/WinUI 3 workload installed
- Build and run the project (F5)
- The frontend is configured to communicate with the backend at `http://127.0.0.1:8000` by default

## How to Use

![Recording Interface](public/images/new_record.png)

*This screenshot illustrates the recording interface of NeuralConference. The image shows the device selection panel where users can choose their preferred audio input and output devices. The interface displays real-time audio level indicators and waveform visualization during recording. The "Start Recording" button is prominently displayed, and once activated, the system immediately begins capturing audio and processing it in real-time. The waveform display provides visual feedback of the audio signal strength and helps users monitor recording quality. Every 20 seconds, the system automatically processes the audio segment and displays the transcript and updated summary in the respective panels.*

### 1. Start a New Recording

- **Device Selection**: Choose your preferred input/output devices from the dropdown menus
- **Initiate Recording**: Click **"Start Recording"** to begin capture
- **Real-Time Feedback**: The interface immediately displays:
  - Volume level indicators showing input signal strength
  - Live waveform visualization of the audio signal
  - Real-time transcription updates every 20 seconds
  - Progressive summary updates as content is processed

### 2. Stop Recording

- **Automatic Processing**: When recording stops, the system automatically:
  - Merges all audio segments into a single `base.wav` file
  - Generates the complete transcript in `transcript.json` format
  - Creates comprehensive summaries in `summary.json` including overall and paragraph-level summaries
  - Saves all files in an organized directory structure

### 3. Upload Audio File

- **Supported Formats**: Import existing audio files in `.wav`, `.mp3`, `.m4a`, or `.flac` formats
- **Automated Pipeline**: The system automatically:
  - Uploads the file to the processing backend
  - Transcribes the entire audio content
  - Generates comprehensive summaries
  - Displays results in the interface for review and export

![Search Functionality](public/images/search.png)

*This image demonstrates the powerful search capabilities of NeuralConference. The search interface shows a search bar where users can enter keywords or phrases. The results panel displays matching segments from both transcripts and summaries, with keywords automatically highlighted in yellow for easy identification. Each search result includes contextual information and a timestamp, allowing users to quickly navigate to the relevant portion of the meeting. Clicking on any result automatically positions the audio playback at the corresponding time segment, enabling seamless navigation through long meeting recordings.*

### 4. Playback Controls

- **Standard Controls**: Play/Pause functionality with state persistence
- **Navigation**: Fast forward/rewind buttons for quick navigation
- **Precise Seeking**: Drag the progress bar to jump to any specific time segment
- **Contextual Summaries**: Summary panel automatically updates to show content relevant to the current playback position

### 5. Search & Highlight

- **Keyword Search**: Enter any keyword or phrase in the search box
- **Comprehensive Results**: Search results appear from both transcript and summary content
- **Visual Highlighting**: Matching keywords are automatically highlighted with yellow background for instant visual identification
- **Time Navigation**: Click any search result to automatically jump to the corresponding audio segment and begin playback

### 6. Export Functionality

- **Format Options**: Export transcripts or summaries as `.txt` files
- **Integration Ready**: Exported files can be easily integrated into documentation systems, note-taking applications, or shared with team members

## Configuration

The application supports various configuration options for customization:

- **Backend API Endpoint**: Configure the backend server address in the frontend application settings
- **Recording Parameters**: Adjustable chunk size and overlap duration for streaming processing
- **Audio Quality**: Configurable sample rate and bit depth for recording
- **Language Selection**: Choose preferred language for transcription (supports Chinese, English, Taiwanese Hokkien)

## License

[Apache License](LICENSE)
