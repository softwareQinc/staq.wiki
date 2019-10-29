Along with a monolithic command line tool for performing passes on QASM code, the build targets of synthewareQ also includes a suite of individual, light-weight command line tools which can be chained together using unix-style _piping_ to perform a range of compilation tasks. This page details the included tools and their usage.

# Overview
The basic workflow with the synthewareQ tool suite is via I/O redirection:
```
cat circuit.qasm | tool1 | tool2 > circuit_out.qasm
```
Each tool accepts openQASM (with [extensions](https://github.com/meamy/synthewareQ/wiki/OpenQASM-extensions)) source code via standard input and outputs openQASM on standard output. The exceptions are the _compiler_ tools, which output source code in the relevant language on standard output, as well as the resource estimator.

The tool suite is most useful for composing synthewareQ circuit transformations with external openQASM-based tools in simple shell scripts. Using the tool suite also allows developers to pick-and-choose the particular transformations needed, and by extension the parts of the library to be compiled.

# List of tools
* [Desugarer](#desugaring)
* [Inliner](#inlining)
* [Oracle synthesizer](#oracle-synthesis)
* [Simplifier](#circuit-simplification)
* [Rotation optimizer](#rotation-optimization)
* [Mapper](#physical-device-mapping)
* [Resource estimator](#resource-estimation)
* [Quil compiler](#quil)
* [ProjectQ compiler](#projectq)
* [Q# compiler](#q#)
* [Cirq compiler](#cirq)

# Tool descriptions & usage

## Desugaring
[Desugars](https://en.wikipedia.org/wiki/Syntactic_sugar) the openQASM source. Typically this means expanding out gates applied to registers.

***

Usage:
```
./desugarer < FILE.qasm
```
***

Example:
```console
foo@bar$ cat desugar_example.qasm
OPENQASM 2.0;

qreg a[2];
qreg b[2];
CX a,b;

foo@bar$ ./desugar < desugar_example.qasm
OPENQASM 2.0;

qreg a[2];
qreg b[2];
CX a[0],b[0];
CX a[1],b[1];
```

## Inlining
Inlines the openQASM source code. By default only non-standard gate declarations are inlined -- that is, declarations from qelib1.inc, including standard Pauli, Clifford, and single qubit gates, are not inlined.

***

Usage:
```
./inliner [OPTIONS] < FILE.qasm
```

| Option | Description |
| --- | --- |
| `--clear-decls` | Setting this flag will cause the inliner to remove the inlined gate declarations in the source |
| `--inline-stdlib` | Setting this flag will inline *all* gate declarations, including those in qelib1.inc |
| `--ancilla-name STRING` &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | This option sets the name of the ancilla register to hold all [local ancillas](https://github.com/meamy/synthewareQ/wiki/OpenQASM-extensions/#local-ancillas) |

***

Example:
```console
foo@bar$ cat inline_example.qasm
OPENQASM 2.0;
include "qelib1.inc";

gate swap x,y {
  cx x,y;
  cx y,x;
  cx x,y;
}

qreg q[2];
swap q[0],q[1];


foo@bar$ ./inline < inline_example.qasm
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

## Oracle synthesis
Synthesizes [oracles](https://github.com/meamy/synthewareQ/wiki/OpenQASM-extensions/#oracle-declarations) declared by verilog files. If successful, all oracle declarations in the input file are replaced with regular gate declarations.

***

Usage:
```
./oracle_synthesizer < FILE.qasm
```

***

Example:
```console
foo@bar$ cat or.v
module top ( a, b, c );
  input a,b;
  output c;
  assign c = a | b;
endmodule

foo@bar$ cat oracle_example.qasm
OPENQASM 2.0;
include "qelib1.inc";

oracle OR x,y,z { "or.v" }

foo@bar$ ./oracle_synthesizer < oracle_example.qasm
OPENQASM 2.0;
include "qelib1.inc";

gate OR x,y,z { 
  h z;
  cx x,z;
  t z;
  cx y,z;
  t z;
  cx x,z;
  tdg z;
  cx y,z;
  tdg z;
  cx y,x;
  tdg x;
  cx y,x;
  t y;
  tdg x;
  h z;
  cx y,z;
}
```

## Circuit simplification

Applies basic circuit simplifications. In particular, the simplifier cancels adjacent inverse gates.

***

Usage:
```
./simplifier [OPTIONS] < FILE.qasm
```
| Option | Description |
| --- | --- |
| `--no-fixpoint` | Prevents the simplifier from iterating until changes are no longer made |

***

Example:
```console
foo@bar$ cat simplification_example.qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[2];

h q[0];
h q[0];

cx q[0],q[1];
barrier q[1];
cx q[0],q[1];

foo@bar$ ./simplifier < simplification_example.qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[2];

cx q[0],q[1];
barrier q[1];
cx q[0],q[1];
```

## Rotation optimization
Applies an optimization to reduce the number of small-angle rotation gates in all Pauli bases. The optimization in based on _Zhang, F. and Chen, J. [Optimizing T gates in Clifford+T circuit as π/4 rotations around Paulis](https://arxiv.org/abs/1903.12456)_, with extensions to allow arbitrary gates as well as to optimize rotation gates of arbitrary angles.
> Note: the rotation optimizer currently replaces symbolic angle expressions with floating point numbers in merged gates.

***

Usage:
```
./rotation_optimizer [OPTIONS] < FILE.qasm
```
| Option | Description |
| --- | --- |
| `--no-phase-correction` &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Disables the phase correction for the global phase added in some cases by the algorithm |

***

Example:
```console
foo@bar$ cat rotation_example.qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[3];

t q[0];
t q[0];

rx(pi/4) q[1];
h q[1];
rz(pi/4) q[1];
h q[1];

t q[2];
x q[2];
t q[2];
x q[2];

foo@bar$ ./rotation_optimizer < rotation_example.qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[2];

s q[0];

h q[1];
rz(1.5708) q[1];
h q[1];

x q[2];
h q[2];
s q[2];
h q[2];
s q[2];
h q[2];
s q[2];
x q[2];
```

## Physical device mapping
The mapper rewrites the input circuit to fit the constraints of a particular physical device. Physical devices are defined by a number of qubits and a connectivity map giving the available qubit-qubit couplings. Optionally, devices may give average fidelities of single qubit gates on each qubit, and an average fidelity of each coupling.

Given a particular device, the mapper generates an initial _layout_ of the circuit onto the physical hardware by selecting which physical qubit each logical qubit is mapped to. Then the circuit is rewritten so that all `CX` gates are between coupled qubits (with the correct direction).

> Note: The mapper also fully inlines circuits to the builtin `U`, `CX` gate set
> Hint: At present, devices are hard-coded into the executable. New devices can be added by creating [`mapping::device`](https://github.com/meamy/synthewareQ/master/include/mapping/device.hpp) objects and recompiling

***

Usage:
```
./mapper [OPTIONS] < FILE.qasm
```
| Option | Description |
| --- | --- |
| `-d (square9⎮fullycon9⎮rigetti8)` &nbsp; &nbsp;  | Device to map the circuit onto (default=fullycon9) |
| `-l (linear⎮eager⎮bestfit)` | Algorithm used to generate an initial layout (default=linear) |
| `-m (swap⎮steiner)` | Algorithm used to perform `CX` mapping (default=swap) |

***

Example:
```console
foo@bar$ cat mapping_example.qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg x[5];
qreg y[4];

cx x[0],y[0];
cx x[1],y[1];
cx x[2],y[2];
cx x[3],y[3];
cx x[4],y[0];

foo@bar$ ./mapper -d square9 -l eager -m swap < mapper_example.qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg q[9];

cx q[0],q[1];
cx q[2],q[3];
cx q[4],q[5];
cx q[6],q[7];
cx q[8],q[3];
cx q[3],q[8];
cx q[8],q[3];
cx q[3],q[2];
cx q[2],q[3];
cx q[3],q[2];
cx q[2],q[1];
```

## Resource estimation

The resource estimator takes a QASM circuit and prints out circuit statistics, notably the number of bits/qubits, the number of each type of gate and the circuit depth. By default, all gates declared in qelib1.inc are considered atomic and are not decomposed into lower-level gates (i.e. `U` and `CX`) to assess gate counts.

***

Usage:
```
./resource_estimator [OPTIONS] < FILE.qasm
```
| Option | Description |
| --- | --- |
| `--box-gates` | Counts all gate applications as atomic. That is, does not count the resources associated with the decomposition of a gate |
| `--unbox-qelib` | When `--box-gates` is not turn on, also unboxes gates from the standard library |
| `--no-merge-dagger` &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Counts gate and their inverses separately |

***

Example:
```console
foo@bar$ cat resource_example.qasm
OPENQASM 2.0;
include "qelib1.inc";

gate foo x,y,z {
  ccx x,y,z;
  cx x,y;
}

qreg q[3];

t q[0];
tdg q[2];
foo q[0],q[1],q[2];

foo@bar$ ./resource_estimator < resource_example.qasm
Resources used:
  cx: 1
  depth: 3
  ccx: 1
  qubits: 3
  t: 2
```

## Compilation

The synthewareQ library includes a number of compilers or _transpilers_ for translating openQASM to other common circuit description languages. The compilers are designed to keep the original structure of the QASM source as much as possible, using comparable idioms in the target language -- e.g., the ProjectQ transpiler translates gate declarations into ProjectQ gate classes rather than simple Python functions. Additionally, when possible built in gates are used to implement gates from qelib1.inc, rather than by the qelib1.inc gate decompositions. 

Individual compilers are described in more detail below.

### Quil

[Quil](https://en.wikipedia.org/wiki/Quil_(instruction_set_architecture)) is a quantum instruction set similar to QASM developed by [Rigetti](https://www.rigetti.com/). Quil code can be simulat with the [quilc](https://github.com/rigetti/quilc) compiler and executed on the Rigetti [QVM](https://github.com/rigetti/qvm). As both languages are designed as primitive instruction sets, the translation is largely one-to-one.

***

Usage:
```
./quil_compiler < FILE.qasm
```

***

Example:
```console
foo@bar$ cat teleport.qasm
OPENQASM 2.0;
include "qelib1.inc";
 
gate bell x,y {
  h x;
  cx x,y;
}

qreg q[1];
qreg anc[2];
creg c0[1];
creg c1[1];

bell anc[0],anc[1];
cx q,anc[0];
h q;
measure q -> c0[0];
measure anc[0] -> c1[0];
if(c0==1) z anc[1];
if(c1==1) x anc[1];

foo@bar$ ./quil_compiler < teleport.qasm
######################################
## Standard declarations suppressed ##
######################################

DEFCIRCUIT bell x y:
    H x
    CNOT x y

bell 1 2
CNOT 0 1
H 0
MEASURE 0 0
MEASURE 1 1
JUMP-UNLESS @end430 [0]
Z 2
LABEL @end430
JUMP-UNLESS @end434 [1]
X 2
LABEL @end434
```

### ProjectQ

[ProjectQ](https://projectq.ch/) is a Python library for quantum computing. It provides an API for writing, transforming and simulating quantum circuits. The compiler currently compiles to a standalone Python/ProjectQ program.

***

Usage:
```
./quil_compiler < FILE.qasm
```

***

Example:
```console
foo@bar$ cat teleport.qasm
OPENQASM 2.0;
include "qelib1.inc";
 
gate bell x,y {
  h x;
  cx x,y;
}

qreg q[1];
qreg anc[2];
creg c0[1];
creg c1[1];

bell anc[0],anc[1];
cx q,anc[0];
h q;
measure q -> c0[0];
measure anc[0] -> c1[0];
if(c0==1) z anc[1];
if(c1==1) x anc[1];

foo@bar$ ./projectq_compiler < teleport.qasm
from projectq import MainEngine, ops
from cmath import pi,exp,sin,cos,tan,log as ln,sqrt
import numpy as np

######################################
## Standard declarations suppressed ##
######################################

class bell(ops.BasicGate):
    def __init__(self, ):
        ops.BasicGate.__init__(self)

    def __str__(self):
        return str(self.__class__.__name__) + "(" +  + ")"

    def __eq__(self, other):
        if isinstance(other, self.__class__):
            return True
        else:
            return False

    def __ne__(self, other):
        return not self.__eq__(other)

    def __hash__(self):
        return hash(str(self))

    def __or__(self, qubits):
        if len(qubits) != 2:
            raise TypeError("Expected 2 qubits, given " + len(qubits))
        x = qubits[0]
        y = qubits[1]

        ops.HGate() | (x)
        CNOTGate() | (x, y)

if __name__ == "__main__":
    eng = MainEngine()
    q = eng.allocate_qureg(1)
    anc = eng.allocate_qureg(2)
    c0 = [None] * 1
    c1 = [None] * 1
    bell() | (anc[0], anc[1])
    CNOTGate() | (q[0], anc[0])
    ops.HGate() | (q[0])
    ops.Measure | q[0]
    c0[0] = int(q[0])
    ops.Measure | anc[0]
    c1[0] = int(anc[0])
    if sum(v<<i for i, v in enumerate(c0[::-1])) == 1:
        ops.ZGate() | (anc[1])
    if sum(v<<i for i, v in enumerate(c1[::-1])) == 1:
        ops.XGate() | (anc[1])
```

### Q#

[Q#](https://en.wikipedia.org/wiki/Q_Sharp) is a quantum programming language developed by [Microsoft](https://www.microsoft.com). The [QDK](https://www.microsoft.com/en-ca/quantum/development-kit) can be used to compile and simulate Q# code using the .NET runtime. Compiled circuits can be directly imported into Q# projects and accessed via the default namespace `Quantum.SynthewareQ`.

***

Usage:
```
./quil_compiler < FILE.qasm
```

***

Example:
```console
foo@bar$ cat teleport.qasm
OPENQASM 2.0;
include "qelib1.inc";
 
gate bell x,y {
  h x;
  cx x,y;
}

qreg q[1];
qreg anc[2];
creg c0[1];
creg c1[1];

bell anc[0],anc[1];
cx q,anc[0];
h q;
measure q -> c0[0];
measure anc[0] -> c1[0];
if(c0==1) z anc[1];
if(c1==1) x anc[1];

foo@bar$ ./qsharp_compiler < teleport.qasm
namespace Quantum.SynthewareQ {
    open Microsoft.Quantum.Intrinsic;
    open Microsoft.Quantum.Convert;
    open Microsoft.Quantum.Canon;
    open Microsoft.Quantum.Math;

    //---------------------------------
    // Standard declarations suppressed
    //---------------------------------

    operation bell(x : Qubit, y : Qubit) : Unit {
        H(x);
        CNOT(x, y);

    }

    operation Circuit() : Unit {
        using (q = Qubit[1]) {
            using (anc = Qubit[2]) {
                mutable c0 = new Result[1];
                mutable c1 = new Result[1];
                bell(anc[0], anc[1]);
                CNOT(q[0], anc[0]);
                H(q[0]);
                set c0 w/= 0 <- M(q[0]);
                set c1 w/= 0 <- M(anc[0]);
                if (ResultArrayAsInt(c0) == 1) {// if (c0==1) z anc[1];
                    Z(anc[1]);
                }
                if (ResultArrayAsInt(c1) == 1) {// if (c1==1) x anc[1];
                    X(anc[1]);
                }

                ResetAll(anc);
            }
            ResetAll(q);
        }
    }
}
```

### Cirq

[Cirq](https://github.com/quantumlib/Cirq) is a Python library for quantum computing. Like ProjectQ, Cirq supports the writing, transforming and simulation of quantum circuits. It is newer and less developed than the other languages described in this document, and in particular as of 10/29/2019 does not support circuits with classical control.

***

Usage:
```
./quil_compiler < FILE.qasm
```

***

Example:
```console
foo@bar$ cat teleport.qasm
OPENQASM 2.0;
include "qelib1.inc";
 
gate bell x,y {
  h x;
  cx x,y;
}

qreg q[1];
qreg anc[2];
creg c0[1];
creg c1[1];

bell anc[0],anc[1];
cx q,anc[0];
h q;
measure q -> c0[0];
measure anc[0] -> c1[0];
//if(c0==1) z anc[1];
//if(c1==1) x anc[1];

foo@bar$ ./cirq_compiler < teleport.qasm
import cirq
import numpy as np
from cmath import pi,exp,sin,cos,tan,log as ln,sqrt

######################################
## Standard declarations suppressed ##
######################################

class bellInit(cirq.Gate):
    def __init__(self):
        return

    def __str__(self):
        return str(self.__class__.__name__) + "(" +  + ")"

    def __eq__(self, other):
        if isinstance(other, self.__class__):
            return True
        else:
            return False

    def __ne__(self, other):
        return not self.__eq__(other)

    def _decompose_(self, qubits):
        if len(qubits) != 2:
            raise TypeError("Expected 2 qubits, given " + len(qubits))
        x = qubits[0]
        y = qubits[1]

        return [
            cirq.H(x),
            cirq.CNOT(x, y),
        ]
    def num_qubits(self):
        return 2
bell = bellInit()

q = [cirq.NamedQubit("q[i]") for i in range(1)]
anc = [cirq.NamedQubit("anc[i]") for i in range(2)]
circuit = cirq.Circuit()
circuit.append([
    bell(anc[0], anc[1]),
    cirq.CNOT(q[0], anc[0]),
    cirq.H(q[0]),
    cirq.measure(q[0], key="c0[0]"),
    cirq.measure(anc[0], key="c1[0]"),
])
```