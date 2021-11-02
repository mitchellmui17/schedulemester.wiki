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
#### Note: use ```data-testid``` to distinguish from testing identifiers and actual project IDs

For an example test to see if the component actually renders without crashing: 
```
import React from 'react';
import ReactDOM from 'react-dom';
import Button from './../button';

it('renders without crashing', () => {
    const div = document.createElement("div");
    ReactDOM.render(<Button></Button>, div);
});
```

To see if it renders correctly, use React-Testing-Library and Jest:
```
import {render} from '@testing-library/react';
import 'jest-dom/extend-expect';

it("renders button correctly", () => {
	const {getByTestId} = render(<Button label="text"></Button>)
	expect(getByTestId('button')).toHaveTextContent("text")
})
```
For this example, we are seeing if the button has text and renders correctly. 
