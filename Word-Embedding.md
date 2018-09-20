# FastText

* Download binary files [here](https://github.com/facebookresearch/fastText/blob/master/pretrained-vectors.md)

* Convert the model to pickle format for faster model loading

```python
# Load FastText binary model
from gensim.models import FastText
model = FastText.load_fasttext_format("model_file.bin")
# Loading FastText binary takes about 6 mins

# Dump the object using joblib
from sklearn.externals import joblib
joblib.dump(model, "model_file.joblib")
# Dumping takes 1.7 mins
model = joblib.load("model_file.joblib")
# Loading takes 1.5 mins

# Dump the model object using pickle
import pickle
pickle.dump(model, open("model_file.pickle", 'wb'))
# Dumping takes 25 secs
model = pickle.load(open("model_file.pickle", 'rb'))
# Loading takes 17 secs

# Cannot successfully use FastText object's funcs save and load models
```

* Use the model object as `dict`

```python
model['testabc']
# returns a 300-dim numpy array
```

### Reference

* [Load binary](https://radimrehurek.com/gensim/models/fasttext.html#gensim.models.fasttext.FastText.load_fasttext_format)
* [Load vec file](https://radimrehurek.com/gensim/models/keyedvectors.html#gensim.models.keyedvectors.Word2VecKeyedVectors.load_word2vec_format)
* [StackOverflow](https://datascience.stackexchange.com/questions/20071/how-do-i-load-fasttext-pretrained-model-with-gensim)