<p align="center">
  <img src="./assets/brand-animated.svg" width="100%" alt="Neuron organization brand, with the original symbol and NEURON wordmark in animated silver gradients." />
</p>

<p align="center">
  <a href="https://github.com/neuron-runtime/neuron"><img src="./assets/buttons/source.svg" height="52" alt="Source repository" /></a>
  <a href="https://github.com/neuron-runtime/docs"><img src="./assets/buttons/docs.svg" height="52" alt="Documentation repository" /></a>
  <a href="https://github.com/neuron-runtime/neuron/blob/fix/sdk-runtime-durability-hardening/docs/GETTING_STARTED.md"><img src="./assets/buttons/quickstart.svg" height="52" alt="Quickstart guide" /></a>
  <a href="https://github.com/neuron-runtime/neuron/releases"><img src="./assets/buttons/releases.svg" height="52" alt="Releases" /></a>
  <a href="https://github.com/neuron-runtime/neuron/issues"><img src="./assets/buttons/issues.svg" height="52" alt="Issues" /></a>
</p>

<h3 align="center">Build. Connect. Run.</h3>

<p align="center">
  <strong>A runtime for building and operating complex software systems from composable, executable capabilities.</strong>
</p>

Neuron gives software a common composition model. Capabilities expose executable contracts. Assemblies connect those capabilities through explicit relationships. The runtime operates the resulting system without taking ownership of the business logic inside each capability.

A capability can be implemented in a different language or execution environment from the Assembly that uses it. That separation lets teams compose software without forcing every implementation into one framework, process or technology stack.

## The model

### Capability

A Capability is an executable unit with a declared contract. It defines the parameters it accepts and the results it returns. Its implementation may run as a native process, a WebAssembly module, or an in process built in capability supplied by N.O.R.E.

### Assembly

An Assembly defines the capabilities in a system and the relationships between them. Bindings connect inputs to values produced by other capabilities. Conditions can govern execution. Dependencies are derived from the data references in the composition.

An Assembly is the composition. It is not the implementation of the capabilities it connects.

### Capability Runtime

A Capability Runtime provides the machinery needed to execute a capability. Neuron keeps this hosting boundary separate from the logical Assembly. Process and WebAssembly execution are supported today.

### N.O.R.E.

N.O.R.E. is the Neuron Operational Runtime Engine. It plans and operates registered Assemblies, schedules capability execution, manages runtime lifecycles and coordinates the execution boundaries.

## How it fits together

<p align="center">
  <img src="./assets/concept-model.svg" width="100%" alt="Neuron conceptual model showing capability runtimes, independent execution, Assemblies, larger applications and the Neuron Runtime." />
</p>

The Capability Runtime makes an executable capability available. That capability can run independently or become part of an Assembly. The Assembly expresses how capabilities work together and can itself become part of a larger application. The Neuron Runtime executes both independent capabilities and registered Assemblies.

## Composition is explicit

An Assembly is authored as a typed definition or as canonical YAML. TypeScript and YAML are the first class authoring surfaces today. Other languages can participate by producing the canonical Assembly manifest.

The TypeScript SDK makes data relationships visible in the authoring code. A capability that reads a prior result depends on that capability. Two capabilities that read the same earlier result can execute as independent branches. A later capability that consumes both results creates the join.

<p align="center">
  <img src="./assets/assembly-composition.svg" width="100%" alt="TypeScript Assembly authoring beside the derived execution graph, with parallel risk and stock branches joining at dispatch." />
</p>

A minimal TypeScript definition uses the published `@neuronruntime/sdk` package:

```ts
import { Assembly, Capability, string } from "@neuronruntime/sdk";

const sayHello = Capability("say-hello")
  .runtime({ name: "neuron:core:set" })
  .paramsSchema<{ message: string }>()
  .resultSchema({ message: string() });

const manifest = Assembly()
  .paramsSchema<{ message: string }>()
  .resultSchema({ message: string() })
  .withParams((input) =>
    sayHello.withParams({ message: input.message })
  )
  .result({
    message: sayHello.result.message,
  })
  .toManifest();

export default manifest;
```

