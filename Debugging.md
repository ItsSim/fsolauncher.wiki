To debug the application:

## Debugging the renderer process
Uncomment the line in src/main.js:
```js
// Window.openDevTools( { mode: 'detach' } ); 
```

Remember to comment it again when committing to the repo!

This will make the Chrome DevTools popup next time you start the launcher.

## Debugging the main process
I have always used `console.log` to debug the main process. However, there are surely better ways to do this. If you ever figure it out, let me know so I can update this section! 🙂