Functions in ramda can return a function, which often will be curried. In Typescript it is not possible to specify multiple return functions. The solution is to define the possible types of this returned function with an interface. 

Example
```typescript
addIndex<T, U>(fn: (f: (item: T) => U, list: T[]) => U[]): (fn: (item: T, idx: number, list?: T[]) => U, list: T[]) => U[];
```