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
