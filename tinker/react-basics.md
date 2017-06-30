# Build and run
## what does `npm start` do?
Look at package.json. If there exists `scripts` object and `start` key is in it, it runs the command with `start` key. Otherwise, it runs `server.js`.

## what does `react-scripts` start do?
- It seems I don't need to care about this.
- I just need to know that with `react-scripts start`, it'll run my `index.js` and `index.html`. It builds the JSX syntax into javascript so that it'll execute in browser.

## `Redux` is a library to manage app states
- **reducer** is a pure function. The signature is `newState reducer(oldState=initialState, action)`.