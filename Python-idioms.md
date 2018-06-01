

# args

```python
def parse_args(args=None):

    # Automatic default in help
    parser = argparse.ArgumentParser(
        # ... other options ...
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    # Manual default in help but automatic fill-in
    parser.add_argument("--type", default="toto", choices=["toto","titi"],
                              help = "type (default: %(default)s)")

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