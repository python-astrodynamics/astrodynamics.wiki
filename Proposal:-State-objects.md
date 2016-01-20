## Proposals

### #1: Different classes: `CartesianState`, `KeplerianState`

Pros:
* API more similar to what Orekit does
* Might lead to simpler implementation

Cons:
* Not possible to mix with other concepts for subclasses (e.g.: reference frames)

### #2: Different constructors: `State.from_cartesian`, `State.from_keplerian`

Pros:
* API makes clear that all objects are the same, only instantiation differs
* Can use subclasses for different purposes (e.g.: reference frames `class ECIState(State)`)

Cons:
* Implementation problems:
  - Storing only cartesian vectors may lead to redundant conversions, poliastro 0.3 resorts to accessing to a protected property https://github.com/poliastro/poliastro/blob/v0.3.1/poliastro/twobody/state.py#L123
  - Current implementation in poliastro 0.4 suffers from circular imports and lack of encapsulation https://github.com/poliastro/poliastro/blob/v0.4.2/src/poliastro/twobody/core.py#L381