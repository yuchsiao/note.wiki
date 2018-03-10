

## Reshape

#### 1-D vector to 2-D column vector 

```python
>>> a = np.array([1,2,3])
>>> a = a[:, np.newaxis]
[[1]
 [2]
 [3]]
```

#### 2-D row/column vector to 1-D vector

```python
>>> a.flatten()  # flatten according to 'C' order
[1 2 3]
>>> a.squeeze()  # remove all dims with len 1
[1 2 3]
```

#### Index to Subscript

```python
>>> subs = np.unravel_index(inds, dims)
```


