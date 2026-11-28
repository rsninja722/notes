# Typescript

## narrowing

using type checking or guards to gain more information about a variable

- **useful keywords** - `in`, `instanceof`, `typeof`, `as` truthyness

### example

```ts
function printAll(strs: string | string[] | null) {
    if (strs !== null) {
        if (typeof strs === "object") {
            for (const s of strs) { // ts now knows s will be string because strs is string[]
                console.log(s);
            }
        } else if (typeof strs === "string") {
            console.log(strs); // ts now knows strs is a string

        }
    }
}
```

## indexed access types


looking up a specific property on another type

```ts
type Person = { age: number; name: string; alive: boolean };
type Age = Person["age"]; // <- indexed access type
var p:Person = {age:23, name: "safdsf", alive: false};
var a:Age = p.age;
console.log(typeof a) // "number"
```