# BrainScript expressions
This section describes BrainScript expressions in more detail.

In BrainScript, everything is an expression, including the outermost level which is an implied record expression. BrainScript has the following kinds of expressions:
* literals like numbers and strings

* math-like infix and unary operations like `a + b`

* the conditional expression

* function invocations

* records, record-member access

* arrays, array-element access

* function expressions (lambdas)

* built-in C++ object construction

## Concepts
Before describing the individual kinds of expression, first some basic concepts.

### Immediate vs. Deferred Computation
BrainScript knows two kinds of values: *immediate* and *deferred*. Immediate values are computed during the processing of BrainScript, while deferred values are objects that represent nodes in the computation network. The computation network describes the actual computation performed by the CNTK execution engine during training and use of the model.

Immediate values in BrainScript are meant to parameterize the computation. They typically denote tensor dimensions, the number of network layers, a pathname to load a model from, etc. Since BrainScript variables are immutable, immediate values are always constants.

Deferred values arise from the primary purpose of brain scripts: to describe the computation network. The computation network can be seen as a function that is passed to the training or inference routine, which then executes the network function via the CNTK execution engine. Hence, the result of many BrainScript expressions is a computation node in a computation network, rather than an actual value. From the viewpoint of BrainScript, a deferred value is a C++ object that represents a network node, and for example taking the sum of two network nodes creates a new network node that represents the summation operation, which takes the two nodes as inputs.

### Scalars vs. Matrices vs. Tensors
All values in the computation network are numeric *n*-dimensional arrays which we call *tensors*, and *n* denotes the *tensor rank*. Tensor dimensions are explicitly specified for inputs and model parameters; and automatically inferred by operators.

*Matrices* are defined as tensors of rank 2. Column vectors are tensors of rank 1, while row vectors are rank 2. The matrix product is a common operation in neural networks.

Tensors are always deferred values, that is, objects in the deferred computation graph. Any operation that involves a matrix or tensor becomes part of the computation graph that is evaluated during training and inference; tensor *dimensions*, however, are inferred/checked upfront at BS processing time.

Scalars may be either immediate or deferred values. Scalars that parameterize the computation network itself, such as tensor dimensions, must be immediate, i.e. computable at the time of processing the BrainScript. Deferred scalars are rank-1 tensors of dimension `[1]` that are part of the network itself, including learnable scalar parameters such as self-stabilizers, and constants as in `Log (1 + Exp(x))`.

### Dynamic Typing
BrainScript is a dynamically-typed language with an extremely simple type system. Types are checked during processing of BrainScript when a value is used.

Immediate values are numbers, Booleans, strings, records, arrays, functions/lambdas, or CNTK C++ objects. Their types are checked at time of use (for example, the `COND` argument to the `if` statement is verified to be a `Boolean`, and an array element access requires the object to be an array).

All deferred values are tensors. Tensor dimensions are part of their type, which are checked or inferred during processing of BrainScript.

## Expression Types

### Literals
Literals are numeric, Boolean, or string constants. Examples:

* `13`, `42`, `3.1415926538`, `1e30`

* `true`, `false`

* `"my_model.dnn"`

Numeric literals are always double-precision floating point. There is no explicit integer type in BrainScript, although some expressions such as array indices will fail with an error if presented values that are not integers.

### Infix and Unary Operations
BrainScript supports the following operators:

#### Numeric Infix Operators `+`, `-`, `*`, `/`, `.*`
* `+`, `-`, and `*` apply to scalars, matrices, and tensors.

* `.*` denotes an element-wise product. Note for Python users: This is the equivalent of numpy's `*`.

* `/` is only supported for scalars. An element-wise division can be written using built-in `Reciprocal(x)` computes an element-wise `1/x`.

#### Boolean Infix Operators `&&`, `||`
These denote Boolean AND and OR, respectively.

#### String Concatenation (`+`) and Comparison
Strings are concatenated with `+`, as in the expression `LoadModel (dir + "/model.dnn")`.

#### Comparison Operators
The six comparison operators are `<`, `==`, `>`, and their negations `>=`, `!=`, `<=`. They can be applied to all immediate values as expected; their result is a Boolean.

Comparison operators can also be applied to tensors. In that case

#### Unary `-`, `!`
These denote negation and logical negation, respectively. `!` can currently only be used for scalars. Note: Due to a known precedence bug, the unary `-` followed by a function name currently requires an extra pair of parentheses, e.g. `-(f(x))`.

#### Elementwise Operations and Broadcasting 
When applied to matrices/tensors, `+`, `-`, and `.*` are applied element-wise. Matrices/tensors are always deferred computation-graph nodes, never scalars.

All element-wise operations support *broadcasting semantics*. Broadcasting means that any dimension of 1 will automatically repeated to match any dimension.

