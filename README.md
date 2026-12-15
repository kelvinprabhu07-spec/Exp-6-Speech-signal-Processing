# Exp-6-Speech-signal-Processing

AIM:
To perform and verify speech recognition using SCILAB.




APPARATUS REQUIRED:
PC installed with SCILAB.




PROGRAM:
~~~py
# Speech Recognition using Google Colab

!pip install SpeechRecognition

import speech_recognition as sr
from IPython.display import display, Javascript
from google.colab import output
from base64 import b64decode
import io
import wave

# Record audio using microphone
display(Javascript("""
async function recordAudio() {
    const stream = await navigator.mediaDevices.getUserMedia({audio:true});
    const recorder = new MediaRecorder(stream);
    let chunks = [];
    recorder.ondataavailable = e => chunks.push(e.data);
    recorder.start();
    await new Promise(resolve => setTimeout(resolve, 5000));
    recorder.stop();
    await new Promise(resolve => recorder.onstop = resolve);
    stream.getTracks().forEach(track => track.stop());
    const blob = new Blob(chunks, {type:'audio/webm'});
    const buffer = await blob.arrayBuffer();
    const bytes = new Uint8Array(buffer);
    let binary = '';
    bytes.forEach(b => binary += String.fromCharCode(b));
    return btoa(binary);
}
"""))

audio_data = output.eval_js('recordAudio()')

# Save recorded audio
audio_bytes = b64decode(audio_data)

with open("speech.webm", "wb") as f:
    f.write(audio_bytes)

# Convert and recognize speech
!ffmpeg -y -i speech.webm -ar 16000 -ac 1 speech.wav

recognizer = sr.Recognizer()

with sr.AudioFile("speech.wav") as source:
    audio = recognizer.record(source)

try:
    text = recognizer.recognize_google(audio)
    print("Recognized Speech:", text)

except sr.UnknownValueError:
    print("Speech not understood")

except sr.RequestError:
    print("Could not connect to recognition service")
~~~
OUTPUT:
<img width="1026" height="267" alt="image" src="https://github.com/user-attachments/assets/8c57815b-3350-43f0-adc9-bb36bff3b153" />

RESULT:
Thus the speech recognition using SCILAB was performed and verified.
