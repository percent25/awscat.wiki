Welcome to the awscat wiki!

Requires: java8

# vscode

.vscode/settings.json

```js
{
    "java.configuration.updateBuildConfiguration": "automatic",
    // for running unit tests from within vscode..
    "java.test.config": {
        "env": {
            "AWS_ENDPOINT": "http://localhost:4566" // works
        },
        // "vmArgs": ["-Daws.endpoint=http://localhost:4566"] // works
    },
    // for running java snippets from within vscode..
    "java.debug.settings.vmArgs": "-Daws.endpoint=http://localhost:4566",
}
```
