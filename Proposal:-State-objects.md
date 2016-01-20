## Proposals

### #1: Different classes: `CartesianState`, `KeplerianState`

### #2: Different constructors: `State.from_cartesian`, `State.from_keplerian`

Pros:
* Can use subclasses for different purposes (e.g.: reference frames `ECIState`)
* API makes clear that all objects are similar

Cons: 