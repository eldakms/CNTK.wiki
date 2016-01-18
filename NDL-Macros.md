# Network Description Language (NDL) Programming Reference. Functions

Macros are a combination of multiple Functions combined in a block. They can be defined using two techniques.

## Single line nested Macros
Macros defined in a single-line nested fashion look like this:
```
RFF(x1, w1, b1)=RectifiedLinear(Plus(Times(w1,x1),b1))
```
Functions will be called and evaluated from the innermost to the outermost. That is, in the example above Function ```Times(w1,x1)``` will be called first followed by the call of Function ```Plus()``` with the outcome of ```Times(w1,x1)``` call as the first parameter. Finally ```RectifiedLinear()``` is called with the the outcome of ```Plus()``` as the input parameter. Macro is resolved during the first call and the result is stored with the user assigned variable. For instance:
```
RFF-Result=RFF(x1, w1, b1)
```

## Programming block Macros
Another method of defining Macros uses a “programming block” style:
```
FF(X1, W1, B1)
{
	T=Times(W1,X1);
    FF=Plus(T, B1);
}
```
In this case intermediate variables, which are local to the Macro, can be accessed from the outside using the [dot syntax for variables](./NDL-Variables#variable-names-with-dots). 

----------
See additional information about Macros and their usage in  
[[Using NDL Macros]] Section.
