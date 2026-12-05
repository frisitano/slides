# System Contract Considerations

## Overview

Ethereum’s system contracts connect execution-layer calls with protocol operations such as validator deposits, withdrawals, consolidations and PQ registration. As these operations evolve across forks, their specifications, execution and upgrade mechanisms deserve a consistent approach.

This note considers three complementary proposals:

- **Executable Python System Contract Specification:** define contract logic centrally in Python using execution-specs, providing a shared reference for understanding, testing and comparing implementations—an EVM-facing counterpart to the Engine API’s centrally specified interface.
- **Native System Contracts:** execute fork-selected handlers directly in client code.
- **Upgradable EVM System Contracts:** execute fork-selected bytecode supplied by the host at a specified address, without storing that bytecode in the account.

Executable specifications can support any of these execution models. The proposals are assessed against deployed EVM system contracts in terms of clarity, maintainability, compatibility and implementation risk.

## Motivation

System contracts and the EL↔CL request interface evolve across forks, so we should provide first-class support for specifying their behavior and managing changes.

System contract definitions are spread across EIP prose and pseudocode, contract sources and execution tests. Several implementations use geas assembly in [`sys-asm`](https://github.com/ethereum/sys-asm), which makes their behavior harder to inspect without familiarity with low-level EVM execution. Although some contracts already have high-level implementations, a centrally maintained executable Python specification would provide a consistent reference for understanding their logic, reviewing changes and checking implementations.

**Contracts introduced or proposed:**

- [EIP-4788](https://eips.ethereum.org/EIPS/eip-4788): beacon block-root contract.
- [EIP-2935](https://eips.ethereum.org/EIPS/eip-2935): historical block-hash contract.
- [EIP-7002](https://eips.ethereum.org/EIPS/eip-7002): execution-triggered withdrawal and exit requests.
- [EIP-7251](https://eips.ethereum.org/EIPS/eip-7251): consolidation requests.
- [EIP-8282](https://eips.ethereum.org/EIPS/eip-8282): builder deposit and exit contracts, including inhibition for replacement.
- [EIP-7804](https://eips.ethereum.org/EIPS/eip-7804): withdrawal-credential update requests.
- [EIP-8148](https://eips.ethereum.org/EIPS/eip-8148): custom withdrawal sweep-threshold requests.
- [EIP-8205](https://eips.ethereum.org/EIPS/eip-8205): withdrawal-credential preregistration.
- [EIP-8483 draft](https://github.com/ethereum/EIPs/blob/d62cd56be2b898ec187d4d215d20c07b052a78bb/EIPS/eip-8483.md): PQ material registration contracts.

**Related changes to integration and processing:**

- [EIP-6110](https://eips.ethereum.org/EIPS/eip-6110): supplies validator deposits from execution-layer deposit logs.
- [EIP-7685](https://eips.ethereum.org/EIPS/eip-7685): general-purpose execution-layer requests.
- [EIP-7709](https://eips.ethereum.org/EIPS/eip-7709): reads `BLOCKHASH` from the history contract’s storage.
- [EIP-8365](https://eips.ethereum.org/EIPS/eip-8365): changes deposit acceptance rules.

These are the principal examples relevant to this note, rather than an exhaustive inventory of system-contract proposals.

## Executable Python System Contract Specification

Define system contract logic as executable Python specifications using the execution-specs framework, maintained in one central repository.

An experimental Python reference is available in [system-contracts](https://github.com/frisitano/system-contracts).

Just as the [Engine API](https://github.com/ethereum/execution-apis) centrally specifies communication between execution and consensus clients, this specification would centrally define protocol operations exposed through EVM calls. The analogy concerns organization and shared understanding; system contracts retain their on-chain call and state semantics.

Each contract’s handlers would explicitly define input validation, cryptographic operations, storage access, outputs and failure behavior. Shared logic could be reused across specifications, giving client teams and reviewers a readable reference for understanding and testing the contracts.

These specifications would be independent of the execution model: they could describe deployed EVM contracts, native handlers or host-supplied EVM bytecode. Shared test fixtures would compare implementations against the reference, including gas accounting, rollback and fork transitions.

For an existing contract, the objective is to make bytecode execution and the corresponding specification function interchangeable under the defined execution context. That equivalence must be demonstrated rather than assumed.

## Native System Contracts

Reserve a protocol-defined address whose operations execute as native client-language handlers, such as Go, Rust or C#. Calls use ordinary ABI function selectors, with the executing fork selecting the active handler for each operation.

No EVM bytecode is deployed at the address. Handler logic can therefore change at a fork without replacing stored account code through an irregular state transition. Storage migrations, where needed, still require explicit rules.

Handlers would follow the executable Python specifications and share ordinary execution-state journaling, so storage changes, logs and value transfers revert consistently on failure. Cryptographic operations and common logic could reuse native implementations.

Each client must reproduce the specified behavior, including gas accounting, errors and historical replay. Shared conformance tests would check agreement across implementations.

## Upgradable EVM System Contracts

Reserve a protocol-defined address, but execute its operations using EVM bytecode supplied by the host rather than deployed in the account. When a call targets the address, the host selects the bytecode defined for the executing fork and runs it through the EVM. Selector-based dispatch can preserve smart contract modularity by identifying both the contract module and the function; the active fork defines the selector-to-module mapping, with selector collisions resolved explicitly.

The bytecode can therefore change between forks without replacing stored account code through an irregular state transition. The address and interface can remain stable, while storage and pending requests follow explicit compatibility or migration rules.

This retains one canonical EVM program across clients and allows existing EVM execution machinery to handle instruction metering and execution. Executable Python specifications and shared fixtures would define and test the expected behavior.

The host-supplied execution context must specify caller identity, value transfer, storage ownership, rollback and gas accounting. Code introspection also needs explicit rules because the executing bytecode is absent from the account’s stored code.

## Comparison

Executable Python specifications can support all three approaches below; they do not require a change to how contracts execute.

| Aspect | Deployed EVM System Contracts | Native System Contracts | Upgradable EVM System Contracts |
| --- | --- | --- | --- |
| Execution | EVM executes bytecode stored in the account | Client executes native handlers | EVM executes fork-selected bytecode supplied by the host |
| Upgrades | Replace stored code through a fork state change, migrate addresses, or use an explicitly designed upgrade mechanism | Change handlers through a protocol fork | Change host-supplied bytecode through a protocol fork |
| Shared implementation | One canonical bytecode program across clients | Each client implements the specified handlers | One canonical bytecode program across clients |
| Cryptography | EVM verifier code or calls to native precompiles | Direct reuse of native cryptographic implementations | EVM verifier code or calls to native precompiles |
| Code reuse | Internal routines and libraries | Shared native functions and libraries | Internal routines and libraries |
| Execution integration | Existing contract execution machinery | Must specify native metering, errors, journaling and tracing | Reuses EVM execution, but needs a precisely defined host-supplied code context |
| Code introspection | Stored bytecode and its hash are observable | No stored handler bytecode; account-code queries do not identify the implementation | Executing bytecode is absent from account state; introspection rules must be specified |
| Migration | Pending requests and state need compatibility rules | Same obligations | Same obligations |

Native handlers enable direct implementation reuse; host-supplied bytecode retains a canonical EVM program while allowing fork-versioned code without account-code replacement.
