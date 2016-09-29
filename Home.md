# DC/OS SDK Developer Guide

This guide is a work in progress.

# Overview

## Features

## Architecture

## Resources

Javadocs, Github repo

# Introduction

## Offer Cycle

## Plan Execution

## Examples

### Initial Task Launch

### Update Tasks

### Crash Recovery

# Getting Started

Walkthrough of sdk-reference-framework. Complete with diagrams, links to the code, logs examples, API examples

1. Fork sdk-reference-framework as hello-world
2. Build hello-world application
3. Deploy hello-world application
4. Exercise hello-world application

# How to Run Tasks

## Binaries

## Resources
### CPU
### Storage Volumes
#### Mount Volumes
#### Root Volumes
#### Multiple Volumes

## Graceful Task Shutdown

## Setting ulimit and sysctl

# How to Replace Failed Tasks

## Transient Failures
## Permanent Failures
## Manual Repair
## Automated Repair

# How to Update Configuration

## Scaling the Service

## Changing Task Configuration
### With Restart
### Without Restart

## Software Update

# How to Produce Logs

Output to stdout/stderr.

## Accessing Logs
### CLI
### DC/OS UI

# How to Expose Service Health

How to create application health checks that can be exposed via a REST API

# How to write Integration Tests

Shakedown.

# How to Package for Universe

# How to Produce Metrics

- See example [StatsD emitter](https://github.com/dcos/dcos-metrics/tree/master/examples/statsd-emitter)
- Emitted data may include [Datadog Tags](http://docs.datadoghq.com/guides/dogstatsd/#datagram-format)