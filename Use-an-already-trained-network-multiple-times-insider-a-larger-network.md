Use the [`CloneFunction`](./CloneFunction)`()` operation. 
```
BrainScriptNetworkBuilder = {
        smallnet = BS.Network.Load ("pathToYourModel")
        subnet1 = CloneFunction(smallnet.input, smallnet.output, parameters="learnable" )
        subnet2 = CloneFunction(smallnet.input, smallnet.output, parameters="constant" )
        subnet3 = CloneFunction(smallnet.input, smallnet.output, parameters="shared" )
        subnet4 = CloneFunction(smallnet.input, smallnet.output, parameters="shared" )
        # now use subnet1, subnet2, subnet3, and subnet4 as regular Brainscript functions
    }
```
