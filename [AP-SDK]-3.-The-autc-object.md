## The home of the Audiotia SDK. (autc)

The entire SDK is made available in the `autc` object on the plugin scope.  The SDK is loaded uniquely for each plugin session, to prevent the app reaching outside the sandbox.

   Member     |  Description
------------- | -------------
version       | SDK version.
isProduction  | If the plugin is running in a production environment.
sessionId     | The identifier of the current session.
[[http|[AP SDK] 6. HTTP (CORS Bypass)]]          | HTTP networking helper that bypasses cross-origin policies.
settings      | Store and read settings for your plugins.
[[params|[AP-SDK] 5. Parameters]]    | Parameters passed to the plugin.
profile       | Access device id, cloud profile and device type (requires permission).
toast         | Non-obtrusive notifications.
asyncFinish   | Return value for asynchronous plugins.
throwError    | Throw an app level exception.