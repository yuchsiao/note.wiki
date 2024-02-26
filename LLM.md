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
conda install conda-forge::scikit-learn conda-forge::matplotlib
conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch -c nvidia
conda install conda-forge::transformers conda-forge::datasets conda-forge::accelerate
```

## MPT

```sh
sudo apt install python3-packaging


pip install -r requirements.txt

```