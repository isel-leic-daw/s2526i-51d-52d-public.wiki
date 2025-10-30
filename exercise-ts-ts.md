Consider the following file

```ts
function createElement(
    name: any,
    attributes: any,
    children: any
): HTMLElement {
    throw new Error("TODO")
}

// Valid usages

createElement("div")
createElement("p", null, "Hello World")
createElement("a", {href: "https://www.typescriptlang.org"}, "typescript")
createElement("button", {disabled: true}, "Press me")
createElement("ul", null,
    createElement("li", null, "Item 1"),
    createElement("li", null, "Item 2"),
)
const items = [
    "item 1",
    "item 2",
]
createElement("ul", null,
    ...items.map(item => createElement("li", null, item))
)

// invalid usages
createElement(true)
createElement("a", {foo: 1 })
createElement("a", {}, true)
createElement("a", {}, [true])
````

Use the TypeScrypt Playground to test the type-checking.

1. Change the type of the parameters so that the any type is never used, and:
   * The "valid usages" don’t produce any compiler error.
   * The "invalid usages" produce the expected compiler error.

2. Implement the `createElement` function body.

3. Consider the following type

```ts
type Degree = "LEIC" | "MEIC"
type Student = {
    name: string,
    nbr: number,
    degree: Degree,
}
````

Create the following function, using the createElement function defined above and representing the array of students in a table.

```ts
function render(students: Array<Student>): HTMLElement
```
