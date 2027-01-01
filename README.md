![kingkybel programming banner](assets/banners/profile-banner.svg)

## About

**Welcome to my corner of GitHub.**

I build practical tools, clean C++, and streamlined Python utilities. My philosophy is simple: code should solve real-world problems without the noise.

What started as a teenage fascination has evolved into a career spanning both contract and permanent roles. I’m a lifelong learner who still finds genuine joy in the craft of building software and mastering new techniques.

---

## C++

![C++ themed banner](assets/banners/cpp-banner.svg)

C++ is my core skill, and these repositories serve as both a mental reminder of problems I solved in the past and a showcase of my work.

- [DebugTrace](https://github.com/kingkybel/DebugTrace) - Lightweight tracing helpers to improve debugging and runtime visibility.
- [TypeTraits](https://github.com/kingkybel/TypeTraits) - Reusable type traits and templates for cleaner metaprogramming.
- [PerformanceTimer](https://github.com/kingkybel/PerformanceTimer) - A header-only C++ utility for lightweight scoped performance measurements.
- [ContainerConvert](https://github.com/kingkybel/ContainerConvert) - Utilities for converting and adapting data between STL container types.
- [StringUtilities](https://github.com/kingkybel/StringUtilities) - Practical string helpers for parsing, formatting, and transformation tasks.
- [RingBuffer](https://github.com/kingkybel/RingBuffer) - Header only library for ring-buffers.
- [JsonObject](https://github.com/kingkybel/JsonObject) - A small library focused on creating and working with JSON objects in C++.
- [ThreadUtilities](https://github.com/kingkybel/ThreadUtilities) - Utilities that simplify common threading and concurrency patterns.
- [DirectedGraph](https://github.com/kingkybel/DirectedGraph) - Data structures and logic for working with directed graph models.
- [MessageToObject](https://github.com/kingkybel/MessageToObject) - Generates polymorphic objects from message strings for flexible parsing workflows.
- [FixDecoder](https://github.com/kingkybel/FixDecoder) - Tools for decoding and inspecting FIX messages used in trading systems.
- [FastFuriousTransformation](https://github.com/kingkybel/FastFuriousTransformation) - Lightweight header-only FFT toolkit for embedded-friendly C++ projects. util::FFT implements a Cooley–Tukey radix-2 transform.

### C++ project dependencies

Arrows point from dependencies to the projects that use them. CMakeCommon is shared build tooling used by all the C++ repositories, so it points to the group rather than to each repository individually.

```mermaid
flowchart TD
    CMakeCommon
    CMakeCommon --> CppRepos

    subgraph CppRepos["C++ repositories"]
        DebugTrace
        TypeTraits
        PerformanceTimer
        ContainerConvert
        StringUtilities
        RingBuffer
        JsonObject
        ThreadUtilities
        DirectedGraph
        MessageToObject
        FixDecoder
        FastFuriousTransformation

        TypeTraits --> ContainerConvert
        TypeTraits --> StringUtilities
        ContainerConvert --> StringUtilities
        DebugTrace --> StringUtilities
        TypeTraits --> RingBuffer
        DebugTrace --> RingBuffer
        TypeTraits --> ThreadUtilities
        DebugTrace --> ThreadUtilities
        TypeTraits --> DirectedGraph
        ContainerConvert --> DirectedGraph
        StringUtilities --> DirectedGraph
        DebugTrace --> DirectedGraph
        TypeTraits --> MessageToObject
        DebugTrace --> MessageToObject
        MessageToObject --> FixDecoder
        DebugTrace --> FixDecoder
        DebugTrace --> FastFuriousTransformation
    end
```

---

## CMake

![CMake Common themed banner](assets/banners/cmake-banner.svg)

Build system consistency matters, and this repository captures reusable CMake modules and setup patterns.

- [CMakeCommon](https://github.com/kingkybel/CMakeCommon) - Shared CMake modules and conventions to standardize project setup and build behavior.

---

## DevTools

![DevTools themed banner](assets/banners/devtools-banner.svg)

This section focuses on practical tooling that reduces friction in day-to-day engineering work. Dockerized local webservers that aid running an and displaying standard Linux tools like valgrind, perf, etc.

- [DevTools](https://github.com/kingkybel/DevTools) - Development helper scripts and tools to streamline repetitive workflows.
    - test coverage reports
    - heap analyses
    - ...

---

## Python

![Python themed banner](assets/banners/python-banner.svg)

Python is an additional useful skill I use to aid and accelerate development.

- [PyPIReleaseTool](https://github.com/kingkybel/PyPIReleaseTool) - Tool to build, package and release Python packages to PyPI.
- [PyFundamentals](https://github.com/kingkybel/PyFundamentals) - Foundational Python examples and building blocks for everyday scripting.
- [PyFlashLogger](https://github.com/kingkybel/PyFlashLogger) - A flexible logging utility aimed at quick integration and clear output.
- [PyError](https://github.com/kingkybel/PyError) - Error handling and exception management library for Python. 
- [PyProcess](https://github.com/kingkybel/PyProcess) - Comprehensive Python utility library for file system operations and process management.
- [PyJsonObject](https://github.com/kingkybel/PyJsonObject) - Library for reading and modifying nested JSON values using slash-separated key paths.
- [PyCppPerformance](https://github.com/kingkybel/PyCppPerformance) - Tools for measuring and visualizing C++ performance.
- [Python-utilities](https://github.com/kingkybel/Python-utilities) - Handy utility scripts to speed up repetitive development and automation tasks.

### Python project dependencies

Arrows point from each dependency to the project that uses it. Internal package requirements are mapped to their corresponding repositories; external packages are shown separately.

```mermaid
flowchart TD
    subgraph PythonRepos["Python repositories"]
        PyFundamentals
        PyFlashLogger
        PyError
        PyProcess
        PyJsonObject
        PyCppPerformance
        PyPIReleaseTool
    end

    subgraph PyPIDeps["External packages"]
        colorama["colorama >= 0.4.6"]
        Pygments["Pygments >= 2.19.2"]
        setuptools["setuptools"]
        flask["flask >= 3.0.0"]
        psutil["psutil >= 5.0.0"]
        build["build >= 1.2.2"]
        twine["twine >= 6.1.0"]
    end

    PyFundamentals -->|">= 0.4.0"| PyFlashLogger
    PyFundamentals -->|">= 0.4.4"| PyProcess
    PyFundamentals -->|">= 0.4.6"| PyJsonObject
    PyFundamentals -->|">= 0.4.6"| PyCppPerformance
    PyFlashLogger --> PyError
    PyFlashLogger -->|">= 2.5.0"| PyProcess
    PyFlashLogger -->|">= 2.5.0"| PyJsonObject
    PyFlashLogger -->|">= 2.5.0"| PyCppPerformance
    PyProcess -->|">= 2.0.3"| PyCppPerformance
    PyJsonObject -->|">= 0.2.1"| PyCppPerformance

    colorama --> PyFlashLogger
    Pygments --> PyFlashLogger
    setuptools --> PyFlashLogger
    setuptools --> PyProcess
    setuptools --> PyPIReleaseTool
    flask --> PyCppPerformance
    psutil --> PyProcess
    build --> PyPIReleaseTool
    twine --> PyPIReleaseTool
```

---

## Bash Scripts

![Bash Scripts themed banner](assets/banners/bash-banner.svg)

This section collects practical shell utilities and aliases that speed up repetitive terminal workflows.

- [BashScripts](https://github.com/kingkybel/BashScripts) - Helpful Bash scripts and aliases for day-to-day development tasks.

---

## Ansible

![Ansible themed banner](assets/banners/ansible-banner.svg)

Automation through Ansible helps manage infrastructure as code and maintain consistent server environments.

- [Ansible](https://github.com/kingkybel/Ansible) - Playbooks, roles, and inventory for automated system setup and orchestration.

---

## Tutorials

![Tutorial themed banner](assets/banners/tutorials-banner.svg)

I like to share knowledge through tutorials and practical cheat-sheets.

- [Tutorials](https://github.com/kingkybel/Tutorials) - A growing collection of tutorials I conducted and cheat-sheets I created for quick reference.
