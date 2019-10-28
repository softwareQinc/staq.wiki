Along with a monolithic command line tool for performing passes on QASM code, the build targets of synthewareQ also includes a suite of individual, light-weight command line tools which can be chained together using unix-style _piping_ to perform a range of compilation tasks. This page details the included tools and their usage.

## Overview
The basic workflow with the synthewareQ tool suite is via I/O redirection:
```
cat circuit.qasm | tool1 | tool2 > circuit_out.qasm
```
Each tool accepts openQASM (with [extensions](https://github.com/meamy/synthewareQ/wiki/OpenQASM-extensions)) source code via standard input and outputs openQASM on standard output. The exceptions are the _compiler_ tools, which output source code in the relevant language on standard output.

The tool suite is most useful for composing synthewareQ circuit transformations with external openQASM-based tools in simple shell scripts. Using the tool suite also allows developers to pick-and-choose the particular transformations needed, and by extension the parts of the library to be compiled.

## Shortlist of tools
* desugarer
* inliner
* oracle_synthesizer
* rotation_optimizer
* simplifier
* resource_estimator
* mapper
* quil_compiler
* projectq_compiler
* qsharp_compiler
* cirq_compiler

## Tool descriptions & usage

### Desugaring
[Desugars](https://en.wikipedia.org/wiki/Syntactic_sugar) the openQASM source. Typically this means expanding out gates applied to registers.

***

Usage:
```
./desugarer < FILE.qasm
```
***

Example:
```
OPENQASM 2.0;

qreg a[2];
qreg b[2];
CX a,b;
```
desugars to
```
OPENQASM 2.0;

qreg a[2];
qreg b[2];
CX a[0],b[0];
CX a[1],b[1];
```

### Inlining
Inlines the openQASM source code. By default only non-standard gate declarations are inlined -- that is, declarations from qelib1.inc, including standard Pauli, Clifford, and single qubit gates, are not inlined.

***

Usage:
```
./inliner [OPTIONS] < FILE.qasm
```

Options:

| Option | Description |
| --- | --- |
| `--clear-decls` | Setting this flag will cause the inliner to remove the inlined gate declarations in the source |
| `--inline-stdlib` | Setting this flag will inline *all* gate declarations, including those in qelib1.inc |
| `--ancilla-name STR` | This option sets the name of the ancilla register to hold all [local ancillas](https://github.com/meamy/synthewareQ/wiki/OpenQASM-extensions/#local-ancillas) |

***

Example:
```
OPENQASM 2.0;
include "qelib1.inc";

gate swap x,y {
  cx x,y;
  cx y,x;
  cx x,y;
}

qreg q[2];
swap q[0],q[1];
```
inlines with default arguments to
```
include "qelib1.inc";

gate swap x,y {
  cx x,y;
  cx y,x;
  cx x,y;
}

qreg q[2];
cx q[0],q[1];
cx q[1],q[0];
cx q[0],q[1];
```

### Oracle synthesis
Synthesizes [oracles](https://github.com/meamy/synthewareQ/wiki/OpenQASM-extensions/#oracle-declarations) declared by verilog files. If successful, all oracle declarations in the input file are replaced with regular gate declarations.

***

Usage:
```
./oracle_synthesizer < FILE.qasm
```

***

Example:

### Circuit simplification

### Rotation optimization

### Physical hardware mapping

### Resource estimation

### Compilation

**Quil**

**ProjectQ**

**Q#**

**Cirq**