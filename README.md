# DDS C++ client

[한국어](README.ko.md) · **English**

> C++20 RTI Connext DDS core with independently generated message modules, static/shared libraries and CMake consumer targets.

![C++](https://img.shields.io/badge/C%2B%2B-20-00599C)
![CMake](https://img.shields.io/badge/build-CMake-064F8C)
![RTI Connext DDS](https://img.shields.io/badge/RTI%20Connext%20DDS-7.3.1-0F6CBD)

This repository is the `DDSCPP/` submodule of [DDSClient](https://github.com/saturnone1/DDSClient). Shared XML definitions, code generators, CLI sources and build helpers are maintained in the parent, so **build from the parent checkout**; a standalone clone does not contain them.

## Features

- Public entry point `<dds_cpp/DdsCpp.hpp>`; static and shared library targets.
- New message schemas produce separate modules, decoupled from the core.
- Connection options select modules, topics, domain and QoS; independent connections own their runtime resources.
- Shutdown exposes bounded cleanup state instead of letting an unresponsive callback block indefinitely.
- In-memory transport (test only), smoke, RTI delivery and consumer tests.

## Structure

```mermaid
flowchart LR
  xml[parent definitions/*.xml] --> gen[generated/ message modules]
  inc[core/include/dds_cpp<br/>public API] --> src[core/src<br/>lifecycle · config · RTI transport]
  gen --> src
  src --> rti[(RTI Connext DDS 7.3.1)]
  cmake[cmake/<br/>module integration + package config] --> consumer[find_package DDSClient]
```

## Build, install, consume

On Windows use PowerShell 7 with CMake, Python, Visual Studio x64 C++ tools and RTI Connext:

```powershell
git clone --recurse-submodules https://github.com/saturnone1/DDSClient.git
cd DDSClient
./build.ps1 -Language Cpp -Target Windows -WithTests -WithCli
cmake --install DDSCPP/build --config Release --prefix DDSCPP/artifacts/install
```

Installed consumers use `find_package(DDSClient CONFIG REQUIRED)`; targets and API are documented in the parent [C++ guide](https://github.com/saturnone1/DDSClient/blob/main/docs/cpp.md), [configuration guide](https://github.com/saturnone1/DDSClient/blob/main/docs/configuration.md) and [architecture guide](https://github.com/saturnone1/DDSClient/blob/main/docs/architecture.md). For Rocky Linux and offline packaging see the parent [build guide](https://github.com/saturnone1/DDSClient/blob/main/docs/build.md).

## Requirements

C++20 compiler, CMake, Python, PowerShell 7, and RTI Connext DDS 7.3.1 (installation files, native libraries and a valid runtime license supplied separately).

## License

No license file is present in this repository, so all rights are reserved by the owner by default. RTI Connext DDS is third-party software under RTI's license.
