### 1. Windows 11
I started from scratch to create an AI processing environment on my labtop with an NVIDIA RTX3060 card. The first step was to update Windows 11 to the latest version.
### 2. Project Folder
Training an AI TTS model with a large dataset requires a lot of storage space. I use an external disk (portable Samsung T7 disk) to store all data, software and tools related to the project. I created a specific folder `TTS-for-LOD` at the root of the Samsung disk.
### 3. Python 3.11
The second step was to install [Python 3.11.0](https://www.python.org/downloads/release/python-3110/) released on October 24, 2022. I used the Windows installer (64 bit) with a file size of 24.0 MB. I tagged the "include pip" button before the start of the installation.
### 4. Virtual Environment
The [venv module](https://docs.python.org/3/library/venv.html) supports creating lightweight “virtual environments”, each with their own independent set of Python packages installed in their [site](https://docs.python.org/3/library/site.html#module-site) directories. A virtual environment is created in the Windows Terminal (Powershell) with the command `python -m venv /path/to/new/virtual/environment`.     
In my case the command is `python -m venv D:/TTS-for-LOD`.
### 5. NVIDIA CUDA Toolkit 11.8
To configure the NVIDIA graphic card, we must install the [CUDA Toolkit 11.8](https://developer.nvidia.com/cuda-11-8-0-download-archive).    
 _My following instructions are based on this [stackoverflow contribution](https://stackoverflow.com/questions/66726331/how-can-i-run-mozilla-tts-coqui-tts-training-with-cuda-on-a-windows-system)._

![cuda-toolkit](https://github.com/mbarnig/TTS-for-LOD/blob/main/pictures/cuda-toolkit.png)    

I selected the options `windows, x86_64, 11, exe (local)` to download the base installer `cuda_11.8.0_522.06_windows.exe` and run the installation by following the instructions displayed on the on-screen prompts. I copied the content of the toolkit `NVIDIA GPU Computing Toolkit\CUDA\v11.8` to the root of the Samsung disk E. 
### 6. NVIDIA CUDNN v9.2.0
The NVIDIA [CUDA® Deep Neural Network library](https://developer.nvidia.com/cudnn-downloads) (cuDNN) is a GPU-accelerated library of primitives for [deep neural networks](https://developer.nvidia.com/deep-learning). cuDNN provides highly tuned implementations for standard routines such as forward and backward convolution, attention, matmul, pooling, and normalization. 

![cuDNN](https://github.com/mbarnig/TTS-for-LOD/blob/main/pictures/cudnn.png)

I selected the options `windows, x86_64, Tarball, 11` to download the zipped archive at `https://developer.download.nvidia.com/compute/cudnn/redist/cudnn/windows-x86_64/cudnn-windows-x86_64-9.2.0.82_cuda11-archive.zip`. The three extracted folders `bin, include and lib/x64` are copied inside the folder `E:\NVIDIA GPU Computing Toolkit\CUDA\v11.8`.
### 7. System Variables 
We must define two new system variables : CUDA_PATH and CUDNN. The values are as follows :     
```
CUDA_PATH : E:\NVIDIA GPU Computing Toolkit\CUDA\v11.8
CUDNN : E:\NVIDIA GPU Computing Toolkit\CUDA\v11.8
CUDNN : E:\NVIDIA GPU Computing Toolkit\CUDA\v11.8\bin
CUDNN : E:\NVIDIA GPU Computing Toolkit\CUDA\v11.8\include
CUDNN : E:\NVIDIA GPU Computing Toolkit\CUDA\v11.8\lib\x64
```
![environment-variables](https://github.com/mbarnig/TTS-for-LOD/blob/main/pictures/environment-variables.png)
### 8. Git
To install the Coqui-TTS Tools we need [Git for Windows](https://git-scm.com/download/win). I installed the portable 64 bit Git version on the Samsung disk E.
### 9. Visual Studio
Depending on the computer configuration, the installation of the [Microsoft Visual Studio](https://visualstudio.microsoft.com/fr/downloads/) (Microsoft Visual C++ 14.0) is required before installing the CUDA tools or before installing the Coqui-TTS tools.

![Visual Studio Tools](https://github.com/mbarnig/TTS-for-LOD/blob/main/pictures/visual-studio.png)

![Visual Studio Tools 2](https://github.com/mbarnig/TTS-for-LOD/blob/main/pictures/visual-studio-2.png)


### 10. Coqui-TTS-Tools
The next Wiki-Page [Coqui-TTS-Tools](https://github.com/mbarnig/TTS-for-LOD/wiki/Coqui%E2%80%90TTS-Tools) explains how to install the Coqui-TTS scripts.