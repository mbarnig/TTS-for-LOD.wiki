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
There are several Python scripts available that split male and female audio-files based on pitch or other voice-features, but they don't work reliable. 

### AI based classification
The only reliable method to detect the gender in audio-files are AI-models. An excellent tool has been developped by Jaesung Huh.

![voice-gender-classifier](https://github.com/mbarnig/TTS-for-LOD/blob/main/pictures/voice-gender-classifier-female.png)

Here is the related [Github repository](https://github.com/JaesungHuh/voice-gender-classifier?tab=readme-ov-file) of this tool. 

I used the tool with the following Python script :  
