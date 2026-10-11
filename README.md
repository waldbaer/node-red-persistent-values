# Nodes for user-friendly use of the Node-RED context stores.

[![Platform](https://img.shields.io/badge/platform-Node--RED-red)](https://nodered.org)
[![NPM Version](https://badge.fury.io/js/@waldbaer%2Fnode-red-persistent-values.svg)](https://badge.fury.io/js/@waldbaer%2Fnode-red-persistent-values)
![NPM Downloads](https://img.shields.io/npm/dm/%40waldbaer%2Fnode-red-persistent-values)
[![MIT License](https://img.shields.io/github/license/waldbaer/node-red-persistent-values?style=flat-square)](https://opensource.org/licenses/MIT)
[![GitHub issues open](https://img.shields.io/github/issues/waldbaer/node-red-persistent-values?style=flat-square)](https://github.com/waldbaer/node-red-persistent-values/issues)
[![GitHub Actions](https://github.com/waldbaer/node-red-persistent-values/actions/workflows/test.yml/badge.svg?branch=master)](https://github.com/waldbaer/node-red-persistent-values/actions/workflows/test.yml)
[![Coverage Status](https://coveralls.io/repos/github/waldbaer/node-red-persistent-values/badge.svg?branch=master)](https://coveralls.io/github/waldbaer/node-red-persistent-values?branch=master)

A user-friendly abstraction of the Node-RED context stores.

The idea behind persistent values is the user-friendly abstraction of the Node-RED core
[context functionality](https://nodered.org/docs/user-guide/context).
Instead of using a string name to access the context storage a central configuration node with
all known persistent values is used.

The persistent values itself can then be comfortably accessed with nodes just referencing the central
configuration and the persistent value to be accessed.

Persistent values are typically states, configuration options etc. which shall survive a restart of Node-RED.

# Features

- Central configuration of all known persistent values (states, config options, ...).
  - Dataypes: Bool, Number, String, JSON
  - Default value
  - Scope and Storage type
  - Optional description
- Node to read, write or reset a concrete persistent value referenced via the config.
- Configurable `msg` property for input of new persistent value or output of the current value.
- Configurable `msg` property for output of previous persisted value.
- Append the current persistent value as object attribute to an configurable `msg` property.
- Block further flow processing (no output) if the current value matches with a configured rule.
- Dynamic override of configured command and value with `msg` properties.

# Installation
You can install the nodes using the Node-RED 'Manage palette' in the side bar.


Or run the following command in the root directory of your Node-RED installation

```
npm install @waldbaer/node-red-persistent-values
```
[![NPM](https://nodei.co/npm/@waldbaer/node-red-persistent-values.png?downloads=true)](https://www.npmjs.com/package/@waldbaer/node-red-persistent-values)


# Changelog
Changes can be followed [here](/CHANGELOG.md).

# Usage

## Introduction

1) Add all necessary values to be persisted (states, config options, ...) to one or multiple configuration nodes.

   <img src="doc/images/usage_configuration.png" title="Configuration Node" width="600" />

2) Select the desired configuration and value for read / write operations.

   <img src="doc/images/usage_node_configuration.png" title="Value Node" width="460" />

3) Read, write or collect the persistet values in your flows!

   <img src="doc/images/usage_overview.png" title="Overview" width="800" />


## Examples
Import into Node-RED instance via Node-RED -> Import -> Examples.


# Development

## Setup environment

```
npm install --save-dev
```

### Format / Linter / Tests

```
# Check linter
npm run lint

# Run all tests incl. coverage check
npm run coverage

# Run subset of tests
npm run test -- -g "<filter>"

# Node-RED package verification
npm run node-red-dev-validate
```

### Update dependencies to latest versions

```
# Show outdated dependencies
npm outdated
```
