# tpm-crypto-link

Low-level driver and cryptographic framework for securely interfacing with TPM hardware and high-performance computing APIs.

## Description

`tpm-crypto-link` is a comprehensive low-level framework designed for interfacing directly with Trusted Platform Module (TPM) hardware and high-performance computing (HPC) APIs. The repository provides foundational driver components, multi-precision arithmetic libraries, internal state management systems, and cryptographic encapsulation tools necessary for creating secure, robust systems that bridge hardware security with high-speed computation.

This project addresses the critical need for secure, direct communication with underlying hardware while managing complex state and performing specialized mathematical operations required by modern security protocols.

## Features

*   **TPM Interfacing:** Provides low-level drivers (`tpm2_swtpm.c`, `tpm_io_infineon.c`) for direct communication and operational control of TPM hardware, facilitating secure platform measurements and key management.
*   **Cryptographic Framework:** Implements foundational cryptographic routines, including capabilities related to MPCME-KEM operations (`mlkem_encap.c`) and general encryption mechanisms.
*   **System Abstractions:** Includes modular systems for handling communication protocols (`wmbus_drivers.c`), state storage (`style_store.c`), system definitions (`header.c`, `ffighter_logic.c`), and specialized mathematical routines.
*   **High-Performance Arithmetic:** Features dedicated modules for multi-precision arithmetic, allowing for precise handling of large numbers critical in cryptographic and HPC contexts (`multi_precision_arithmetic.c`).
*   **Hardware/Software Binding:** Act as the interface layer between hardware-specific calls (e.g., NV memory/allocation parameters) and the application logic, abstracting complex register and bus interactions.

## Structure Highlights

The repository contains components structured around system drivers, cryptographic operations, and numerical heavy lifting:

*   **TPM Drivers:** Files dedicated to reading/writing TPM and infineon related IO registers.
*   **Cryptography & Hashing:** Implementations for specific cryptographic functions and scheme bindings.
*   **Arithmetic & Core Logic:** Libraries for advanced mathematical operations required by the security and computation modules.
*   **System Interface:** Components handling internal definitions, storage management, bus drivers, and application-specific data handling.

## Setup and Building

`tpm-crypto-link` is a low-level implementation and relies on specialized configurations.

### Prerequisites

You will need a development environment with support for C compilation, and typically access to system headers or specific hardware development tools, depending on the deployment environment. The project structure utilizes standard compilation tools defined by `Cargo.toml` and `pyproject.toml`.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/jbergen182/tpm-crypto-link.git
    cd tpm-crypto-link
    ```

2.  Build the project:
    Compilation requires using the configured build system to compile the C source files. The specific build commands are managed by the project's configuration files.

    *Note: Specific instructions may depend on how the integrated compute APIs and hardware interfaces are configured.*

    ```bash
    # Example generalized compilation (actual command specific to project setup is required)
    # e.g., Make or CMake commands should be executed based on build artifacts described elsewhere.
    ```

This framework is intended for integration into larger security subsystems or high-performance computing kernels.