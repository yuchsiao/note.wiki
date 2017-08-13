
## Variable

### Creation

```python
w = tf.Variable(tf.zeros((2,3)), name='w')  # tf.Variable(tf_or_np_tensor, name='var_name')
```

### Initialization

```python
init = tf.global_variables_initializer()
init = tf.local_variables_initializer()
init = tf.variables_initializer([w])  # init = tf.variables_initializer(var_list)

##Deprecated below
# tf.initialize_all_variables()
# tf.initialize_local_variables()
# tf.initialize_variables([w])

```


