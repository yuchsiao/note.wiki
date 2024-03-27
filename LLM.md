## Base

pip
```sh
pip install scikit-learn matplotlib
# pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu121
pip install transformers datasets accelerate
```

conda
```sh
conda install nvidia/label/cuda-12.4.0::cuda-nvcc -y

conda install conda-forge::scikit-learn conda-forge::matplotlib -y
conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch -c nvidia -y
conda install conda-forge::transformers conda-forge::datasets conda-forge::accelerate conda-forge::evaluate -y
conda install conda-forge::tensorboardx


conda install conda-forge::bitsandbytes -y

pip install flash-attn --no-build-isolation
pip install trl
```


## MPT

```sh
sudo apt install python3-packaging


pip install -r requirements.txt

```