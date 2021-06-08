# The classic for loop
Mostly used when we already know the number of times the loop should run

### Syntax
```js
for ([initialExpression]; [conditionExpression]; [incrementExpression])
  statement
```

### Example
```js
for (let step = 0; step < 5; step++) {
  // Runs 5 times, with values of step 0 through 4.
  console.log('Walking east one step');
}
```

***

# while loop
Use it when you not sure how many times the loop should run

### Syntax
```js
while (condition)
  statement
```

### Example
```js
let i = 0;
while (i < 5) {
  i += 1;
  console.log(i);
} 
```

***


# do...while loop
Similar to while but the loop will run at least once before checking the condition

### Syntax
```js
do
  statement
while (condition);
```

### Example
```js
let i = 0;
do {
  i += 1;
  console.log(i);
} while (i < 5);
```

***

# The Break Keyword
* Use the break statement to terminate a loop, switch, or in conjunction with a labeled statement
* When you use break without a label, it terminates the innermost enclosing while, do-while, for, or switch immediately and transfers control to the following statement

### Example
```js
for (let i = 0; i < a.length; i++) {
  if (a[i] === theValue) {
    break;
  }
}
```

# The for..of loop
Used where we don't care about the index and code is easy to read

### Syntax
```js
for (variable of iterable) {
  statement
}
```

### Example
```js
const iterable = [10, 20, 30];

for (const value of iterable) {
  console.log(value);
}
// 10
// 20
// 30
```

for..of only works with interables hence to use it on objects we need to use Object.keys() or Object.values() methods on object which returns respective array.

# The for..in loop
The for...in statement iterates over all enumerable properties of an object that are keyed by strings (ignoring ones keyed by Symbols), including inherited enumerable properties.

It is not recommended to use with array even though we can use it with array as array is object like data structure.

### Syntax
```js
for (variable in object) {
  statement
}
```

### Example
```js
const object = { a: 1, b: 2, c: 3 };

for (const property in object) {
  console.log(`${property}: ${object[property]}`);
}

// expected output:
// "a: 1"
// "b: 2"
// "c: 3"
```
