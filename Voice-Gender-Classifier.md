### Manual classification
A simple solution to split an audio dataset into male and female voices is to listen all samples and to note the index of the wrong gender. The following Python script that plays all audio files in a specified folder using the pygame library has been provided by ChatGPT :  

`pip install pygame`    

#### Python Function
```python
import os
import pygame
import time

def play_audio_files_in_folder(folder_path):
    # Initialize the mixer module in pygame
    pygame.mixer.init()

    # List all files in the directory
    files = os.listdir(folder_path)

    # Filter the list to include only audio files
    audio_files = [file for file in files if file.endswith(('.mp3', '.wav', '.ogg'))]

    if not audio_files:
        print("No audio files found in the specified folder.")
        return

    # Play each audio file
    for audio_file in audio_files:
        file_path = os.path.join(folder_path, audio_file)
        print(f"Playing: {audio_file}")

        # Load and play the audio file
        pygame.mixer.music.load(file_path)
        pygame.mixer.music.play()

        # Wait until the audio file finishes playing
        while pygame.mixer.music.get_busy():
            time.sleep(1)

    # Quit the mixer module
    pygame.mixer.quit()

if __name__ == "__main__":
    folder_path = input("Enter the path to the folder containing audio files: ")
    play_audio_files_in_folder(folder_path)
```
#### Execution
`python play_audio_files.py`   

### Automatic classification
There are several Python scripts available that split male and female audio-files based on pitch or other voice-features, or on [diarisation](https://en.wikipedia.org/wiki/Speaker_diarisation), but they don't work reliable. Here is an example script :   
```python
import os
import numpy as np
import librosa

def estimate_pitch(file_path):
    y, sr = librosa.load(file_path)
    pitches, magnitudes = librosa.core.piptrack(y=y, sr=sr)
    pitches = pitches[magnitudes > np.median(magnitudes)]
    pitches = pitches[pitches > 0]  # Filter out zero values
    return np.mean(pitches)

def detect_female_voices(folder_path):
    female_files = []
    pitch_threshold = 200  # A threshold for distinguishing between male and female voices
    for file_name in os.listdir(folder_path):
        if file_name.endswith(".wav"):
            file_path = os.path.join(folder_path, file_name)
            pitch = estimate_pitch(file_path)
            if pitch > pitch_threshold:
                female_files.append(file_name)
    return female_files

if __name__ == "__main__":
    folder_path = "wavs"
    female_files = detect_female_voices(folder_path)
    print("Files with female voices:", female_files)
```

### AI based classification
The only reliable method to detect the gender in audio-files are AI-models. An excellent tool has been developped by Jaesung Huh.

![voice-gender-classifier](https://github.com/mbarnig/TTS-for-LOD/blob/main/pictures/voice-gender-classifier-female.png)

Here is the related [Github repository](https://github.com/JaesungHuh/voice-gender-classifier?tab=readme-ov-file) of this tool. 

I used the tool with the following Python script :  
```python
import os
import torch

from model import ECAPA_gender

# You could directly download the model from the huggingface model hub
model = ECAPA_gender.from_pretrained("JaesungHuh/ecapa-gender")
model.eval()

# If you are using gpu .... 
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model.to(device)

female_file_number = 0
current_file_number = 0

# Load the audio file and use predict function to directly get the output
def male_or_female(example_file):
  global female_file_number, current_file_number
  with torch.no_grad():
    output = model.predict(example_file, device=device)
    # print("Gender : ", output
    current_file_number += 1
    print(current_file_number)
    if output == "female":
      female_file_number += 1
      print("current_file_number : " + str(current_file_number) + "  female file number : " + str(female_file_number) + "   filename :" + example_file)
     
def iterate_folder_and_process(folder_path):
    # Check if the provided path is a valid directory
    if not os.path.isdir(folder_path):
        print(f"The provided path '{folder_path}' is not a valid directory.")
        return

    # file_number += 0
    # Iterate through all files in the folder
    for root, dirs, files in os.walk(folder_path):
        for file in files:
            # Get the full path of the file
            file_path = os.path.join(root, file)
            # Call the processing function with the file path
            male_or_female(file_path)

# Specify the folder path you want to iterate through
# folder_path = "D:/TTS-Max-Kuborn/wavs/wavs-500/"
folder_path = "D:/Python/voice-gender-classifier/clean-lod-male-32000-dataset/wavs"

# Call the function to iterate through the folder and process files
iterate_folder_and_process(folder_path)      
```
The result is a list printed in the following format :   
```
PS D:\Python\voice-gender-classifier> python check-gender.py
current_file_number : 6  female file number : 1   filename : 000d72418e2cd06998d1fa8b34c4b47a.wav
current_file_number : 16  female file number : 2   filename : 001a7ea6a2b7b0f659e7da617404eacf.wav
current_file_number : 24  female file number : 3   filename : 00292b0f5f7b580c2361c6d80ec8c336.wav
current_file_number : 53  female file number : 4   filename : 005cee6e973588fc74a831f75a2de365.wav
current_file_number : 60  female file number : 5   filename : 0063be189a86a053834dcdde75be907a.wav
current_file_number : 71  female file number : 6   filename : 0072e31e9cdc4764aa1fcb09b5331789.wav
current_file_number : 97  female file number : 7   filename : 00a2b9dbaa4fd733a6639f5595c29a8a.wav
current_file_number : 110  female file number : 8   filename : 00b2855e06c2bf126010179d5c4b11d2.wav
current_file_number : 116  female file number : 9   filename : 00b537c0cb0989c3eb839652f0cada21.wav
current_file_number : 135  female file number : 10   filename :00ca08a1e1c0f4295c8c24bf962dadfb.wav
...................................................................................................
```