The project configuration owns Assembly identity such as its name and version. The Assembly source defines the composition and exports its manifest.

## Execution boundaries

The Assembly does not need to know where a capability runs. N.O.R.E. dispatches work through the selected Capability Runtime host.

<p align="center">
  <img src="./assets/runtime-hosts.svg" width="100%" alt="N.O.R.E. scheduling capability executions through native process and WebAssembly WASI hosts." />
</p>

**Process hosting** runs an external capability as an operating system process and communicates through the Neuron capability runtime protocol.

**WebAssembly hosting** runs a WASI module inside the embedded WebAssembly runtime.

The `container` and `remote` runtime types are described in the module design as planned capabilities. They are not presented here as shipped hosting options.

## Build, register and run

Neuron has one user facing Go CLI, named `neuron`. It builds project sources, compiles the canonical Assembly representation, resolves capability runtime requirements, freezes the selected versions and registers the result with N.O.R.E.

<p align="center">
  <img src="./assets/build-execution.svg" width="100%" alt="Neuron Go CLI build and execution lifecycle, from TypeScript or YAML authoring through manifest, compilation, resolution, version freezing, registration, foreground runtime and synchronous execution." />
</p>

Install the Go based `neuron` executable from the [release page](https://github.com/neuron-runtime/neuron/releases), then clone the source repository and prepare its TypeScript SDK dependencies before running the shipped example:

```bash
git clone https://github.com/neuron-runtime/neuron.git
cd neuron
pnpm install
pnpm build:sdk
cd examples/hello
neuron
```

The bare `neuron` command performs the project build and registration, then starts the foreground project runtime. Keep that terminal open. In another terminal, from the same project directory, execute the Assembly:

```bash
cd neuron/examples/hello
neuron run --params '{"name":"World"}'
```

`neuron run` sends a synchronous execution request and prints the Assembly result. It does not stream execution events or return an execution handle. The advanced `neuron instance` commands provide execution inspection, signal delivery and cancellation.

Use `neuron build` when the goal is to build and register without leaving the foreground project runtime running.

## TypeScript SDK and its CLI

The TypeScript package is published as `@neuronruntime/sdk`. It provides typed Assembly authoring, capability definitions, expressions, schema builders and manifest generation.

The package also ships a separate executable named `neuron-sdk`. It is an authoring utility, not the Go project CLI and not a runtime launcher.

Its implemented commands are:

```text
neuron-sdk build
neuron-sdk version
neuron-sdk help
```

The build command accepts `--path` for the project directory, `--entry` for the TypeScript entry file and `--format` for `text` or `json` diagnostics. The default entry is `index.ts`.

```bash
neuron-sdk build --path ./my-system --entry assembly.ts
```

The SDK CLI evaluates the entry file, reads its default manifest export, validates the manifest shape and writes the canonical JSON snapshot to `.neuron/manifest.json`. Validation occurs before the file is written, so an invalid new manifest does not replace a previous valid snapshot.

<p align="center">
  <img src="./assets/typescript-sdk-cli.svg" width="100%" alt="Terminal illustration of the implemented neuron-sdk build and version commands, writing a validated manifest to .neuron/manifest.json." />
</p>

The distinction matters: `neuron-sdk build` creates the TypeScript authoring manifest. The Go `neuron build` command performs the project build and registration pipeline used by N.O.R.E.

## Modules and version resolution

Neuron separates the logical capability from the runtime package that implements it.

**Built in modules** run in process inside N.O.R.E. They are always available and are not downloaded or installed.

**External modules** are packaged Capability Runtimes. The CLI resolves their requirements against configured registries, verifies the package, installs it into the local immutable store and freezes the exact selected version into the build record.

The current registry implementations are `github` and `local`. Version constraints use semantic versioning. A compatible installed version can satisfy a pinned requirement without another download. A floating requirement consults the registry to discover the current best match.

The package manifest describes the module identity, runtime type, entry point, protocol, capabilities and platform artifacts. A declared digest is checked during installation. The module store is separate from the Assembly definition and from the runtime that executes it.

## Waiting and signals

A capability can complete in one invocation or, when the feature is enabled, suspend while waiting for a signal or timer. A later delivery resumes the same logical operation.

<p align="center">
  <img src="./assets/waiting-signals.svg" width="100%" alt="Neuron feature gated wait and resume lifecycle showing a signal or timer delivery, a stable logical operation ID and a new attempt ID." />
</p>

Durable instances reconcile ready dispatch intents, elapsed timer waits and execution deadlines. A resumed or retried invocation receives a fresh attempt ID while retaining its logical operation ID. Signal delivery IDs provide an idempotency boundary.

This is at least once delivery. It is not a guarantee of exactly once external side effects. Capability implementations must use the logical operation ID and delivery ID when deduplicating work.

Waiting and signal resume are additive and feature gated. Non durable instances remain event driven.

## Documentation

The documentation is organized around the implementation and the interfaces used to work with Neuron.

**Getting started**

[Installation and platform support](https://github.com/neuron-runtime/neuron/blob/fix/sdk-runtime-durability-hardening/docs/INSTALLATION.md)

[First Assembly walkthrough](https://github.com/neuron-runtime/neuron/blob/fix/sdk-runtime-durability-hardening/docs/GETTING_STARTED.md)

**Architecture and composition**

[Architecture and execution semantics](https://github.com/neuron-runtime/neuron/blob/fix/sdk-runtime-durability-hardening/docs/ARCHITECTURE.md)

[Assemblies and Capability Runtimes](https://github.com/neuron-runtime/neuron/blob/fix/sdk-runtime-durability-hardening/docs/MODULES.md)

[Built in capability contracts](https://github.com/neuron-runtime/neuron/blob/fix/sdk-runtime-durability-hardening/docs/BUILTINS.md)

**Developer interfaces**

[TypeScript SDK source and guide](https://github.com/neuron-runtime/neuron/tree/fix/sdk-runtime-durability-hardening/packages/assembly-sdks/typescript)

[Go CLI reference](https://github.com/neuron-runtime/neuron/blob/fix/sdk-runtime-durability-hardening/application/README.md)

[Go capability runtime SDK](https://github.com/neuron-runtime/neuron/tree/fix/sdk-runtime-durability-hardening/packages/executor-sdks/golang)

[.NET capability runtime SDK](https://github.com/neuron-runtime/neuron/tree/fix/sdk-runtime-durability-hardening/packages/executor-sdks/dotnet)

[Documentation site source](https://github.com/neuron-runtime/docs)

## Project status

Neuron is under active development. The core model for authoring, manifest validation, compilation, dependency resolution, version freezing, project runtimes and the current process and WebAssembly hosting boundaries is implemented and exercised by the repository test suite.

The public surface continues to evolve. Waiting and signal resume are feature gated. Container and remote hosting remain planned. Check the source repository and release notes for the current state of each capability.

<p align="center">
  <a href="https://github.com/neuron-runtime/neuron"><img src="./assets/buttons/source.svg" height="52" alt="Source repository" /></a>
  <a href="https://github.com/neuron-runtime/docs"><img src="./assets/buttons/docs.svg" height="52" alt="Documentation repository" /></a>
  <a href="https://github.com/neuron-runtime/neuron/releases"><img src="./assets/buttons/releases.svg" height="52" alt="Releases" /></a>
  <a href="https://github.com/neuron-runtime/neuron/issues"><img src="./assets/buttons/issues.svg" height="52" alt="Issues" /></a>
</p>

<p align="center">
  <sub>Neuron · Build. Connect. Run.</sub>
</p>
