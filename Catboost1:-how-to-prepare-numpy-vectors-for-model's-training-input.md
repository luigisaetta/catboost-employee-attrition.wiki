For those that are starting the ML voyage in these days, it can be confusing the part of the code needed to create, from the csv dataset, the NumPy vectors that will be given as input to the fit() call.

Therefore, I have decided to create a simplified version of the **catboost1 NB**, with few details. 

And I have decided to create this wiki note where I'll try to explain, almost row by row (of code) what I'm doing.

First of all: why NumPy? Well, it's simple, NumPy enables us to quickly manipulate large multi-dimensional vectors. For example, the matrix can be used as input for our model. Almost every ML algorithms can have as input numpy vectors. An alternative is to use Tensors and it is widely used with TF and PyTorch. But with Catboost and LightGBM we can use numpy.
Another reason is that it is easy to extract NumPy arrays from Pandas DataFrame.

Therefore, we load the CSV file orcl_attrition.csv, from the Object Storage in a Pandas DataFrame, with the 

`data_orig = read_from_object_storage(prefix=PREFIX, file_name=FILE_NAME)`

then I filter only the columns that I want with:

`data = data_orig[my_columns]`

