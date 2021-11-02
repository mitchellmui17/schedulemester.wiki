To write a test for a React component, the process is very similar. In this example, we will be using a Button component. 

Suppose we have the following code for a button component:
```
import React from 'react';
import './button.css';

function Button({label}) {
    return <div data-testid='button' className = 'button-style'> {label} </div>
}

export default Button;
```