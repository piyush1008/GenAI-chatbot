# Streamlit Chatbot with Groq

A Streamlit-based chatbot application using the Groq API.

## Environment Setup

### Prerequisites
- Python 3.12.6 (or compatible version)
- pip

### Setup Instructions

1. **Activate the virtual environment**

   On Windows (Git Bash):
   ```bash
   source chatbot_streamlit/venv/Scripts/activate
   ```

   On Windows (PowerShell):
   ```powershell
   chatbot_streamlit\venv\Scripts\Activate.ps1
   ```

   On Windows (Command Prompt):
   ```cmd
   chatbot_streamlit\venv\Scripts\activate.bat
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**

   - Copy `env_template.txt` to `.env`:
     ```bash
     cd chatbot_streamlit
     cp env_template.txt .env
     ```
   
   - Edit `.env` and add your Groq API key:
     ```
     GROQ_API_KEY=your_actual_groq_api_key_here
     ```

4. **Run the Streamlit app**

   ```bash
   streamlit run chatbot_streamlit/chatbot.py
   ```

## Project Structure

```
.
├── chatbot_streamlit/
│   ├── venv/              # Virtual environment
│   ├── chatbot.py         # Main Streamlit application
│   ├── env_template.txt   # Environment variables template
│   ├── requirements.txt    # Python dependencies
│   ├── .gitignore         # Git ignore rules
│   └── README.md          # This file
└── groq.py                # Groq API utilities (if exists)
```

## Notes

- The virtual environment is already created at `chatbot_streamlit/venv`
- Make sure to activate the virtual environment before installing packages or running the app
- Never commit your `.env` file to version control

