# The classic for loop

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

# do...while loop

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

# while loop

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
