### Required property
```ts
type  Post = {
   title: string
   publishedDate: number
   score: number
}
// the conditional type
type  RatedPost<T> = "score" extends  keyof  T ? T : never
```
https://www.geekabyte.io/2021/06/understanding-magic-behind-utility.html

### [Distributive Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html#distributive-conditional-types)
explains why:
```ts
type Exclude<T, U> = T extends U ? never : T;
```

### Global definition
- for ts-node: https://stackoverflow.com/questions/51610583/ts-node-ignores-d-ts-files-while-tsc-successfully-compiles-the-project