# ParameterTensor{}

Creates a scalar, vector, matrix, or tensor of learnable parameters.

    ParameterTensor {shape,
                     init='uniform'/*|gaussian*/, initValueScale=1.0, randomSeed=-1,
                     initValue=0.0, initFromFilePath='',
                     learningRateMultiplier=1.0}

### Parameters

* `shape`: shape (dimensions) of parameter as an array. E.g. `(13:42)` to create a matrix with 13 rows and 42 columns
* `init`: specifies random initialization, e.g. `init='uniform'`. [See below](#random-initialization).
* `initValue`: specifies initialization with a constant value, e.g. `initValue=0`
* `initFromFilePath`: specifies initialization by loading initial values from a file. E.g. `initFromFilePath="my_init_vals.txt"`
* `learningRateMultiplier`: system learning rate will be scaled by this (0 to disable learning)

### Return Value

A learnable parameter tensor; that is, a tensor that is recognized by the `"train"` action as containing parameters
that shall be updated during training.

### Description

#### Random initialization

#### Other initialization options

### Examples

# Constant{}

Create a constant tensor.

    Constant {scalarValue, rows = 1, cols = 1}

#### Parameters

### Return Value

### Description

### Examples

