# Overview

A lot of developers have tried to port native projects into Wasm to bring them to the web. When building C/C++ projects, we have tools like [vcpkg](https://vcpkg.io/en/index.html) for acquiring and managing libraries we need for the project. For Node.js projects, we also have mature registry services and powerful CLI tools, such as [npm](https://www.npmjs.com/), to manage different packages.

For ported libraries from native to Wasm, we don’t have such a service providing dedicated registry and package management. Some developers choose to publish the ported libraries to npm (i.e., [FFmpeg](https://www.npmjs.com/package/@ffmpeg/core)), and we also have [Emscripten-ports](https://github.com/emscripten-ports) group on GitHub that holds several Emscripten ported libraries, which could be easily pulled in into Emscripten build through command line options. However, more out there are ported libraries scattered around.

Therefore, we’d like to have a registry for these ported Wasm libraries to gather these great works together and improve their reusability.

## How to reuse ported libraries?

To reuse a ported native library, there are briefly 3 possible ways:

a) Statically link to the main project and build together.

In the case of statically linking with Emscripten, dependent libraries will be linked to the main project to get a standalone application with no external dependencies. Most native build systems work with Emscripten in this way with little or no changes [1]. It usually provides better performance and smaller code size over dynamic  linking, but less flexibility.

b) Pre-built into a Wasm module and dynamically linked to the main project.

In the case of dynamic linking with Emscripten, dependent libraries will be pre-built into Wasm as side modules (-sSIDE_MODULE), whose exports will be imported into the context of main project Wasm module (-sMAIN_MODULE) by JavaScript glue code.

c) Pre-built into a Wasm module following the WebAssembly Component Model[ spec](https://github.com/WebAssembly/component-model) and serves like a microservice.

In this case, modules are dynamically composed at runtime, and they can communicate with other modules in a standard, portable way. The component model provides features such as Wasm Interface Type (WIT), Canonical ABI and module / components linking mechanisms to allow code to be reused without duplication. This is beyond b) to enable the dynamic linking in a more standard way, which requires runtime and toolchain support following the spec as well.

The current Webnizer and this design doc will majorly cover a) and b), and will consider c) in the future when runtime and toolchain support for component model is more mature.
