
## General

Control gpu card visibility to TF

```python
import os
os.environ["CUDA_VISIBLE_DEVICES"]="0, 1"
```
This will only allow TF to see /gpu:0 and /gpu:1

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
## TensorBoard

Collecting data for TensorBoard is similar to a regular operator. There are currently four types: `audio`, `image`, `scalar`, `histogram`. 
The `tensor_summary` seems not working at this moment (as of v1.1.0).

Tips of using TensorBoard:

+ In graph construction AND after all ops defined
  + Add the ops of interest to summary: `tf.summary.scalar("name", op)`
  + Collect all summaries automatically: `merged = tf.summary.merge_all()`
  + Set up file writer: `file_writer = tf.summary.FileWriter(logdir, tf.get_default_graph())`
+ In session
  + Run `merged` with data feed: `summary_str = sess.run(merged, feed_dict={X: X_batch, y: y_batch})`
  + Add summary to file writer: `file_writer.add_summary(summary_str, current_step_index)`
+ After session
  + `file_writer.close()`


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

## Device

### Restrict memory allocation

By default, Tensorflow allocates memory on all GPUs accessible to it on the same computer, even when the code only uses one card exclusively.
Sometimes it is a convenient design, but more often, one may find it undesirable.

There are two ways to address this issue: 1) restrict the usage to the designated GPUs only and 
2) limit the memory to certain threshold.

The following snippet makes `gpu:0` and `gpu:1` available to Tensorflow. Memory allocation will only happen on these two GPU cards.

```python
os.environ["CUDA_DEVICE_ORDER"] = "PCI_BUS_ID" # so the IDs match nvidia-smi
os.environ["CUDA_VISIBLE_DEVICES"] = "0, 1" # "0, 1" for multiple

```

## Debug

Tensorflow allows to print internal information through `tf.Print`.
`tf.Print` wraps printing info with `tf.op`.
For instance, 

```python
class AttentionWrapper(rnn_cell.RNNCell):    
    def call(self, inputs, state):
        outputs, state = self._cell(inputs, state)
        outputs = tf.Print(outputs, [tf.shape(inputs), tf.shape(states), tf.shape(outputs)])
        return outputs, state
```

When receiving outputs from, say, `dynamic_rnn` being run, Tensorflow then prints the wrapped info: 
`[tf.shape(inputs), tf.shape(states), tf.shape(outputs)]` in terminal (or server side on Jupyter notebook).
