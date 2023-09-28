# Overview

There are basically two solutions for hosting a registry service:

1. Manage the metadata only. Such a solution is lightweight and separates the code repo with metadata, as there are already many existing services (i.e., GitHub, etc) offering source code management well. Therefore, we can just focus on managing the metadata and retrieve the source code based on specific fields of it. An example of this solution is vcpkg.
1. Manage the metadata together with code snapshot. Such a solution requires additional storage for code snapshots but will in turn strictly ensure code consistency between publishing to and retrieving back from the registry. Examples of this solution include npm, yarn, etc.

In this section, we here focus on the discussion about the content and format of the metadata. The hosting of the registry service itself is still left as an [open](https://docs.google.com/document/d/1Fy5YxqP616gZ0yfBFKlLHX8fZJdDyE1PmQsV6PrcVaA/edit#heading=h.9umspg3dwhwc).

In practice, we’re also working on creating a PoC of registry service based on [Verdaccio](https://github.com/verdaccio/verdaccio), which is an open-sourced lightweight private npm proxy registry. npm is the world's largest software registry and is widely used among developers to share and manage packages. It provides very mature service and powerful tools for package distribution and dependency management. The proposed Wasm library registry metadata is built on top of npm [package metadata](https://github.com/npm/registry/blob/master/docs/responses/package-metadata.md) to reuse some of its powerful functionalities.

# Metadata

The metadata for the Wasm registry is complementary to npm package metadata. We’ll inherit fields from npm for project basic stats, such as **name, version, description, repository, dependencies, etc.** In addition, we also need customized fields for Wasm registry, describing information needed for a successful build of a library, as well as package configurations required by other libraries that depend on it.
Below is a mockup for Wasm registry metadata, with both fields inherited from npm registry metadata and customized for Wasm registry. Detailed explanations of each field added for Wasm registry are as below.

![10000201000004BB00000800E3B943A46ACD34B8](https://github.com/intel/webinizer/assets/722868/66931fed-a0f0-4a66-b916-2e01b931cb44)

### Field for native library statistics

**nativeLibrary** describes information about the native library that this project ported from. These are useful when we’re resolving dependencies for a project to determine if multiple ports of the same library exist.
* **name**: defines native library name
* **version**: defines native library version

### Field for toolchain statistics

**toolchain** describes a toolchain with the version used for building the library, which will be used to detect if there are possible toolchain conflicts and warn users.

### Fields for building and using the library

**buildTargets** describes different build targets (i.e., static, shared, etc.) and corresponding configurations needed to build and use the library. Each key is the name of a build target, and the corresponding value contains three general fields: **envs**, **buildSteps** and **pkgConfig**.

**envs** defines compiler and linker flags settings via environment variables for build.

**buildSteps** describes the building process in a semantic manner, using an Array of build step. In each build step:
* **command**: defines build command
* **args**: defines arguments for build command
* **cwd**: defines working directory for the command

**pkgConfig** describes the library configurations that could be utilized by other libraries that have dependency on it, and serves similar functionality as the pkg-config tool for native libraries. The configurations include library prefix, compiler and linker flags (-I, -L, -l and other Emscripten options), exported APIs and module runtime methods, etc.
* **prefix**: defines library install prefix
* **cflags**: defines compiler flags to include library header files
* **ldflags**: defines linker flags for searching and accessing library files

