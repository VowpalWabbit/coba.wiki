To evaluate custom contextual bandit learners in coba the learner must implement the following interface:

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

    def predict(self, key: Key, context: Context, actions: Sequence[Action]) -> Sequence[float]:
        """Predict a distribution over the given actions given a context and actions."""
        ...

    def learn(self, key: Key, context: Context, action: Action, reward: float, probability: float) -> None:
        """Learn from reward feedback given a context, action, reward and the probability of taking said action."""
        ...
```