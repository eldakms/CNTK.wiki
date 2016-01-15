# Network Description Language (NDL) Programming Reference. Optional Parameters

Optional Parameters are a feature that allows additional parameters to be specified for [Functions](./NDL-Functions) and [Macros](./NDL-Macros). While the optional parameters can be specified for any Function or Macro, they are limited to constant values and the underlying Function must support the passed optional parameters, or there is no effect on the network. When used with a Macro, the Macro will have a local variables defined that matches the optional parameter name and value.

## Parameter initialization







Many [[NDL Functions]] have optional parameters that change the behavior of the function. For example:
```
B0=Parameter(HDim, init=zero)
```
