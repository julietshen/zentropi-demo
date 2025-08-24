# zentropi-demo
A quick and dirty claude-coded open-source demonstration of AI-powered content moderation using Zentropi.AI. This project showcases how to build an intelligent moderation system that can classify user-generated content, identify policy violations, and provide transparent reasoning for its decisions.

**🆕 NEW**: Now with **live AT Protocol integration** via Jetstream! Moderate real-time AT Protocol posts as they happen.


![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![Streamlit](https://img.shields.io/badge/streamlit-1.28%2B-red)
![Zentropi.AI](https://img.shields.io/badge/Zentropi.AI-API-green)
![AT Protocol](https://img.shields.io/badge/AT%20Protocol-Jetstream-blueviolet)
![License](https://img.shields.io/badge/license-MIT-purple)

## Overview

This demo application uses **Zentropi.AI** to moderate user-generated content based on community guidelines. Now enhanced with **live AT Protocol integration** via Jetstream to process real-time AT Protocol posts.

### Core Capabilities
- **Real-time content classification** (Allowed / Flagged / Needs Human Review)
- **Live AT Protocol streaming** - Connect to AT Protocol's real-time data feed
- **Policy violation detection** with specific categories
- **Chain-of-thought reasoning** for transparent decision-making
- **Draft responses** for borderline cases requiring human review
- **Batch processing** capabilities for testing multiple posts
- **Live moderation dashboard** - Process actual social media posts as they happen

<img width="1498" height="733" alt="Screenshot 2025-08-07 at 5 44 10 PM" src="https://github.com/user-attachments/assets/689641cc-bf8b-424e-aab8-e7215547d2a0" />
<img width="1133" height="694" alt="Screenshot 2025-08-07 at 5 46 16 PM" src="https://github.com/user-attachments/assets/ea4bf6af-5639-4d74-9254-635f4decbe22" />


## Features

### Functionality
- **Cloud AI Integration** - Uses Zentropi.AI for reliable content moderation
- **Live AT Protocol Streaming** - Real-time connection to AT Protocol's data feed via Jetstream
- **Interactive UI** - Clean Streamlit interface for easy testing
- **Batch Demo Mode** - Process multiple posts automatically
- **Live Moderation Mode** - Process real-time social media posts as they happen
- **Detailed Reasoning** - Understand why content was flagged
- **Statistics Tracking** - Monitor moderation patterns across live and sample data
- **Debug Tools** - Built-in connection testing and diagnostics
- **Queue Management** - Buffer and process live posts efficiently

### Moderation Categories
- Hate Speech & Harassment
- Privacy Violations
- Spam & Commercial Content
- Misinformation
- Violence & Harmful Content
- And more based on [Bluesky Community Guidelines](https://bsky.social/about/support/community-guidelines)

## Prerequisites

- **Python 3.8+**
- **Zentropi.AI API key**
- **Internet connection**
- **macOS, Linux, or Windows**

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/[your-username]/zentropi-demo.git
cd zentropi-demo
```

### 2. Install Python Dependencies
```bash
pip install streamlit requests datasets websocket-client zstandard
```

Or using uv (recommended):
```bash
uv pip install -r requirements.txt
```

Or using a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Set up Zentropi.AI
1. Get your API key from [zentropi.ai](https://zentropi.ai)
2. The API key is already configured in the demo code
3. No additional setup required - the API runs in the cloud

## Usage

### Start the Application
```bash
streamlit run moderation_app.py
```

The app will open in your browser at `http://localhost:8501`

### Using the Interface

1. **Manual Moderation:**
   - Enter or paste content in the text box
   - Click "Analyze Post"
   - View the classification, reasoning, and recommendations

2. **Batch Demo:**
   - Click "Run Demo (10 posts)"
   - Watch as the system processes random sample posts
   - Review results in expandable sections

3. **🆕 Live AT Protocol Moderation:**
   - Click "Start Live Stream" to connect to AT Protocol's real-time data
   - Click "Moderate Live Posts" to process real-time posts
   - Watch live posts get moderated as they happen on the network
   - Monitor connection status and post queue in the sidebar

4. **Debug Mode:**
   - Click "Debug Connection" if you encounter issues
   - View detailed diagnostics about Ollama connection

### Testing Jetstream Connection

You can test the AT Protocol connection independently:

```bash
python test_jetstream.py
```

This will connect to Jetstream and display live posts as they come in, helping verify the integration works.

## Architecture

```
┌─────────────────┐    ┌─────────────────┐
│   Streamlit UI  │    │  Jetstream      │
│  (Frontend)     │    │  WebSocket      │
└────────┬────────┘    └────────┬────────┘
         │                      │
         │              ┌───────▼────────┐
         │              │ AT Protocol    │
         │              │ Live Stream    ││
         │              └───────┬────────┘
         │                      │
         ▼                      ▼
┌─────────────────────────────────────────┐
│         Moderation Engine               │
│  (Live + Sample Data Processing)       │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────┐
│  Zentropi.AI    │
│     API         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  cope-latest    │
│  (Cloud Model)  │
└─────────────────┘
```

## Project Structure

```
trust-safety-demo/
├── moderation_app.py     # Main Streamlit application
├── jetstream_client.py   # AT Protocol/Jetstream WebSocket client
├── test_jetstream.py     # Standalone Jetstream connection test
├── README.md            # Documentation
├── requirements.txt     # Python dependencies
└── .gitignore          # Git ignore file
```

## How It Works

### Traditional Mode
1. **Content Input**: User provides text to moderate or runs batch demo
2. **Prompt Engineering**: System constructs a detailed prompt with:
   - Bluesky Community Guidelines context
   - Structured output format requirements
   - Chain-of-thought reasoning instructions
3. **AI Processing**: Zentropi.AI analyzes the content
4. **Response Parsing**: System extracts:
   - Classification decision
   - Violation category (if any)
   - Reasoning explanation
   - Draft user response (for edge cases)
5. **UI Display**: Results shown with appropriate visual indicators

### 🆕 Live AT Protocol Mode
1. **Stream Connection**: WebSocket connects to Jetstream (real-time AT Protocol feed)
2. **Data Filtering**: Incoming messages filtered for `app.bsky.feed.post` (text posts)
3. **Queue Management**: Posts buffered in a thread-safe queue for processing
4. **Real-time Moderation**: Live posts processed through the same Zentropi.AI pipeline
5. **Live Dashboard**: Real-time stats and moderation results displayed as posts happen

## Configuration

### Changing the Model
Edit `MODEL_NAME` in `moderation_app.py`:
```python
MODEL_NAME = "cope-latest"  # Zentropi.AI model
```

### Adjusting API Parameters
Modify the request payload:
```python
payload = {
    "content_text": text,
    "criteria_text": criteria,
    "model": MODEL_NAME
}
```

### Custom Sample Posts
Edit the `SAMPLE_POSTS` list to test specific scenarios

## Troubleshooting

### "Cannot connect to Zentropi.AI"
- Check your internet connection
- Verify your API key is correct
- Ensure the API key has sufficient permissions

### "Unauthorized (401)"
- Check that your API key is valid
- Ensure you have access to the Zentropi.AI API

### Slow Performance
- Increase timeout in `moderation_app.py`
- Check available RAM
- Ensure no other heavy processes are running

### Debug Connection Issues
Use the built-in debug button in the UI or test the API manually with curl:
```bash
curl -X POST "https://api.zentropi.ai/v1/label" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "content_text": "Test message",
    "criteria_text": "Is this appropriate?",
    "model": "cope-latest"
  }'
```

## Performance Considerations

Cloud-based Performance:
- **Zentropi.AI**: Cloud-based, no local resource requirements
- **Response Time**: Typically 1-3 seconds per moderation
- **RAM Usage**: Minimal local usage
- **CPU/GPU**: No local compute requirements
- **Live Streaming**: Minimal additional overhead, WebSocket connection is lightweight
- **Queue Processing**: Efficiently handles bursts of real-time posts


## Resources

- [Zentropi.AI Documentation](https://zentropi.ai/api)
- [Streamlit Documentation](https://docs.streamlit.io)
- [Bluesky Community Guidelines](https://bsky.social/about/support/community-guidelines)
- [Bluesky dataset of 8m posts](https://huggingface.co/datasets/withalim/bluesky-posts)
- [Jetstream AT Protocol Documentation](https://github.com/bluesky-social/jetstream)
- [AT Protocol Specification](https://atproto.com)

## Disclaimer

This is a **demonstration system** for educational purposes. Production content moderation systems require:
- Comprehensive testing and validation
- Human review workflows
- Appeals processes
- Compliance with regional regulations
- Regular model updates and monitoring
- Bias testing and mitigation strategies

## Acknowledgments

- Zentropi.AI team for the content moderation API
- Streamlit for the UI framework
- Bluesky team for community guidelines inspiration and 
- Jaz for the Jetstream AT Protocol infrastructure
- Alim Maasoglu for curating and collecting the Bluesky data
- AT Protocol team for the decentralized social networking specification
