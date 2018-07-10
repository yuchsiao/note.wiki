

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