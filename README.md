# Nefit Easy™ Node-RED Node

> [!WARNING]
> **This node is deprecated and no longer maintained.** There will be no new features or fixes. Existing installs keep working for as long as Bosch's service and your Node-RED version allow.
>
> **Why:** it is built on libraries that are no longer maintained ([`nefit-easy-commands`](https://github.com/robertklep/nefit-easy-commands), [`nefit-easy-core`](https://github.com/robertklep/nefit-easy-core) and the deprecated `node-xmpp-client`).
>
> **Security:** those libraries do not verify the TLS certificate of the Bosch server, so someone who can intercept your network traffic could impersonate it. They also pull in old packages with known vulnerabilities. Take this into account if you keep using the node.
>
> **What to use instead:** with Home Assistant, use [homeassistant-nefit-easy](https://github.com/RaimondB/homeassistant-nefit-easy), which is maintained and does verify the certificate. You can still use its entities in Node-RED through the Home Assistant nodes. There is no direct replacement for Node-RED without Home Assistant.
>
> If you want to take over this node, please [open an issue](https://github.com/RaimondB/node-red-contrib-nefit-easy/issues).

[![NPM Version](https://img.shields.io/npm/v/node-red-contrib-nefit-easy2)](https://www.npmjs.com/package/node-red-contrib-nefit-easy2)
[![NPM Download](https://img.shields.io/npm/dm/node-red-contrib-nefit-easy2)](https://npmjs.org/package/node-red-contrib-nefit-easy2)
[![Build Status](https://github.com/RaimondB/node-red-contrib-nefit-easy/actions/workflows/npm-ci.yml/badge.svg)](https://github.com/RaimondB/node-red-contrib-nefit-easy/actions/workflows/npm-ci.yml)
[![Known Vulnerabilities](https://snyk.io/test/github/RaimondB/node-red-contrib-nefit-easy/badge.svg?targetFile=package.json)](https://snyk.io/test/github/RaimondB/node-red-contrib-nefit-easy?targetFile=package.json)
[![semantic-release](https://img.shields.io/badge/%20%20%F0%9F%93%A6%F0%9F%9A%80-semantic--release-e10079.svg)](https://github.com/semantic-release/semantic-release)

A simple setup to get the current temperature is shown below :
![alt text](images/nefit-easy-flow.PNG "Example flow")

Also see [a number of importable examples in my repository](https://github.com/RaimondB/node-red-contrib-nefit-easy/tree/master/examples).

---
*Pro-Tip* : Be sure to use an external trigger (such as the inject node) to get the latest status. This way you can determine the update speed yourself. However, keep in mind that updating quicker than every 60 seconds will probably result into errors because of limitations of the Nefit API.

---

This Node-RED Node is based on the [Nefit Easy™ commands library build by Robert Klep](https://github.com/robertklep/nefit-easy-commands).
At this link also all usable commands are documented and not repeated here for maintainability.

*Requires Node-RED 4 or later on Node.js 22 or later. This node supports the Node-RED majors that are still active or in maintenance (see the [Node-RED release plan](https://nodered.org/about/releases/)) and the Node.js LTS versions that are not end-of-life. Dropping support for an older version is released as a new major version. CI tests the minimum versions on every pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full policy.*

## Features

* Get Status (all information that is visible in the App, including current Temp.)
* Get Pressure
* Get Location (as set up in App)
* Get Program data (active program, progam1 and program2)
* Get Display boiler statuscode
* Get Actual Supply temperature
* Set temperature
* Set Fireplace Mode (enable or disable)
* Get User Mode (manual or clock operation mode)
* Set User Mode
* Get Gas Usage Data per day
* Get Hot Water Supply (on or off)
* Set Hot Water Supply (on or off)

## Installation

```shell
npm -g i node-red-contrib-nefit-easy2
```
