# ParameterTensor{}

Factory function to create a scalar, vector, matrix, or tensor of learnable parameters.

    ParameterTensor {shape,
                     init='uniform'/*|gaussian*/, initValueScale=1.0, randomSeed=-1,
                     initValue=0.0, initFromFilePath='',
                     learningRateMultiplier=1.0}

### Parameters

* `shape`: shape (dimensions) of parameter as an array. E.g. `(13:42)` to create a matrix with 13 rows and 42 columns. For some operations, dimensions given as 0 are automatically inferred
* `init`: specifies random initialization, e.g. `init='uniform'`. [See below](#random-initialization)
* `initValue`: specifies initialization with a constant value, e.g. `initValue=0`
* `initFromFilePath`: specifies initialization by loading initial values from a file. E.g. `initFromFilePath="my_init_vals.txt"`
* `learningRateMultiplier`: system learning rate will be scaled by this (0 to disable learning)

### Return Value

A tensor of learnable parameters.

### Description

This factory function creates a scalar, vector, matrix or tensor of learnable parameters, that is,
a tensor that is recognized by the `"train"` action as containing parameters
that shall be updated during training.

The values will be initialized, depending on which optional parameter is given, to
* random numbers, if `init` is given;
* a constant if `initValue` is given; or
* a tensor read from an external input file if `initFromFilePath` is given.

To create a scalar, vector, matrix, or tensor with rank>2, pass the following as the `shape` parameter:
* `(1)` for a scalar;
* `(M)` for a column vector with `M` elements;
* `(1:N)` for a row vector with `N` elements. Row vectors are one-row matrices;
* `(M:N)` for a matrix with `N` rows and `I` columns; and
* `(I:J:K...)` for a tensor of arbitrary rank>2 (note: the maximum allowed rank is 12).

A parameter-specific learning-rate factor can be specified by `learningRateMultiplier`.
This factor is multiplied with the actual learning rate when performing parameter updates.
If specified as 0, the parameter will not be updated, it is constant.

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

