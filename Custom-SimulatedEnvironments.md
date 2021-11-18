Creating custom SimulatedEnvironments for use in coba is incredibly easy. Below we'll talk about two pertinent issues:
1. The SimulatedEnvironment interface you need to match for your custom simulation
2. How to make it so you can reference your custom simulation in an Environment definition file

# The SimulatedEnvironment Interface

To create your own simulation you simply need to create a class which conforms to the following interface:

```python
class SimulatedEnvironment:
    """The simulation interface."""

    @property
    def interactions(self) -> Iterable[SimulatedInteraction]:
        """The sequence of interactions in a simulation."""
        ...
```

## Sparse Simulations

If you'd like to implement a simulation with sparse representation all you have to do is use a dictionary to represent your context or action features. On the learner side, if your learner is expecting a fixed sized vector or matrix we recommend you look at sklearn's [FeatureHasher](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.FeatureHasher.html) to convert dictionaries into sparse vectors/matrices of fixed size.

# Referencing a Custom Simulation in a Definition File

Once you've created your custom environment you may want to use it in an environment definition file. To do this you simply need to register your environment with coba. Registering your simulation source with coba can either be done implicitly via a decorator.

## implicit registration
```python
from coba.registry import coba_registry_class

@coba_registry_class("MyCustomSimulation")
class MyCustomSimulation(SimulatedEnvironment):
    ...
```

## explicit registration
```python
from coba.registry import CobaRegistry

class MyCustomSimulation(SimulatedEnvironment):
    ...

CobaRegistry.register("MyCustomSimulation", MyCustomSimulationSource)
```

Once you've registered your class you are free to use it in a definition file.
```json
{
    "environments": [
        ["MyCustomSimulation", { "Take": 300 } ]
    ]
}
```

You can even pass values to your simulation's constructor in one of the following ways:

```json
{
    "environments": [
        [ {"MyCustomSimulation": ["arg1","arg2"] } , { "Take": 300 } ]
    ]
}
```

```json
{
    "environments": [
        [ {"MyCustomSimulation": {"kwargs1":1} } , { "Take": 300 } ]
    ]
}
```

```json
{
    "environments": [
        [ {"MyCustomSimulation": ["arg1","arg2"], "kwargs": { "kwargs1":1 } }, { "Take": 300 } ]
    ]
}
```