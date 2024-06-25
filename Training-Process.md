### 1. Training Start
I switch to the folder `E:\TTS-for-LOD\TTS\` with the `cd command` and check that the training script named `train_vits_max_kuborn.py` is located in this folder. To start the training, I run the following commands :   
1. to check the python version : `python --version`    
2. to check the correct working of the NVIDIA CUDA card : `python test-cuda.py`    
3. to run the training : `python train_vits_max_kuborn.py`   
### 2. First Feedback
After the start, a first feedback is displayed in the terminal window.

### 3. Samples, Batches, Steps and Epochs
To understand the training process, I start to explain some terms.     
   
A sample is a single row of data, one audio file with the related transcription. The complete dataset consists of 39.836 samples. A small part (1% = 398 samples random selected) is used for evaluation, the remaining part (39.836 - 398 = 39.438 samples) is used for training. During the training and evaluation, the samples are grouped into batches. In the configuration for the present project, I specified a batch-size of 32 for the training period and a size of 16 for the evaluation period.      

A whole training run, where the algorithm runs once through all training samples, is called an epoch. By dividing the number of training samples by the batch size 32 we obtain a number of 1.233 steps to iterate through one epoch. The current training results are printed every 25 steps. At the end of an epoch an evaluation is done. 398 samples are evaluated in batches of 16 samples, resulting in 25 steps. The evaluation results are compared with the preceding results and a best-model is saved if the results improved. The scalars of the different parameters are printed in the terminal after each epoch. At the same time, the sentences specified in the training script are synthesized and allow to examine the progress of the audio quality during the training. All the results can be viewed in realtime with the [Tensorboard Tool](https://github.com/mbarnig/TTS-for-LOD/wiki/Tensorboard) created by Google.       

I defined 5 sentences for the audio control in the training script. It's usual to define a high value for the number of epochs (for example 1.000 in our case) and to stop the training process if the audio quality is good or if the scalars are no longer decreasing.

### 4. Continuous Feedback 
During the training process, a continuous flow of metrics are displayed in the terminal to show the progress and the performance of the trained model. My Wiki-Page [Evaluation](https://github.com/mbarnig/TTS-for-LOD/wiki/Evaluation) presents and explains these metrics.  

### 5. NVIDIA Management
The command `nvidia-smi` returns a monitor view about the usage of the GPU.

![nvidia-smi](https://github.com/mbarnig/TTS-for-LOD/blob/main/pictures/nvidia-smi.png)

### 6. Training Interruption
If the training process ends with an error (for example because of a CUDA memory overflow), it can be continued with the following command :    
`python train_vits_max_kuborn.py --continue_path  dataset/kuborn-lb/vits_max_kuborn_lb-June-19-2024_08+59PM-dbf1a08a`    
The continue_path points to the folder where the training- and evaluation results are saved.

