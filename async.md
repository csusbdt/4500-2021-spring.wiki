I came up with the following exercise when reading [async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function).

~~~
// renumber the following to print in the correct order

function resolveAfter2Seconds() {
  console.log('1');
  return new Promise(resolve => {
    console.log('2');
    setTimeout(() => {
      console.log('3');
      resolve('4');
      console.log('5');
    }, 2000);
  });
}

console.log('6');
async function asyncCall() {
  console.log('7');
  const result = await resolveAfter2Seconds();
  console.log("8");
  console.log(result);
  console.log("9");
}
console.log('10');
asyncCall();
console.log('11');
~~~
