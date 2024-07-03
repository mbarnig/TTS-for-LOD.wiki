### 1. Inference Command
The command to synthesize a text with the best-model or with a checkpoint is the following :   
`tts --text "bla bla bla" --model_path your-path/model_checkpoint.pth --config_path your-path/config.json --out_path your-path/audio-name.wav`   
Here is an example of my command to generate an audio file of the luxembourgish Epos "De Nordwand an d'Sonn".     
```
tts --text "an der zäit hunn sech den nordwand an d'sonn gestridden, wie vun hinnen zwee wuel méi staark wier, wéi e wanderer, deen an ee waarme mantel agepak war, iwwert de wee koum. si goufen sech eens, datt deejéinege fir dee stäerkste gëlle sollt, deen de wanderer forcéiere géif, säi mantel auszedoen. dunn huet d'sonn d'loft mat hire frëndleche strale gewiermt, a schonn no kuerzer zäit huet de wanderer säi mantel ausgedoen.  do huet den nordwand missen zouginn, datt d'sonn vun hinnen zwee dee stäerkste wier." --model_path inference-female/checkpoint_10000.pth --config_path inference-female/config.json --out_path output-female/female-speech-10000-nordwand.wav
``` 
### 2. Male Speech Examples
You can listen hereafter to the speech examples of audio files generated with the the TTS-LOD-model of Max Kuborn for five different checkpoints : 
  
https://github.com/mbarnig/TTS-for-LOD/assets/1360633/e24bf65a-b8b5-4ba7-a38e-c59e880d104e

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/0150608c-30fa-4f87-96b3-df233f53d49d

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/eec48b67-c54a-4b21-88b0-bee31f8e37d2

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/f20880e1-0b2c-47d9-aab2-e1a951c9bdbc

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/f1b89105-1095-4b7f-9cb8-b285ccf75017

The quality of the male LOD voice is lower than expected. One reason is the presence of [female voices labelled as M](https://github.com/mbarnig/TTS-for-LOD/wiki/Dataset#7-cleaning-dataset) in the dataset of Max Kuborn. 

I retrained the male model with a clean dataset. Here is the result for the checkpoint 30.000.

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/5befad80-1194-4bd6-9bf7-e810f312124d

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/5906920c-a190-4a61-8d0e-0afabd2ff5c9

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/8f8e4524-8de2-4f45-a010-bf8caa17bd13

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/0d3bd812-b4ff-4226-acd8-f1bbd73a128e

### 3. Female Speech Examples 
You can listen hereafter to the speech examples of audio files generated with the the female TTS-LOD-model :   

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/e540f25b-86dc-48b6-9b68-d5a5163f9866

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/8e637fb9-5c9b-4183-91bf-96decbdd9f51

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/3c4c85d5-d287-498f-be78-6d110b3f0c64

https://github.com/mbarnig/TTS-for-LOD/assets/1360633/10aced43-b589-4ed0-8942-f6c279827e6c
