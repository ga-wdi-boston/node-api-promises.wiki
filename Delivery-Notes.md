Node does not promisify things,
Create promisifying template on the board. 
```js
new Promise((resolve, reject) => { 
    if (false) {
      reject(error);
    }
   resolve(true);
  });
});
```

Looking ahead to: Mongoose documentation doesn't use promises, but we use the promisified versions

Steps:
Use the method that takes the callback.
Create a similarly named wrapper function.
Use the function's signature to determine how promisifying works:
`fs.writeFile(path, data, options, callback)` => `promisifiedWriteFile(path, content, options).then(cb)`

The original callback argument was a specific siganture, so that signature is used in the promise definition as the executor function.

