This is a Research document as part of the SPIKE work on https://github.com/wpengine/faustjs/issues/1715

We write down our findings as we go.

## Scope

### Built-in Tools: Investigate the debugging tools provided by Next.js out of the box, such as error reporting, logging, and source map support.

**error.js**: Both Next.js App and Pages allow custom error pages to handle errors. When an unexpected runtime errors in [nested routes](https://nextjs.org/docs/app/building-your-application/routing#nested-routes) then the nearest `error` component will render in the place of that component. Users might have the option to reset or retry rendering this component.

In terms of improving the debugging capabilities of this error component Faust could provide default error components that can be used instead of the build in next.js component. For example:

```js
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

### Integration with Developer Tools: Explore how Next.js integrates with popular browser developer tools (e.g., Chrome DevTools)

#### How to Debug Next.js apps

Next.js generates and utilizes source maps during the build process. These source maps map the minified and transpiled code back to the original source code.

While we don't have anything more to add here, we could improve this experience by providing detailed instructions on how to debug Next.js Apps with Chrome. See example guide here: https://blitzjs.com/docs/troubleshooting#vscode.

React has it's own DevTools in Chrome(https://chromewebstore.google.com/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi) which provide some basic info about the rendered components

[ ] **TODO**: Add debugging instructions for VsCode

#### Node Inspector API

Node allows to interface with the Inspector API programatically. Although the [debugging guide](https://nodejs.org/en/guides/debugging-getting-started) mentions that it uses the `--inspect` flag, there are ways to do this without having to open a new port.

For example with the [inspector](https://github.com/admazely/inspector) package, developers have direct access to the session debugger at runtime. With this context, we can try to programatically attach or detach breakpoints on live running applications via a proxy as long as we know the debugging script location and metadata.

Here is an example usage:

```js
const http = require('http');
const inspector = require('inspector');

// Start the inspector session
const session = new inspector.Session();
session.connect();

// Set up a HTTP server
const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello, World!\n');
});

const PORT = 3000;

// Listen on the specified port
server.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}/`);
});

session.post('Debugger.enable');
session.post('Debugger.setBreakpointsActive', {active: true});

// Pause the script to allow attaching the debugger
session.post('Runtime.runIfWaitingForDebugger', {}, () => {
    console.log('Debugger attached. Setting breakpoints...');
  
    // Set a breakpoint at line 10
    session.post('Debugger.setBreakpoint', {
      location: {
        scriptId: '82',  // Replace with the actual scriptId of the script you aim to debug
        lineNumber: 9,  
        columnNumber: 0,
      },
    }, (error, result) => {
      if (error) {
        console.error('Error setting breakpoint:', error);
      } else {
        console.log('Breakpoint set successfully:', result);
      }
    });
  });

  // Function to handle script pause
const handleScriptPause = async (event) => {
    console.log('Script paused. Reacting to breakpoint...');
  
    // Add your logic to react to the breakpoint
    // For example, you can inspect variables, log messages, etc.

     // Evaluate an expression within the call frame
     const expressionResult = await session.post('Debugger.evaluateOnCallFrame', {
      callFrameId: event.params.callFrames[0].callFrameId,
      expression: 'console.log(res);',
    });

    console.log('Expression evaluated:', expressionResult);
  
    // Resume the script to continue execution
    await session.post('Debugger.resume');
    console.log('Resumed script execution.');
  };
  
// Listen for the Debugger.paused event
session.on('Debugger.paused', handleScriptPause);
```

This is how for example the [google cloud debug node](https://github.com/googleapis/cloud-debug-nodejs) allows for debugging live applications without running the server in debug mode or with the `--inspect` flag.





### Instrumentation capabilities

Next.js allows integrate monitoring and logging tools into your application under the experimental flagset.
It provides a `register` function that can be exported from a instrumentation.ts|js file in the root directory of your project (or inside the src folder if using one). Next.js will then call register whenever a new Next.js server instance is bootstrapped.

The benefits of this call is that it will be tied to the current Next.js server process at runtime and it can be used to initialise objects or services once the serve is started.

There is an example usage of this instrumentation in the [OpenTelemetry example project](https://github.com/vercel/next.js/tree/canary/examples/with-opentelemetry)

Next.js allows for customising the Intrumentation hook as well as mentioned in this [guide](https://nextjs.org/docs/app/building-your-application/optimizing/open-telemetry#testing-your-instrumentation): 

With this we can ideally bootstrap a server or an environment on cold start that can be used to send events and traces for development purposes. See example [here](https://github.com/vercel/opentelemetry-collector-dev-setup)

However if we delve into that space, we have to be careful because user might want to configure their own telemetry collection.

### Apollo Client Query Monitoring

Apollo client can be extended by [custom Links](https://www.apollographql.com/docs/react/api/link/introduction/).

That gives us the possibility of applying logging and instrumentation callbacks in the client. See an [example](https://www.cncf.io/blog/2023/09/28/apollo-link-instrumentation-in-otel/) of how to do that in the following tutorial. 

Other than that, Apollo offers a [DevTool](https://chromewebstore.google.com/detail/apollo-client-devtools/jdkknkkbebbapilgoeccciglkfbmbnfm) integration. Maybe it would be a good idea to enable this by default  on dev mode.

We could for example add a logging Link that can be used to record the various queries on development and display them in the Query Monitor. 

[ ] **TODO**: Set `connectToDevTools: true` Apollo Client config on dev mode.

### Integration with WordPress

#### Via 3rd party Plugins
WordPress has its own plugins that can capture Query information and logs. For example the [Query Monitor](https://wordpress.org/plugins/query-monitor/), [github](https://github.com/johnbillion/query-monitor) which allows debugging of database queries, PHP errors, hooks and actions, block editor blocks, enqueued scripts and stylesheets, HTTP API calls, and more.

However this tools is enabled only on the Admin Side and we are not sure how we can extract the data from there. This would be another investigation effort.

[ ] **TODO**: Investigate how we can access the Query Monitor plugin info from outside WP-Admin.

#### By Instrumenting WordPress

We can instrument common WordPress filters and actions and record specific queries based on the framework usage. There is an example of how the [WordpressInstrumentation](https://github.com/opentelemetry-php/contrib-auto-wordpress/blob/main/src/WordpressInstrumentation.php) works which gives us some ideas. 

This would require WordPress to POST the data to an external service that collects the results.

[ ] **TODO**: Investigate how we can Instrument WordPress for collecting query information.


## Explorable Options

We now explore the possible paths to investigate for enhancing the debugging capabilities of Faust:

#### By Instrumenting Faust using well known OpenTelemetry

**Pros**


**Cons**

#### By developing up a custom Monitor Server that can be used for a Query Monitor Toolbar

**Pros**

**Cons**

