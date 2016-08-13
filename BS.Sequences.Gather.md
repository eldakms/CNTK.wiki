BS.Sequences.Gather returns a subsequence of its input based on a mask
```
y = Gather(cond, x)
```
Gather returns the subsequence of those elements x[i] such that cond[i] is True.

Examples
```
ones = ConstantTensor (1, 10)
mask = FoldL (Xor, 1, ones)
range = FoldL (Plus, 0, ones)
evens = Gather(mask, range)
```
should make `evens` contain the values [0,2,4,6,8]