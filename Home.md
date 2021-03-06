# Gapi CLI

### Overview
The Gapi CLI is a tool to initialize, develop and maintain [Gapi](https://github.com/Stradivario/gapi) applications

### Getting Started

To install Gapi CLI:
```bash
npm install -g @gapi/cli
```
Generating and serving an Gapi project via a development server Create and run a new project:

```bash
gapi new my-project
cd my-project
gapi start
```

Navigate to http://localhost:9000/graphiql. The app will automatically reload if you change any of the source files.

### Running Unit tests and E2E tests
##### Run single test iteration
##### Will take config > test > local configuration inside gapi-cli.conf.yml
```bash
gapi test
```

Tests will execute after starting application and executed via Jest, and it will automatically watch your files for changes. You can run tests a single time via **"gapi test"**.

##### Run tests in watch mode

```bash
gapi test --watch
```

##### Run tests with different environment
###### It will take configuration from gapi-cli.conf.yml 
###### You can extend configurations from APP when you write after environment "extends app/my-environment"

#### Custom testing environments
```yml
config:
  app:
    local: 
      API_PORT: 9000
      API_CERT: ./cert.key
      NODE_ENV: development
      AMQP_HOST: 182.10.0.5
      AMQP_PORT: 5672
      ENDPOINT_TESTING: http://localhost:9000/graphql
      TOKEN_TESTING: ''
    prod: 
      API_PORT: 9000
      API_CERT: ./cert.key
      NODE_ENV: production
      AMQP_HOST: 182.10.0.5
      AMQP_PORT: 5672
      ENDPOINT_TESTING: http://182.10.0.101:9000/graphql
      TOKEN_TESTING: ''
    my-environment: 
      API_PORT: 9000
      API_CERT: ./cert.key
      NODE_ENV: development
      AMQP_HOST: 182.10.0.5
      AMQP_PORT: 5672
      ENDPOINT_TESTING: http://localhost:9000/graphql
      TOKEN_TESTING: ''
  test:
    my-environment: extends app/my-environment
    local: extends app/local
    prod: extends app/prod
    worker:
      API_PORT: 9000
      API_CERT: ./cert.key
      NODE_ENV: production
      AMQP_HOST: 182.10.0.5
      AMQP_PORT: 5672
      ENDPOINT_TESTING: http://182.10.0.101:9000/graphql
      TOKEN_TESTING: ''
```

##### Running with Testing worker environment
```bash
gapi test --worker
```
#### Running with Production environment

```bash
gapi test --prod
```

##### Running with custom enviroment
```bash
gapi test --my-enviroment
```
