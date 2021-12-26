
In order for the source code of the launcher to be cohesive, there are a few rules to follow. Having ESLint installed (it’s already added as a devDependency in `package.json`, so you should) and a formatter enabled should normalize everything when you’re coding.

## Tabs or spaces?
2 Spaces

## Space between parenthesis
```js
  download() {
    return new Promise( ( resolve, reject ) => {
      this.dl.run();
      this.dl.events.on( 'error', () => {} );
      this.dl.events.on( 'end', _fileName => {
        if ( this.dl.hasFailed() ) {
          return reject( global.locale.FSO_NETWORK_ERROR );
        }
        resolve();
      } );
      this.updateDownloadProgress();
    } );
  }
```

