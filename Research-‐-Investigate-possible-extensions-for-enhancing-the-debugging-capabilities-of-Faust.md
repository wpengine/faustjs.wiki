This is a Research document as part of the SPIKE work on https://github.com/wpengine/faustjs/issues/1715

We write down our findings as we go.

## Scope

### Built-in Tools: Investigate the debugging tools provided by Next.js out of the box, such as error reporting, logging, and source map support.

*error.js*: Both Next.js App and Pages allow custom error pages to handle errors. When an unexpected runtime errors in [nested routes](https://nextjs.org/docs/app/building-your-application/routing#nested-routes) then the nearest `error` component will render in the place of that component. Users might have the option to reset or retry rendering this component.

In terms of improving the debugging capabilities of this error component Faust could provide default error components that can be used instead of the build in next.js component. For example:

```
import {Error} from '@faustwp/core';

// page.js
export default function Page({ errorCode, stars }) {
  if (errorCode) {
    return <Error statusCode={errorCode} />
  }
}
```

The idea is that we can use the Faust Error component to log any errors into the Query monitor and provide better context.

[ ] **TODO**: Create Faust Error Component that can report errors in Query Monitor Tool.


## Integration with Developer Tools: Explore how Next.js integrates with popular browser developer tools (e.g., Chrome DevTools)

Next.js generates and utilizes source maps during the build process. These source maps map the minified and transpiled code back to the original source code.

While we don't have anything more to add here, we could improve this experience by providing detailed instructions on how to debug Next.js Apps with Chrome. See example guide here: https://blitzjs.com/docs/troubleshooting#vscode

[ ] **TODO**: Add debugging instructions for VsCode
