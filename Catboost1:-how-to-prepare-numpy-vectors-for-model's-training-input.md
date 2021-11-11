For those that are starting the ML voyage these days, it can be confusing the part of the code needed to create, from the CSV dataset, the **Pandas DataFrame** or **NumPy vectors** that will be given as input to the fit() call.

Therefore, I have decided to create a simplified version of the **catboost1 NB**, with few details. 

And, furthermore,  I have decided to create this **wiki** note where I'll try to explain, almost row by row (of code) what I'm doing.

First of all: why NumPy? Well, it's simple, NumPy enables us to quickly manipulate large multi-dimensional vectors. For example, the matrix can be used as input for our model. Almost every ML algorithms can have as input NumPy vectors. An alternative is to use Tensors and it is widely used with TF and PyTorch. But with Catboost and LightGBM we can use NumPy.
Another reason is that it is easy to extract NumPy arrays from Pandas DataFrame.

Therefore, we load the CSV file orcl_attrition.csv, from the Object Storage in a Pandas DataFrame, with the 

`data_orig = read_from_object_storage(prefix=PREFIX, file_name=FILE_NAME)`

then I filter only the columns that I want with:

`data = data_orig[my_columns]`

after, I specify the list of columns identified as categorical in cat_columns

with the call

`data_train, data_test = my_train_test_split(data, frac=FRAC)`

I split the DataFrame in two, one that will be used to train the model and the second one used only to test.

At this point, I need only to separate the features (X) and the target (y) and I want to pack these values in NumPy arrays.

Now, a little complication: some libraries, like Catboost, enable to pass directly Pandas DataFrame, therefore I need only to separate X from y. Others need Numpy array.

Let's see what is needed for Catboost:

since I have the name of the columns in features and target it is easy:

`x_train = data_train[features]`
`y_train = data_train[TARGET]`

`x_test = data_test[features]`
`y_test = data_test[TARGET]`

The remaining steps are needed because:

I need to encode the labels (go from Yes, No to 1,0). For this task I'm using a LabelEncoder from sklern

`# encode labels as 0, 1`
`le = LabelEncoder()`

`# fit the encoder`
`le.fit(y_train.values)`

`# encode train and test`
`y_train = le.transform(y_train.values)`
`y_test = le.transform(y_test.values)`

then, really the last step: Catboost wants the list of indexes identifying which columns are categorical. A very short line of code can do the work

`cat_columns_idxs = [i for i, col in enumerate(x_train.columns) if col in cat_columns]`

That's all for Catboost. We can use x_train and y_train (Pandas Dataframe) directly as input of the fit() method call.

But if you want to extract NumPy arrays? Well really easy

`np_x_train = x_train.values`


