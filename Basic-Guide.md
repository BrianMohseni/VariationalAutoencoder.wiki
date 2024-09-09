1. install the requirements 

2. if using an Nvidia/CUDA enabled GPU, run the "tensorflow_gpu_installer.py" file, which will install tensorflow[and-cuda]. 
If you do not have a GPU, skip this step.

3. Download the celeba dataset by running the "load_celeba_dataset.py: file. The dataset size is 1,409,859,160 bytes.

4. Optional: adjust the config dictionaries in the train.py settings. The default setting is meant to be computationally lightweight.

5. run the train.py file to train the model. 
