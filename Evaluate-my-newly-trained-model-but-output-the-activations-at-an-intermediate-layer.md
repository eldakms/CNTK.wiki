You could do something like:
```
    BrainScriptNetworkBuilder = {
        network = BS.Network.Load ("pathToYourModel")
        outputNodes = (network.yourIntermediateNode)
    }
```
If `yourIntermediateNode` contains periods (`.`), please replace them with underscores (`_`)
