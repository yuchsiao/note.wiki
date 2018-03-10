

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

#### Index encoding to one-hot encoding

```python
def inds2one_hot(inds, num_classes):
    dims = (inds.shape[0], num_classes)
    one_hot = np.zeros(dims)
    one_hot[range(dims[0]), inds] = 1
    return one_hot

>>> num_classes = 3
>>> inds = np.array([0,1,2,1,2])
>>> one_hot = inds2one_hot(inds, num_classes)

[[ 1.  0.  0.]
 [ 0.  1.  0.]
 [ 0.  0.  1.]
 [ 0.  1.  0.]
 [ 0.  0.  1.]]
```

## MISC

+ Avoid using special values such as `float('inf')` if possible. It is easy to propagate to `nan` and cause unintended issues.