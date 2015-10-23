Functions in Ramda can return a function, which often will be curried. In Typescript it is not possible to specify multiple return functions. This leads to the problem that when defining the typing of the returned
function one has to choose between a function that takes all of the remaining arguments (and is thus not
curries) or a function that takes the first arguments and returns a function that takes the rest of the arguments. Bad choice, as both options are needed.

An example is `insert` -- like almost all functions it is curried. Call `A` passes all parameters to `insert`
and the result array is returned. In case `B` `insert` is called with 2 arguments and a function is returned that takes the last argument and then returns the answer of `insert`. In `C` and `D`, `insert` is called with 1 argument and returns a function that can be called in two different ways as it is a binary curried function. In `C` this returned function is called with 2 arguments and returns the result array. In `D` this same returned function is called with 1 argument and returns new curried function.
```typescript
    R.insert(2, 'x', [1,2,3,4]); //=> A
    R.insert(2, 'x')([1,2,3,4]); //=> B
    R.insert(2)('x', [1,2,3,4]); //=> C
    R.insert(2)('x')([1,2,3,4]); //=> D

```
In Typescript you can define only one type of return function, where in case `C` and `D` two types are necessary to describe the returned binary function properly.

A possible solution is to define the returned function with an interface. 
```typescript
    R.insert(index: number, elt: any, list: any[]): any[];
    R.insert(index: number, elt: any): (list: any[]) => any[];
    R.insert(index: number): {
        (elt: any, list: any[]): any[];
        (elt: any): (list: any[]) => any[];
    }
```