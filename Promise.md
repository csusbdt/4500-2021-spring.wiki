Here's a promise that rejects 50% of the time.

~~~
let promise = new Promise(function(resolve, reject) {
    if (Math.random() < .5) {
        resolve("success");
    } else {
        reject(new Error("failure"));
    }
};
~~~
