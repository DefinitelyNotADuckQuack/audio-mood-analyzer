#  Audio Mood Analyzer  

The **Audio Mood Analyzer** is a simple Python tool that takes an audio file, converts it to text using speech recognition, and then analyzes the sentiment of the spoken words. It classifies speech as **Positive** or **Negative** based on sentiment scores.  

---

##  Features  
- Converts speech from audio files into text (via Google Speech Recognition).  
- Performs sentiment analysis using **NLTK’s VADER Sentiment Analyzer**.  
- Outputs raw sentiment scores and a simple classification (**Positive Speech** or **Negative Speech**).  

---

##  Requirements  

Make sure you have the following installed:  

- Python 3.7+  

Dependencies are listed in the `requirements.txt` file. Install them with:  

```bash
pip install -r requirements.txt
```

# Usage

Place your audio file (e.g., speech.wav) in the project directory.

Supported formats: `.wav, .aiff, .flac. (.mp3 is not directly supported by SpeechRecognition).`

Update the code to point to your audio file:

`with AudioFile('speech.wav') as audio_file:
    audio = recognizer.record(audio_file)`


Run the script:

```bash
python audio_mood_analyzer.py
```

# Example Output

For a positive speech sample:

```bash
{'neg': 0.0, 'neu': 0.45, 'pos': 0.55, 'compound': 0.87}
Positive Speech
```

For a negative speech sample:

```bash
{'neg': 0.62, 'neu': 0.38, 'pos': 0.0, 'compound': -0.74}
Negative Speech
```

---