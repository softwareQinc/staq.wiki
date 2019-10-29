All of the main functionality of the synthewareQ library is packaged up in a command line executable, `synthewareQ`. In particular, `synthewareQ` provides support for reading in openQASM (`.qasm`) files, performing a series of transformations, and outputting either resource estimates, or the resulting circuit in several common circuit description languages. This page provides details and examples of its usage to perform circuit synthesis, optimization, resource estimation and compilation tasks.

# Overview

# Usage
Usage:
```
./synthewareQ [PASSES/OPTIONS] FILE.qasm
```

## Passes

Passes are individual compiler transformations on the circuit. A pass may be applied any number of times, and the order of passes given via the command line gives the order of their application to the circuit.

| Pass | Description |
| --- | --- |
| `-i,--inline` | Inline all gate applications |
| `-S,--synthesize` | Synthesize oracles into regular gates |
| `-r,--rotation-fold` | Perform a rotation-folding optimization |
| `-s,--simplify` | Perform a gate cancellation optimization |
| `-m,--map-to-device` | Map the circuit onto a physical device |
| `-O1` | Light optimization pass. Equivalent to `-r -s` |
| `-O2` | Heavy optimization pass. Equivalent to `-i -s -r -s` |

## Options

The remaining options control output formats and options for the various transformations. The options are described below

| Option | Description |
| --- | --- |
| `--no-expand-registers` | Disables expansion of gates applied to registers rather than qubits |
| `-o,--output FILE` | Specify a file to write to. Otherwise output will be given on standard out |
| `-f,--format (qasm⎮quil⎮projectq⎮qsharp⎮cirq⎮resources)` | The format to output the circuit in. Resources gives a listing of the resources used in the circuit. Default=`qasm` |
| `-d,--device (rigetti8⎮square9⎮fullycon9)` | The device to map to. Default=`fullycon9` |
| `-l,--layout (linear⎮eager⎮bestfit)` | The algorithm used to generate the initial layout. Default=`linear` |
| `-M,--mapping-alg (swap⎮steiner)` | The algorithm used to map `CX` gates to a device. Default=`swap` |

For more information on the various functions of the compiler, as well as more fine-grain control over passes and transformations, see [the synthewareQ tool suite](https://github.com/meamy/synthewareQ/wiki/The-synthewareQ-tool-suite).