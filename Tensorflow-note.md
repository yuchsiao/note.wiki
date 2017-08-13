
## Variable

+ Create a variable
  ```
  # tf.Variable({array}, name={name})
  w = tf.Variable(tf.zeros((2,3)), name='w')   
  ```

### Initialization

```
tf.global_variables_initializer()
tf.local_variables_initializer()


tf.variables_initializer([w])
