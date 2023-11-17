## Conda kernels for Jupyter notebook

### This works for Jupyter 4.4.0

+ Activate conda env
    ```
    $ source activate env
    ```
+ Check which jupyter is available
    ```
    (env)$ which jupyter
    ```
    Likely, it is the system jupyter

+ Install jupyter to your conda env
    ```
    (env)$ conda install jupyter
    ```
+ Install this kernel
    ```
    (env)$ conda install ipykernel
    (env)$ python -m ipykernel install --user --name env --display-name "<your_env_whatever_name)"
    (env)$ python -m ipykernel install
    ```
  The last command is to fix potential problems.

### Pandas

```py
# Show all columns of a DataFrame
pd.set_option('display.max_columns', None)
pd.reset_option(“max_columns”)

# Show full column width.
pd.set_option(“max_colwidth”, None)
pd.reset_option(“max_colwidth”)
```
