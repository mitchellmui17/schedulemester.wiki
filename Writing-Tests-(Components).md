To write a test for a React component, the process is very similar. In this example, we will be using a Button component. 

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


Suppose we have the following code for a button component:
```
import React from 'react';
import './button.css';

function Button({label}) {
    return <div data-testid='button' className = 'button-style'> {label} </div>
}

export default Button;
```