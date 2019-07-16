![](https://malcoded.com/static/e93417ad1d5e3f028a4b97554d5f20b1/47484/angular-transfer-state.webp)

# Using IPC in Angular to communicate with the main process

On the angular side, we want to encapsulate that functionality inside of a simple service.

So let’s create a file service using the angular-cli.

```
ng generate service file
```

Now, we need to get the other part of the communication channel. For that, we need an object called ipcRenderer. This object is part of the electron package.

Because we want our application to be able to run without electron (in a browser) as well, we can’t just import electron. That wouldn’t run in a browser.

But we need that object from the electron package, so how do we get that?

## A simple workaround

The solution is a method called require that electron injects into the window object at runtime. With that, we can import the required object.

And because we can check that require-method for null (as it does not exist in the browser window) we are still compatible with the web.

TS | src/app/file.service.ts
---|-----------------------
```ts
import { Injectable } from '@angular/core'
import { IpcRenderer } from 'electron'

@Injectable({
  providedIn: 'root',
})
class FileService {
  private ipc: IpcRenderer

  constructor() {
    if ((<any>window).require) {
      try {
        this.ipc = (<any>window).require('electron').ipcRenderer
      } catch (error) {
        throw error
      }
    } else {
      console.warn('Could not load electron ipc')
    }
  }
}
```