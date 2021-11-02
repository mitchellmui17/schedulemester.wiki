
Use ```describe``` to organize your testing and group them properly, while using ```it``` to test individual things inside that group. ```test``` and ```it``` functions the same as well.

Example: 
```
describe('Rectangle class', () => {
  describe('area is calculated when', () => {
    it('sets the width', () => { ... })
    it('sets the height', () => { ... })
  })
})
```

By default, the package.json is set so whenever ```npm test``` is run, Jest will develop the code coverage metrics. If you do not want to see this everytime, remove ```--coverage``` from ```"test": "jest --coverage"```


