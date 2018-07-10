

# args

```python
def parse_args(args=None):
    parser = argparse.ArgumentParser(
        description="",
        formatter_class=argparse.ArgumentDefaultsHelpFormatter
    )

    parser.add_argument("--type", help = "type (default: %(default)s)", choices=["toto","titi"], default="toto")

    if args is None:
        args = parser.parse_args()
    else:
        args = parser.parse_args(args)
    return args
```

# logging

```python
args = parse_args()

NAME = 'NAME'
LOGGER_NAME = '[{}]'.format(NAME)
ROOT = '.'
PROCESS_START_TIME = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")

formatter = logging.Formatter('%(asctime)s %(name)12s [%(levelname)s]\t%(message)s')
ch = logging.StreamHandler()
ch.setFormatter(formatter)
fh = logging.FileHandler(os.path.join(ROOT, "{}_{}.log".format(NAME, PROCESS_START_TIME)))
fh.setFormatter(formatter)
logger = logging.getLogger(LOGGER_NAME)
logger.setLevel(logging.INFO)
logger.addHandler(ch)
logger.addHandler(fh)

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