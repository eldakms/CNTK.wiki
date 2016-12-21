If I create a model with some input_variable and then later from the trainer, I need the input_variable name, but I only have the model around, how can I introspect to get at the input_variables?

Say for example, you setup my trainer like this:
```python
SetupTrainer():
    input = cntk.input_variable((input_dim),np.float32)
    label = cntk.input_variable((num_output_classes),np.float32)

    # Elided code to set up neural network model and trainer
    return trainer
```

Then later, you needed to introspect to get back the names input and label by using “[arguments](https://www.cntk.ai/pythondocs/graph.html#cntk.ops.functions.Function)”:
```python
# train the model
trainer = SetupTrainer()
trainer.train_minibatch({model.arguments[0]: features, model.arguments[1]: labels})  
```