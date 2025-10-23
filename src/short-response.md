# Mod 1 Assessment - Short Response Section

Write your responses directly in this file. Follow markdown formatting guidelines.

---

## Section 1: Short Response

## Question 1
### React function error
```javascript
const react = (isReuben) => {
  if (isReuben) {
    let currentStatus = 'Everything is just fine';
  } else {
    let currentStatus = 'Time to panic.'
  }
  
  console.log(currentStatus);
}

react(true);
```

`currentStatus` runs, but you'll get an undefined error afterwards. Instead of `console.log()`, you would instead need to write `return`. Because you want to `return` the new value, `isReuben` is either `true` or `false`.

## Question 2
### Best player object
```javascript
let bestPlayer = { name: "Lebron James" };
let theGOAT = bestPlayer;
bestPlayer.name = "Michael Jordan";
console.log(theGOAT.name);
```
When you run the code you will get:
```javascript
"Michael Jordan"
```
And that is because when you make the new variable named `theGoat`, it is referencing the same object - `bestPlayer`. So whenever changes are made to either variable, the change will happen to the referenced object. In this case, being `bestPlayer`. There is a way to make the object pure, but this code is **NOT** that way.

## Question 3
### Shout out function
```javascript
const theHustler = 'Laisha';

const shoutOut = () => {
  const theHustler = 'Paul';
  console.log(`${theHustler} is the hardest working person in the room.`);
}

shoutOut();
console.log(`${theHustler} is also the hardest working person in the room.`);
```
The following code will log:
```javascript
"Paul is the hardest working person in the room."
"Laisha is also the hardest working person in the room."
```
When making the `shoutOut` function, you are defining a variable named `theHustler`, different from the one outside the function. And you may ask, "ERM, but why Professor Jeffrey??". And that is because whatever is inside the function stays in that function. From my understanding, that's how that works.
```javascript
shoutOut(); // Taking theHustler var already inside the function
console.log(`${theHustler} is also the hardest working person in the room.`); // Taking the already valued theHustler var outside the function
```

## Question 4
### What is the purpose of "rest parameters"?
The "rest parameters" allow code to take in an indefinite number of arguments as an array. 
### How do we turn a parameter into a rest parameter and use them in functions?
We turn a parameter by adding `...` before the argument. An example is:
```javascript
const example = (... ex) => {
};
```
But the function definition has strict syntax restrictions. A function can only have one parameter. When using the "rest parameters", they must be used as the last parameter in the argument. Using `,` after the "rest parameter" will result in a syntax error; it can only be used before. Last but not least, the rest parameter cannot have a default value.

### Illustrate the use of rest parameters by writing a function called `sum` that takes *any* number of integers as arguments and returns their sum.

```javascript
sum(1, 2, 10); // 13
sum(5); // 5
sum(100, 200, 800, 1, 1, 1); // 1103;
```
```javascript
const sum = (...theArgs) => {
  let total = 0;
  for (const arg of theArgs) {
    total += arg;
  }
  return total;
};
console.log(sum(1, 2, 10)); // 13
console.log(sum(5)); // 5
console.log(sum(100, 200, 800, 1, 1, 1)); // 1103
```

## Question 5


## Question 6


## Question 7
### Explain what values will be held by `fruits` and `fruitMinusOne`.

Consider the function `removeLastPurely`. It is a **pure function**.

```javascript
const removeLastPurely = (arr) => {
  const arrCopy = [...arr];
  arrCopy.pop();
  return arrCopy;
}

const fruits = ['apple', 'banana', 'cherry', 'date'];
const fruitsMinusOne = removeLastPurely(fruits);
```
After running the code you will get:
```javascript
[ 'apple', 'banana', 'cherry', 'date' ]
[ 'apple', 'banana', 'cherry' ]
```
It is necessary to make a copy of the array to ensure it remains unchanged within a pure function; otherwise, any changes made to it will be reflected. In the example above, making a copy is helpful to keep track of how many and or what fruits you started with. Then, by making a copy, you can remove what you want to remove or even add to it. Keeping track of how different the copy is from the original.


## Question 8
### What data type(s) would you use to represent a single item in the cart? Why? 
The data types I would use to represent a single item in the cart are the reference type `Object`. Objects are used specifically to keep track of items, also known as the `Key` and the amount, the `value`. The description of the item, the product name, the price, and the quantity available are some examples. 

### What data type(s) would you use to represent the entire shopping cart that holds those items? Why?
The data type I would use to represent the entire shopping cart that holds those items would be `Arrays`. Arrays are used specifically to keep track of a full list of values. In our case, the shopping cart could hold the list of our values, the item itself, and its keys/values. 

### Provide a hard-coded example of a `shoppingCart` with multiple items to support your explanation.


```javascript
// Object data type
const headphones = {
    price: '$200.00',
    brand: 'Sony',
    available: 'Sold out',
    warranty: true
};
const computer = {
    price: '$1000.00',
    brand: 'Apple',
    available: '27',
    warranty: true
};
const portableCharger = {
    price: '$50.00',
    brand: 'Charmast',
    available: '205',
    warranty: false
};

// Array data type
const shoppingCart = [{headphones}, {computer}, {portableCharger}];
```