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

As can be seen above the simulation interface relies on two more interfaces which are equally simple:

```python
```

```python
class Reward:
    "The reward interface."

    def observe(self, choices: Sequence[Tuple[Key,Context,Action]] ) -> Sequence[float]:
        """Given a sequence of interaction keys, contexts, and selected actions return a sequence of reward values."""
        ...
```

```python
class Reward:
    "The reward interface."

    def observe(self, choices: Sequence[Tuple[Key,Context,Action]] ) -> Sequence[float]:
        """Given a sequence of interaction keys, contexts, and selected actions return a sequence of reward values."""
        ...
```



# Referencing a Custom Simulation in a Benchmark File