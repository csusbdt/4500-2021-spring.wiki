Arrow function have _lexical scope_.  See https://wesbos.com/arrow-functions

then takes two arguments, a function that is called when the promise succeeds and another when the promise fails.

~~~
promise.then(
  function(result) {
    console.log(result);
  },
  function(err) {
    console.log(err);
  }
);
~~~

Here's a promise that fails 50% of the time.

~~~
const promise = new Promise(function(resolve, reject) {
    if (Math.random() < .5) {
        resolve("success");
    } else {
        reject(new Error("failure"));
    }
});

promise
    .then(result => console.log(result))
    .catch(e => console.log(e.message));
~~~

Here's a promise that succeeds one second later.

~~~
const promise = new Promise(function(resolve, reject) {
    setTimeout(() => resolve("success"), 1000);
});

promise.then(result => console.log(result));
~~~

Here's an exercise.

~~~
<script>
// renumber to print in the correct order
console.log("1");

const promise = new Promise(function(resolve, reject) {
    console.log("2");
    setTimeout(
        function() {
            console.log("3");
            resolve("4");
            console.log("5");
        },
        1000
    );
    console.log("6");
});

console.log("7");

promise.then(function(result) {
    console.log("8");
    console.log(result);
    console.log("9");
});

console.log("10");
</script>
~~~

The above challenge took me 4 tries to get right.
Here is what I learned from the experiment:

~~~
<script>
console.log("1");

const promise = new Promise(function(resolve, reject) { /*  The function passed into    */
    console.log("2");                                   /*  the Promise constructor     */
    setTimeout(                                         /*  is called when the Promise  */
        function() {                                    /*  constructor runs.           */
            console.log("3");
            resolve("4");      /*  Calling resolve stores the value passed into it with code  */
            console.log("5");  /*  that is scheduled to call the function passed into the     */ 
        },                     /*  then function after the current execution thread stops.    */
        1000
    );
    console.log("6");
});

console.log("7");

promise.then(function(result) {
    console.log("8");
    console.log(result);
    console.log("9");
});

console.log("10");
</script>
~~~

Now, I challenge myself with a new problem:
Remove the call to timeout and try to renumber.

~~~
<script>
// renumber to print in the correct order
console.log("1");

const promise = new Promise(function(resolve, reject) {
    console.log("2");
    resolve("3");
    console.log("4");
});

console.log("5");

promise.then(function(result) {
    console.log("6");
    console.log(result);
    console.log("7");
});

console.log("8");
</script>
~~~

Took me 2 tries to get this one.
I guessed that the then function would immediately run the function passed into it
because the resolve function already ran.
But it turns out that calling resolve results in the same behavior as the timeout code,
namely that the value passed to resolve is held in memory until the current execution thread ends.
After the thread ends, the function passed into then is called with the value passed to resolve.

I agree that code written with Promises is pretty to look at and avoid callback hell 
but I find it much easier to reason about old-fashioned code that uses callbacks.
However I'm going to keep using Promises and async/await syntax.
Over time, I expect that my code reading speed will increase when I start to remember
the details of what happens when.
