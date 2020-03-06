```
window.$ = jest.fn().mockImplementation(() => {
  return {
    on: jest.fn(),
    modal: jest.fn(),
   }
})
```