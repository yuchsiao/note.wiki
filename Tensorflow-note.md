
## Variable

### Creation

```python
w = tf.Variable(tf.zeros((2,3)), name='w')  # tf.Variable(tf_np_tensor, name='var_name')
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

### Saving and Restoring

```python
saver = tf.train.Saver(max_to_keep=10)
with tf.Session() as sess:
    sess.run(init)
    for epoch in range(n_epochs):
        if epoch % 100 == 0:
            ##Save a model
            save_path = saver.save(sess, "my_model", global_step=epoch)
     save_path = saver.save(sess, "my_model", global_step=n_epochs)
        
##Restore a model
with tf.Session() as sess:
    saver.restore(sess, "my_model")
    # No var init needed if all vars are restored.
    # If only partially, the rest vars need to be initialized.
```

## Graph

```python
g = tf.get_default_graph()
all_ops = g.get_operations()
```

### Interactive mode

```python
sess = tf.InteractiveSession()
#...
sess.close()

tf.reset_default_graph()
```

### Access an op's graph

```python
x = tf.Variable(1)
x.graph is tf.get_default_graph()
```