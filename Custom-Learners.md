To evaluate custom contextual bandit learners in coba the learner must implement the following interface:

```python
class Learner(ABC):
    """The interface for Learner implementations."""

    @property
    def params(self) -> Dict[str,Any]:
        """The parameters used to initialize the learner. This value is used for documentation/descriptive purposes only."""
        ...

    def predict(self, key: Key, context: Context, actions: Sequence[Action]) -> Tuple[Sequence[float], Optional[Any]]:
        """Predict a distribution over the given actions given a context and actions."""
        ...

    def learn(self, key: Key, context: Context, action: Action, reward: float, probability: float, info: Any) -> Optional[Dict[str,Any]]:
        """Learn from reward feedback given a context, action, reward and the probability of taking said action."""
        ...
```