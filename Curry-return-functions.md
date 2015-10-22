Functions in ramda can return a function, which often will be curried. In Typescript it is not possible to specify multiple return functions. The solution is to define the correct type of this returned function with an interface. This interface allows us to define multiple type definitions, needed to describe the curried return function. 

Example
```typescript
addIndex<T, U>(fn: (f: (item: T) => U, list: T[]) => U[]): (fn: (item: T, idx: number, list?: T[]) => U, list: T[]) => U[];
```