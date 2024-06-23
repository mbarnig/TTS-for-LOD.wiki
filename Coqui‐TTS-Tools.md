### 1. Coqui-TTS Fork
Coqui TTS was a continuation of Mozilla's TTS : some time ago Mozilla stopped working on their TTS project, and [Coqui.ai](http://coqui.ai/) was founded by the founders of Mozilla’s machine learning group. Coqui was licensed under MPL-2.0, which allows commercial use. Over the last years, the start-up Coqui.ai built open sourced STT and TTS engines which have been used by hundreds of thousands of people. Also, they kicked off projects open sourcing thousands of hours of speech training data. A vital, knowledgeable, and supportive community joined the cause and accelerated progress exponentially. But early 2024 the start-up shut down and the project is no longer supported.
To prevent the disappearance of the Coqui-TTS repository on Github, I forked the most recent version into my [own Github account](https://github.com/mbarnig/Coqui-TTS).
### 2. Modifications
I did some small modifications in the forked repository. First I added a small Python script `test-cuda.py` with the following content :    
```python
import torch 
x = torch.rand(5, 3) 
print(x) 
print(torch.cuda.is_available()) 
```
Next I added the following lines in the script ` ` to handle the Luxembourgish language.
(coming soon).

### 3. Installation of Coqui-TTS
To install the Coqui-TTS tools, I cloned the forked repository into the folder `TTS-for-LOD` on my Samsung disk E with the command `git clone https://github.com/mbarnig/Coqui-TTS.git`.  
 
