Creating custom simulations for use in coba is incredibly easy. Below we'll talk about two pertinent issues:
1. The simulation interface you need to match for your custom simulation
2. How to make it so you can reference your custom simulation in a Benchmark file

# The Simulation Interface

To create your own simulation you simply need to create a class which conforms to the following interface:

```python
class Simulation:
    """The simulation interface."""

    @property
    def interactions(self) -> Sequence[Interaction]:
        """The sequence of interactions in a simulation."""
        ...

    @property
    def reward(self) -> Reward:
        """The reward object which can observe rewards for pairs of actions and interaction keys."""
        ...    
```

As can be seen above the simulation interface relies on two more interfaces which are equally simple.

## Interaction Interface

```python
class Interaction:
    """The interaction interface."""

    @property
    def key(self) -> Key:
        """A unique key identifying the interaction."""
        ...

    @property
    def context(self) -> Optional[Context]:
        """The interaction's context description."""
        ...

    @property
    def actions(self) -> Sequence[Action]:
        """The interaction's available actions."""
        ...
```

While we describe Interaction as an interface here in practice we recommend that you use coba's `coba.simulations.Interaction` implementation in your code.

## Reward Interface

```python
class Reward:
    """The reward interface."""

    def observe(self, choices: Sequence[Tuple[Key,Context,Action]] ) -> Sequence[float]:
        """Given a sequence of interaction keys, contexts, and selected actions return a sequence of reward values."""
        ...
```

It might seem a little overkill to define a whole class for rewards so we'd like to briefly explain our two reasons for this:
1. We wanted to support queries on rewards for truly interactive situations where the rewards may not be known in advance.
2. We wanted to support batches of reward queries in case a reward lookup was costly (e.g., having to make an HttpRequest).
3. We wanted our rewards to be Picklable for multiprocess. This ruled alternative implementations such as functional programming which doesn't pickle well.

## Sparse Simulations

If you'd like to implement a simulation with sparse representation we rely on a simple convention. Nothing requires that you follow this, but all out-of-the-box Learners provided by coba assume this. A context with sparse data should have two tuples, the first tuple contains the "column index" for each of the sparse values. The second tuple contains all the values for each "sparse index". We realize this isn't perfect and welcome contributions to improve this functionality.

# Referencing a Custom Simulation in a Benchmark File

Once you've created your custom simulation you'll likely want to use it in a Benchmark configuration file. 

To do this you need to do two things:
1. Wrap your simulation in a source interface (in fact you could even create your custom simulation as a source to begin with)
2. Register your source interface with coba

Wrapping your simulation in a source interface looks like the following:

```python
class MyCustomSimulationSource:
    def read(self) -> Simulation:
        return MyCustomSimulation()
```

Then registering your simulation source with coba can either be done implicitly via a decorator.
```python
from coba.registry import coba_registry_class

@coba_registry_class("MyCustomSimulation")
class MyCustomSimulationSource:
    ...
```

Or it can be registered explicitly using the CobaRegistry.
```python
from coba.registry import CobaRegistry

CobaRegistry.register("MyCustomSimulation", MyCustomSimulationSource)
```

Once you've registered your class you are free to use it in a benchmark configuration file.
```json
{
    "simulations": [
        ["MyCustomSimulationName", { "Take": 300 } ]
    ]
}
```

You can even pass values to your simulation's constructor in one of the following ways:

```json
{
    "simulations": [
        [ {"MyCustomSimulationName": ["arg1","arg2"] } , { "Take": 300 } ]
    ]
}
```

```json
{
    "simulations": [
        [ {"MyCustomSimulationName": {"kwargs1":1} } , { "Take": 300 } ]
    ]
}
```

```json
{
    "simulations": [
        [ {"MyCustomSimulationName": ["arg1","arg2"], "kwargs": { "kwargs1":1 } }, { "Take": 300 } ]
    ]
}
```