For example, a row vector of dimension `[1 x N]` can directly be added to a matrix of dimension `[M x N]`. The `1` dimension will automatically repeated `M` times. Further, tensor dimensions are automatically padded with `1` dimensions. For example, it is allowed to add a column vector of dimension `[M]` a `[M x N]` matrix. In this case, the column vector's dimensions are automatically padded to `[M x 1]` to match the rank of the matrix.

Note to Python users: Unlike numpy, broadcasting dimensions are left-aligned.

#### The Matrix-Product Operator `*`
The `A * B` operation has rich semantics for matrices and tensors.

If `A` and `B` are rank-2 or rank-1 tensors, `A * B` will compute the common matrix product.

To compute the matrix product `A^T * B` (with `^T` denoting transposition), you could use `Transpose (A) * B`, but the special function `TransposeTimes (A, B)` is more efficient (there is no efficient version of `A * Transpose (B)`).

If `A` and/or `B` are tensors of higher rank, the `*` operation denotes a generalized matrix product where all but the first dimension of `A` must match with the leading dimensions of `B`, and are interpreted by flattening. For example a matrix product `[I x J x K] * [J x K x L]` gets reinterpreted by reshaping the two tensors to two matrices as `[I x (J * K)] * [(J * K) x L]`, for which the matrix product is defined and yields a result of dimension `[I x L]`. This makes sense if one considers the rows of a weight matrix to be patterns that activation vectors are matched against. The above generalization allows these patterns themselves to be tensors, such as images or running windows of speech features.

It is also possible to have more than one non-matched dimension in `B`, for example `[I x J] * [J x K x L]` is interpreted as this matrix product: `[I x J] * [J x (K * L)]` which yields a result of dimensions `[I x K x L]`. For example, this allows to apply a matrix to all vectors inside a rolling window of `L` speech features of dimension `K`.

