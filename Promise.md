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

promise.then(result => {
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

~~~
