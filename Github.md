### Install Github Repo in Huggingface
To install a Github Repo in Huggingface, we add the following command to the `requirements.txt` file in the HuggingFace space : `git+https://github.com/NAME/REPO.git`      

Example : `git+https://github.com/mbarnig/TTS.git`   

### Force rebuild of HuggingFace space
When restarting a HuggingFace space, the caches are not cleared and updates done in Github repositories or other dependencies are not detected. To reinstall everything from scratch we must do a factory rebuild in the space settings.

![factory-reset](https://github.com/mbarnig/TTS-for-LOD/blob/main/pictures/factory-reset.png)
