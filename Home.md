Welcome to the awscat wiki!

![example workflow](https://github.com/percent25/awscat/actions/workflows/maven.yml/badge.svg)

1. java8
1. https://github.com/localstack/localstack

# install

<pre>
pip3 install https://github.com/percent25/awscat/releases/latest/download/awscat.zip
</pre>

# maven

<pre>
./mvnw compile
</pre>

<pre>
./mvnw test
</pre>

<pre>
./mvnw package
</pre>

<pre>
./mvnw package -DskipTests=true
</pre>

## run all integration tests against localstack

<pre>
./mvnw verify -Plocalstack
</pre>

## run single integration test against localstack

<pre>
./mvnw verify -Plocalstack -Dit.test=awscat.AwsDynamoIT
</pre>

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
