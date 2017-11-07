# Lambdora Overview
Lambdora is a serverless implementation of the [Fedora Repository API](http://fedora.info/spec/), based on AWS tools (specifically [API Gateway](https://aws.amazon.com/api-gateway/), [Lambda](https://aws.amazon.com/lambda/) and [DynamoDB](https://aws.amazon.com/dynamodb/)). Its name is derived via a combination of Lambda and Fedora.

This project is in active development. **It is not yet production-ready**, as not all features of the Fedora Repository API have been implemented.

## Purpose

The purpose of the Lambdora project was to attempt a serverless implementation of Fedora that could be used by [Hyku](https://wiki.duraspace.org/display/hyku/Hyku+Documentation) and/or hosted Hyku solutions (like [HykuDirect](https://hykudirect.com/)). Therefore, currently, it concentrates on implementation of Fedora API features that are actively used by the [Samvera software platform](https://samvera.org/) (on which Hyku is based).  

If this implementation is found to be of interest to others, it may be plausible to extend it to support all features of the [Fedora Repository API specification](http://fedora.info/spec/).

# Architecture

## Code build/deployment

The code is written in Java, and the build/compilation process is managed by [Gradle](https://gradle.org/). See our [`build.gradle`](https://github.com/duraspace/lambdora/blob/master/build.gradle) file for more info.

The deployment process is entirely managed by the [Serverless.com toolkit](https://serverless.com/). See our [`serverless.yml`](https://github.com/duraspace/lambdora/blob/master/serverless.yml) configuration file for more info. More information on using the Serverless Toolkit + AWS can be found at https://serverless.com/framework/docs/providers/aws/guide/quick-start/

## AWS Architecture

Everything is spun up by the [Serverless.com toolkit](https://serverless.com/). See our [`serverless.yml`](https://github.com/duraspace/lambdora/blob/master/serverless.yml) configuration file.

* API Gateway provides the RESTful API interface
* It sends requests to Lambda functions (written in Java)
* Data sent to Fedora is stored in DynamoDB. Our DynamoDB schema is defined in the serverless.yml config. It is a single table (with two indexes) having 5 columns: `resource_name`, `rdf_triple`, `rdf_subject`, `rdf_predicate`, `rdf_object`

# Build & Deploy

# Testing the Implementation

# Current Status
## What works?
## What doesn't yet work?

