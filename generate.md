# gapi generate

## Overview

`gapi generate [name]` generates the specified schematic


## Available Schematics:
* controller
* type
* directive
* guard
* module
* provide
* service
* application

## Options
`--dry-run (alias: -d)` 

`--force (alias: -f)`


## Configuration
Default configuration can be set inside `gapi-cli.conf.yml`

```yml
config:
  schematics:
    name: @rxdi/schematics
    dryRun: false
    force: false
```