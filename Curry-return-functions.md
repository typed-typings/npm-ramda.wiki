Functions in ramda can return a function, which often will be curried. The correct type of this returned function must be defined using an interface. This interface allows us to define multiple type definitions, needed to describe the curried return function. In Typescript it is not possible to speficy multiple return functions.

Example
```typescript
addIndex<T, U>(fn: (f: (item: T) => U, list: T[]) => U[]): (fn: (item: T, idx: number, list?: T[]) => U, list: T[]) => U[];
```