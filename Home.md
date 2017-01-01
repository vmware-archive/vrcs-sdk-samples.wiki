# About the vRealize Code Stream Plug-In SDK Development Guide

The VMware vRealize Code Stream Plug-in SDK Development Guide describes how to use the plug-in Software
Development Kit (SDK) to develop your own plug-ins for use with vRealize Code Stream.

To help you integrate your own customized tasks into vRealize Code Stream, this information describes how
to develop your own plug-ins. It describes the extensibility of vRealize Code Stream for continuous
development and release automation. It shows you how to clone and install the plug-in SDK, and describes
the concepts and procedures to develop your own plug-ins. It describes the tools and examples provided
with the plug-in SDK, and provides instructions to develop your own plug-ins for use with
vRealize Code Stream.

## Intended Audience

This information is intended for developers who write code to integrate customized tasks into
vRealize Code Stream.

## VMware Glossary

VMware provides a glossary of terms that might be unfamiliar to you. For definitions of terms as they are
used in VMware technical documentation, go to [VMware Documentation](http://www.vmware.com/support/pubs).

## Table of Contents

- [1. Introduction](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/1.-Introduction)
    - [Key Concepts and Terminologies](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/1.-Introduction#key-concepts-and-terminologies)
    - [Architecture](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/1.-Introduction#architecture)
    - [Plug-in Lifecycle](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/1.-Introduction#plug-in-lifecycle)
    - [Components of the Plug-In SDK](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/1.-Introduction#components-of-the-plug-in-sdk)
- [2. Use the Plug-In SDK](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/2.-Use-the-Plug-in-SDK)
    - [Prerequisites](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/2.-Use-the-Plug-in-SDK#prerequisites)
    - [Getting Started with the SDK](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/2.-Use-the-Plug-in-SDK#getting-started-with-the-sdk)
    - [SDK Maven Commands Overview](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/2.-Use-the-Plug-in-SDK#sdk-maven-commands-overview)
- [3. Develop your own Plug-in](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/3.-Develop-your-own-Plug-in)
    - [Create a Plug-in Bundle from Maven Archetype](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/3.-Develop-Your-Own-Plug-in#create-a-plug-in-bundle-from-maven-archetype)
    - [Create a Plug-in Bundle from Sample](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/3.-Develop-Your-Own-Plug-in#create-a-plug-in-bundle-from-sample)
    - [Plug-in Bundle Directory Structure](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/3.-Develop-Your-Own-Plug-in#plug-in-bundle-directory-structure)
    - [Understand bundle.yaml](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/3.-Develop-your-own-Plug-in#understand-bundleyaml)
    - [Create DataTypes](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/3.-Develop-Your-Own-Plug-in#create-datatypes)
    - [Create Tiles](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/3.-Develop-Your-Own-Plug-in#create-tiles)
    - [Create Views](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/3.-Develop-Your-Own-Plug-in#create-views)
- [4. Debugging and Troubleshooting](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/4.-Debugging-and-Troubleshooting)
    - [Debug Java Tiles](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/4.-Debugging-and-Troubleshooting#debug-java-tiles)
    - [Debug Views](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/4.-Debugging-and-Troubleshooting#debug-views)
    - [Access Logs](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/4.-Debugging-and-Troubleshooting#access-logs)
- [5. Java APIs](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/5.-Java-APIs)
- [6. JavaScript APIs](https://github.com/vmwaresamples/vrcs-sdk-samples/wiki/6.-JavaScript-APIs)
