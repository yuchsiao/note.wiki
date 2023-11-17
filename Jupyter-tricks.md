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

# Data split
train, validate, test = \
    np.split(df.sample(frac=1, random_state=42), 
    [int(.6*len(df)), int(.8*len(df))])

from sklearn.model_selection import train_test_split
random_state = 49
X_train, X_test, y_train, y_test = train_test_split(
    df_cal, df_cal, test_size=0.5, random_state=random_state
)

# Quantize
new_series = pd.qcut(series, q=4, labels=False)
new_series = pd.qcut(series, bins=10)

# One-hot encoding
df = pd.get_dummies(data=df, prefix='f', columns=[...])

# na processing
df.dropna
df.isnull()
df[srs] = df[srs].fillna(df[srs].median())

# Plot feature importance
def plot_feature_importance(model, top_k):
    feature_importance = model.feature_importances_
    sorted_idx = np.argsort(feature_importance)[-top_k:]
    fig = plt.figure(figsize=(6, 12))
    plt.barh(range(len(sorted_idx)), feature_importance[sorted_idx], align='center')
    plt.yticks(range(len(sorted_idx)), model.feature_names_in_[sorted_idx])
    plt.title('Feature Importance')

# Pair plot
pd.plotting.scatter_matrix(df_lst[['latitude', 'longitude']])

# Sentiment analysis
from transformers import pipeline
sentiment_pipeline = pipeline("sentiment-analysis")

# Precision and Recall

from sklearn.metrics import PrecisionRecallDisplay

display = PrecisionRecallDisplay.from_estimator(
    classifier, X_test, y_test, name="LinearSVC", plot_chance_level=True
)

from sklearn.metrics import (precision_recall_curve,
                             PrecisionRecallDisplay)
precision, recall, _ = precision_recall_curve(y_test, predictions)
disp = PrecisionRecallDisplay(precision=precision, recall=recall)
```