If the result of the matrix product should have multiple dimensions (such as arranging a layer's activations as a 2D field), then instead of using the `*` operator, one must say `Times (A, B, outputRank=m)` where `m` is the number of dimensions in which the 'patterns' are arranged, and which are kept in the output. For example, `Times (tensor of dim [I x J x K], tensor of dim [K x L], outputRank=2)` will be interpreted as `[(I * J) x K] * [K x L]` and yield a result of dimensions `[I x J x L]`.

#### The Conditional Operator `if`
Conditionals in BrainScript are expressions, like the C++ `?` operator. The BrainScript syntax is `if COND then TVAL else EVAL`, where `COND` must be an immediate Boolean expression, and the result of the expression is `TVAL` if `COND` is true, and `EVAL` otherwise. The `if` expression is useful for implementing multiple similar flag-parameterized configurations in the same BrainScript, and also for recursion.

#### Function Invocations
BrainScript has two kinds of [functions](./BS-Functions): built-in and user-defined. Examples of built-in functions are `Sigmoid()` and ``. Both kinds are invoked similarly to math and common languages, in the form `f (arg1, arg2, ...)`.

Functions may accept optional parameters. Optional parameters are passed as named parameters, for example `f (arg1, arg2, option1=..., option2=...)`.

Functions can be called recursively:
```
    DNNLayerStack (x, numLayers) =
        if numLayers == 1
        then DNNLayer (x, hiddenDim, featDim)
        else DNNLayer (DNNLayerStack (x, numLayers-1), hiddenDim, hiddenDim)
```
Note how the `if` operator is used to end the recursion.

#### Records and record access
Records are defined as assignments inside angle brackets, for example:
```
    [
        x = 13
        y = x * factorParameter
		f (z) = y + z
    ]
```
Inside the record, record members can be used under their name, like `x` is accessed above in the assignment of `y`. To facilitate recurrent networks, record entries can be declared in *any order*. E.g. `x` could be declared after `y`. Any record member is accessible from any other record member's expression. This is different from, e.g., Python; and similar to F#'s `let rec`. Cyclic references are, however, forbidden, with the special exception of the PastValue() and FutureValue() nodes.

When records are nested (record expressions used inside other records), then record members are looked for in the entire hierarchy of enclosing scopes. In fact, *every* variable assignment is part of a record: The outer level of a BrainScript is an implied record as well. In the above example, `factorParameter` would have to be assigned as a record member of an enclosing scope.

Functions assigned inside a record will capture record members they use. For example, `f()` will capture `y`, which in turn depends on `x` and the externally defined `factorParameter`. `f()` can be passed as a lambda into outside scopes that do not contain or have access to `factorParameter`.

From outside, record members are accessed using the `.` operator. E.g. if we had assigned the above record expression to a variable `r`, then `r.x` would yield the value `13`. The `.` operator does not traverse enclosing scopes: `r.factorParameter` would fail with an error.

#### Arrays and Array Access
BrainScript has an array type. Arrays of at least 2 elements can be declared using the `:` operator. For example, `imageDims` is a 3-dimensional array:
```
    imageDims = (256 : 256 : 3)
    inputFilter = ParameterTensor (imageDims)
```
It is also possible to declare arrays whose values reference each other. For this, one must use the array assignment syntax:
```
    arr[i:i0..i1] = f (i)
```
which constructs an array named `arr` with lower index bound `i0` and upper index bound `i1`, and *initializer expression* `f (i)`. The values of the array are evaluated lazily. That allows the initializer expression for a specific index `i` to access other elements `arr[j]` of the same array, as long as there is no cyclic dependency. For example:
```
    layers[l:1..L] =
        if l == 1
        then DNNLayer (x, hiddenDim, featDim)
        else DNNLayer (layers[l-1], hiddenDim, hiddenDim)
```
Unlike the recursive version of this which we introduced further up, this version access to each individual layer as `layers[i]`.

Only one-dimensional arrays are allowed. Arrays are indexed using `[]`.

Currently there is no way to declare an array of 0 elements. This will be addressed in a future version of CNTK.


#### Function Expressions (Lambdas)
In BrainScript, functions are values. If a function name is used without following parentheses, it will refer to the function itself as an object.
```
    Layer (x, m, n, f) = f (Parameter (m, n) * x + Parameter (n))
    h = Layer (x, 512, 40, Sigmoid)
```
where `Sigmoid` is passed as a function which is used inside `Layer()`.

BrainScript currently does not support partial application or currying. But it can be emulated to some degree by defining new functions that call functions with bound/captured parameters. Continuing the above example:
```
    SigmoidLayer (x, m, n) = Layer (x, m, n, Sigmoid)
```

#### Constructing Built-in C++ CNTK Objects
The special BrainScript operator `new` is used for interfacing with the underlying CNTK C++ objects. It has this form:
```
    new TYPE ARGRECORD
```
where `TYPE` is one of a hard-coded set of the predefined C++ objects exposed to BrainScript, and `ARGRECORD` is a record expression that is passed to the C++ constructor.

All built-in functions are really `new` expressions that construct objects of the CNTK C++ class `ComputationNetwork`.

### Expression Evaluation Semantics
BrainScript expressions are evaluated upon first use. But since the primary purpose of BrainScript is to describe the network, the value of an expression is often a node in a computation graph for deferred computation (as in `W1 * r + b`). Only BrainScript expressions of scalars (e.g. `28*28`) are 'computed' at the time the BrainScript is parsed. Expressions that are never used (e.g. due to a condition) are never evaluated.

#### Purity/Referential Transparency
Although BrainScript has commonalities with functional languages, be aware that BrainScript functions can have one specific side effect: That of instantiating new model parameters. For example, while the expression `2 * sqr(x)` is equivalent to `sqr(x) + sqr(x)`, with `sqr(x) = x*x`, the same is not true for `2 * Parameter(N)` vs. `Parameter(N) + Parameter(N)`.

### Expression Patterns
Below are some common patterns used with BrainScript.

#### Namespaces for Functions
By grouping function assignments into records, one can achieve a form of namespacing. For example:
```
    Layers = [
        Affine (x, m, n) = Parameter (m, n) * x + Parameter (n)
        Sigmoid (x, m, n) = Sigmoid (Affine (x, m, n))
        ReLU (x, m, n) = RectifiedLinear (Affine (x, m, n))
    ]
    # 1-hidden layer MLP
    ce = CrossEntropyWithSoftmax (Layers.Affine (Layers.Sigmoid (feat, 512, 40), 9000, 512))
````

#### Locally scoped variables
Sometimes it is desirable to have locally scoped variables and/or functions for more complex expressions. This can be achieved by enclosing the entire expression in a record, and immediately accessing its result value. For example:
```
    [ x = 13 ; y = x * x ].y
```
will create a 'temporary' record with a member `y` which is immediately read out. This record is 'temporary' since it is not assigned to a variable, and thus its members are not accessible except for `y`.

This pattern is often used for making NN layers with built-in parameters more readable, for example:
```
    Sigmoid (m, n, x) = [
        W = Parameter (m, n, init='uniform')
        b = Parameter (m, 1, init='value', initValue=0)
        h = Sigmoid (W * x + b)
    ].h
```
Here, `h` can be thought of the 'return value' of this function.


### NDLNetworkBuilder (Deprecated)
The early, now deprecated `NDLNetworkBuilder` version implemented a much reduced version of BrainScript. It had the following restrictions:

* No infix syntax. All operators must be invoked through function invocations. E.g. `Plus (Times (W1, r), b1)` instead of `W1 * r + b1`.

* No nested record expressions. There is only one implied outer record.

* No recursive function invocation.

* User-defined functions must be declared in special `load` blocks and cannot nest or have local variables.
