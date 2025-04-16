# `requirements.txt`

```
torch --index-url https://download.pytorch.org/whl/cu118
datasets
transformers
accelerate
matplotlib
scikit-learn
tensorboard
marisa_trie
jupyter
nb_conda
ipykernel
```

# Jupyter notebook kernel

```python
conda install jupyter nb_conda ipykernel -y
python -m ipykernel install --user --name <kernel_name>
```

# args

```python
def parse_args(args=None):
    parser = argparse.ArgumentParser(
        description="",
        formatter_class=argparse.ArgumentDefaultsHelpFormatter
    )

    parser.add_argument(
        "--type", choices=["toto","titi"], default="toto",
        help="type (default: %(default)s)"
    )

    return parser.parse_args()
```

# Use of poetry and jupyter

```python
source ./venv/bin/activate
python -m jupyter lab
```


# logging

```python
args = parse_args()

NAME = 'NAME'
# LOGGER_NAME = '[{}]'.format(NAME)
ROOT = '.'
PROCESS_START_TIME = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")

class TqdmLoggingHandler(logging.Handler):
    def __init__(self, level=logging.NOTSET):
        super().__init__(level)

    def emit(self, record):
        try:
            msg = self.format(record)
            tqdm.tqdm.write(msg)
            self.flush()
        except (KeyboardInterrupt, SystemExit):
            raise
        except:
            self.handleError(record)

formatter = logging.Formatter('%(asctime)s %(name)12s [%(levelname)s]\t%(message)s')
# ch = logging.StreamHandler()
ch = TqdmLoggingHandler()
ch.setFormatter(formatter)
fh = logging.FileHandler("{}_{}.log".format(NAME, PROCESS_START_TIME))
fh.setFormatter(formatter)

logging.getLogger().setLevel(logging.INFO)
logging.getLogger().addHandler(ch)
logging.getLogger().addHandler(fh)

logger = logging.getLogger(__name__)

```


# docstring

```python
def func(arg1, arg2, key1=val1):
    """What this function is doing.
    Blah

    Args:


    Returns:


    TODO:
    """ 

```

# sqlalchemy

In Jupyter notebook for data analysis,


```python
import sqlalchemy
import pandas as pd

pd.set_option('display.max_columns', 500)

URL = ""  # Server
ENG = sqlalchemy.engine.create_engine(URL)
CONN = ENG.connect()

res = pd.read_sql("show databases", CONN)
res

```
# matplotlib.pyplot

## color cycle

```python
cmap = plt.get_cmap("tab10")
plt.plot(data, color=cmap(1))
```

## subplots

```python
fig, ax = plt.subplots(nrows=1, ncols=1, sharex=False, sharey=False, squeeze=True)
```

## Jupyter notebook kernel

```python
conda create --name py3-ml python=3.6
conda install ipykernel

source activate py3-ml # or conda activate py3-ml
python -m ipykernel install --user --name py3-ml
```

## Reload module

```python
# For Python 3.2 and 3.3
import importlib
importlib.reload(module_name)

# For Python 3.4+
import imp
imp.reload(module_name)
```