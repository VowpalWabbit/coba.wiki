If you'd like to test your own contextual bandit learner against a coba benchmark you need to conform to the following interface:

```python
class Learner(ABC):
    """The interface for Learner implementations."""

    @property
    def family(self) -> str:
        """The algorithm family of the learner. This value is used for documentation/descriptive purposes only."""
        ...

    @property
    def params(self) -> Dict[str,Any]:
        """The parameters used to initialize the learner. This value is used for documentation/descriptive purposes only."""
        ...

    def init(self) -> None:
        """An optional initialization method called once after pickling."""        
        pass

    def predict(self, key: Key, context: Context, actions: Sequence[Action]) -> Sequence[float]:
        """Predict a distribution over the given actions given a context and actions."""
        ...

    def learn(self, key: Key, context: Context, action: Action, reward: float, probability: float) -> None:
        """Learn from reward feedback given a context, action, reward and the probability of taking said action."""
        ...
```

There are a few things worth noting in the above interface:
* The `family` and `params` properties will be spread into separate columns in the result Pandas tables. This allows you to create queries based on these during analysis.
* The `key` argument in `predict` and `learn` is a hashable id that is guaranteed to match between `predict` and `learn` for the same interaction. This means you can store any information that you'd like from the predict phase and then look it up again for use in the learn phase via a class level dictionary.
* The `init` method is entirely optional and exists to support learners which may have non "picklable" components. Pickling is a Python technique used during multiprocessing and likely won't effect most users. If you aren't sure if your learner is affected we recommend you ignore this initially and only add it in later if you receive pickling errors during multiprocess execution.