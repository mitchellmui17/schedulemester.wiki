For example, there is a file called ```sum.js``` that contains a function to add two numbers together: 
```
function sum(a, b) {
    return a + b;
}
```
To create a test for this function, first export it using ```module.exports = functionName``` where ```functionName``` is ```sum``` in this case.

To create a test for this file, name the script ```fileName.test.js``` where ```fileName``` is ```sum``` in this example. 

When writing the actual test, there are a variety of options that you can use depending on what exactly you are testing. For this sum function, we want to see that it correctly adds two numbers together. Here, we will test the function, where we ```expect``` that the sum of 1 and 2 ```toBe``` 3.
```
test('sum test', () => {
        expect(sum(1,2)).toBe(3); 
})
```
