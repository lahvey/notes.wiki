### Required property
```ts
type  Post = {
   title: string
   publishedDate: number
   score: number
}
// the conditional type
type  RatedPost<T> = "score"  extends  keyof  T ? T : never
```
https://www.geekabyte.io/2021/06/understanding-magic-behind-utility.html