A dataset is loaded into the BNN object by calling `self.load(**datafunc())`. The only argument for this method is a function `datafunc()`, and the use of double asterisks `**` is Python syntax to pass the output of `datafunc()` into the method as keyworded arguments (similar to `**kwargs).

A valid loading function `datafunc()` should accept no arguments, and return a dictionary with the following key/value pairs:

- `"dataset_name"`: _String._ Identifier for the dataset.
- `"X_train"`: _torch.Tensor._ Input features of train set. An `(Ntr, Dx)` tensor where `Ntr` is the size of the train set, and `Dx` is the input dimensionality.
- `"Y_train"`: _torch.Tensor._ Output/target of train set. An `(Ntr, Dy)` tensor where `Ntr` is the size of the train set, and `Dy` is the output dimensionality.
- _**[Optional]**_ `"X_test"`: _torch.Tensor._ Input features of test set. An `(Nte, Dx)` tensor where `Nte` is the size of the test set, and `Dx` is the input dimensionality. Define only if you want to run evaluation metrics over the test set.
- _**[Optional]**_ `"Y_test"`: _torch.Tensor._ Output/target of test set. An `(Nte, Dy)` tensor where `Nte` is the size of the test set, and `Dy` is the output dimensionality. Define only if you want to run evaluation metrics over the test set.