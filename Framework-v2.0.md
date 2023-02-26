## Overview

Over time the Vulkan Samples framework has sharded into multiple frameworks with lots of interdependencies. This has led to slow compile times and hard-to-extend code. Due to the lack of tests, many are reluctant to touch or extend the framework. When a new style of a sample comes about it has become common to add a new type of framework into the repository.

Framework v2.0 aims to:
- Break the framework into multiple components which have a single responsibility
- Allow samples to be compiled independently or together (currently all must be compiled)
- Allow samples to be loaded at runtime (currently launchers can not resolve samples locations and must be packaged with the samples themselves)
- Remove coupling between components (currently everything is coupled and hard to test)
- Not effect current samples development (development of v2.0 should not directly impact any current samples development)

## Development Process

Framework v2.0 will be developed in tandem with the main repository to reduce the risk of incompletion or its effect on current sample development. Once the framework v2.0 has transitioned into a completed state it can be merged into the main branch as a single commit. This will preserve the history of previous development and copyright/credits to authors where the original code was taken.

## Outdated PRs

These PRs must be updated before a request for review can be made

#493 Adds a dynamic sample loader and a port of Vulkan Hello Triangle - This PR was to prove early on that the framework could fulfill its goals

## Closed PRs

#469 Event Channels - Allows the handling of events in a uniform way
#462 VFS - Adds a filesystem wrapper that allows for mounting different filesystem mechanisms to virtual paths
#470 Input Manager - Combines the input management logic in the old framework into a self-contained input manager
#482 Warnings as Errors - Treat all warnings as errors to ensure the new framework is developed to the repositories standards
#485 Event Bus - Acts as a central system where components can subscribe to a central event bus and react to any events which are processed by the bus
#495 Visual Studio Folders - Adds a macro to track source for Visual Studio
#495 Std Filesystem - Adds a `std::filesystem` implementation to the VFS and removes platform independent FS's
#487 Event Pipelines - Built builds on-top of the event system to allow samples to define individual stages to its execution
#506 exceptions - Use exceptions by default over returning errors
#490 Dynamic Runtime Samples - Provide a mechanism to dynamically load and execute samples (adds `sample_main`)
#491 Headless and GLFW window - Adds basic windows for further development
#574 Logging - Adds logging back to the framework
#575 Vulkan Generators - Adds python script to generate Vulkan code

## Open PRs

PRs are listed in the order of review and merging. If you are able to review the framework contributions please follow the order that these PRs are listed

#598 Image Assets - Adds image loaders as a component
#619 Scene Graph + Gltf Loader - Adds an ECS-backed Scene Graph and a GLTF Loader to load a simple model
