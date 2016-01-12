# Network Description Language (NDL) Macros

You can create a network using the syntax shown in the [NDL Usage Example](./NDL-Usage-Example). However it may get cumbersome when creating deep neural networks with many layers. To alleviate this problem, common definitions can be combined into *Macros*. Macros can be defined as nested calls on a single line, or can be in a more function like syntax as can be seen in the following examples.

Note the following about Macros:

- Parameters used in macros are local to each macro
- Return Value of a macro is returned via the local macro variable that has the same name as the macro. If no such variable found, the last variable in the macro will be returned
- Parameters can be declared within macros
- A macro can call another macro, but the recursion is nor supported
- ```#``` declares a comment line

## Examples

This macro is equivalent to the [Computation section in NDL Usage Example](./NDL-Usage-Example#computation), but fits in one line.
```
RFF(x1, w1, b1)=RectifiedLinear(Plus(Times(w1,x1),b1))
```
----------
This macro is a feed forward computation without the energy function. It shows the alternative format of macros. Semicolons are optional. As specified above the Return Value of a macro is returned via the local macro variable that has the same name as the macro. In this case the ```FF()``` macro return value will be stored in ```FF``` local variable.
```
FF(X1, W1, B1)
{
	T=Times(W1,X1);
    FF=Plus(T, B1);
}
```
----------
This macro shows how parameters can be declared within a macro. It also shows that ```#``` as the first character in line specifies a Comment Line. Finally this example shows that a macro may call another macro (note, that the recursion is not supported).
```
#Base Feed Forward network, includes Bias and weight parameters
BFF(in, rows, cols)
{
	B=Parameter(rows)
	W=Parameter(rows, cols)
    BFF = FF(in, w, b)
}
```
----------
This macro calls the previous macro adding the ```RectifiedLinear()``` energy function for a complete layer.
```
RBFF(input,rowCount,colCount)
{
	F = BFF(input, rowCount, colCount);
	RBFF = RectifiedLinear(F);
}
```
----------
This macro defines a full Top layer, also using the ```BFF``` as the other full layer macro. In this case no variables match the name of the macro, so the SM variable will be used as the return value, since it is the last value defined in the macro.
```
SMBFF(x,r,c, labels)
{
	F = BFF(x,r,c);  
	SM = CrossEntropyWithSoftmax(labels, F)
}
```

## Using Macros
The example below uses all the Macros defined in [Examples](./NDL-Macros#Examples) section. It performs a network definition equivalent to the network presented in [NDL Usage Example](./NDL-Usage-Example) but using macros.

Note how to manage the access to Macro variables. ```ErrorPrediction()``` needs to access the result of the ```FeedForward``` result before the CrossEntropyWithSoftmax() is applied to it. However the needed variable is local to the macro, but can still be accessed via “dot” syntax. The return value of the macro was CE, so to access the local F variable defined in the macro itself, CE.F can be used.  In the single line version of macros, there are no user defined variable names, so this feature cannot be used.