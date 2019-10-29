All of the main functionality of the synthewareQ library is packaged up in a command line executable, `synthewareQ`. In particular, `synthewareQ` provides support for reading in openQASM (`.qasm`) files, performing a series of transformations, and outputting either resource estimates, or the resulting circuit in several common circuit description languages. This page provides details and examples of its usage to perform circuit synthesis, optimization, resource estimation and compilation tasks.

# Overview

To give an overview of some of the features of the synthewareQ compiler (and library), consider the below QASM circuit, found in the [qasm/](https://github.com/meamy/synthewareQ/tree/master/qasm) directory.

```console
foo@bar:$ cat showcase.qasm
OPENQASM 2.0;
include "qelib1.inc";

oracle tof4 a,b,c,d,e { "toffoli_4.v" }

qreg a[6];

tof4 a[0],a[1],a[2],a[3],a[4];
tof4 a[0],a[1],a[2],a[3],a[5];
```

This circuit uses a [syntax extension](https://github.com/meamy/synthewareQ/wiki/OpenQASM-extensions) of openQASM to allow importing Verilog files as quantum oracles. To perform most operations on the above circuit, we first need to compile or _synthesize_ the `tof4` gate, which we can add as a compiler pass via the command line option `--synthesize` or just `-S`.

```console
foo@bar:$ ./synthewareQ --synthesize showcase.qasm
OPENQASM 2.0;
include "qelib1.inc";

gate tof4 a,b,c,d,e {
  ancilla anc[1];
  h anc[0];
  cx b,anc[0];
  tdg anc[0];
  cx a,anc[0];
  t anc[0];
  cx b,nc[0];
  tdg anc[0];
  cx a,anc[0];
  t anc[0];
  cx a,b;
  tdg b;
  cx a,b;
  t a;
  t b;
  h anc[0];
  h a;
  t a;
  cx d,a;
  tdg a;
  cx c,a;
  t a;
  cx d,a;
  tdg a;
  h a;
  h e;
  cx e,a;
  tdg a;
  cx anc[0],a;
  t a;
  cx e,a;
  tdg a;
  cx anc[0],a;
  t a;
  h a;
  t a;
  cx d,a;
  tdg a;
  cx c,a;
  t a;
  cx d,a;
  tdg a;
  h a;
  tdg a;
  cx anc[0],a;
  t a;
  cx e,a;
  tdg a;
  cx anc[0],a;
  t a;
  cx e,a;
  h e;
  h anc[0];
  cx b,anc[0];
  tdg anc[0];
  cx a,anc[0];
  t anc[0];
  cx b,anc[0];
  tdg anc[0];
  cx a,anc[0];
  t anc[0];
  cx a,b;
  tdg b;
  cx a,b;
  t a;
  t b;
  h anc[0];
}

qreg a[6];

tof4 a[0],a[1],a[2],a[3],a[4];
tof4 a[0],a[1],a[2],a[3],a[5];
```

Rather than print out the entire circuit back in QASM format, it is frequently useful to just get a list of gate and depth counts of the circuit. This can be done by specifying the `--format` or `-f` flag with the argument `resources`.

```console
foo@bar:$ ./synthewareQ -S --format resources showcase.qasm
Resource estimates for showcase.qasm:
  h: 20
  depth: 88
  qubits: 6
  t: 60
  cx: 52
  ancillas: 2
```
### Optimization

With the oracle synthesized, we can begin adding passes to _optimize_ the quantum circuit. In particular, synthewareQ offers an implementation of _phase folding_ ([M. Amy, _Formal Methods in Quantum Circuit Design_](https://uwspace.uwaterloo.ca/handle/10012/14480), [F. Zhang, J. Chen, _Optimizing T gates in Clifford+T circuit as π/4 rotations around Paulis_](https://arxiv.org/abs/1903.12456)) via the `--rotation-fold` or `-r` flag.

```console
foo@bar:$ ./synthewareQ -S --rotation-fold -f resources showcase.qasm
Resource estimates for showcase.qasm:
  cx: 52
  ancillas: 2
  depth: 84
  qubits: 6
  h: 20
  s: 2
  t: 52
```

From the resource counts it can be seen that the rotation folding optimization has reduced the number of `t` gates by 8. However, to get a better sense of what's happening it's helpful to look at the full circuit.

```console
foo@bar:$ ./synthewareQ -S -r showcase.qasm
OPENQASM 2.0;
include "qelib1.inc";

gate tof4 a,b,c,d,e {
  ancilla anc[1];
  h anc[0];
  cx b,anc[0];
  tdg anc[0];
  cx a,anc[0];
  t anc[0];
  cx b,anc[0];
  tdg anc[0];
  cx a,anc[0];
  t anc[0];
  cx a,b;
  tdg b;
  cx a,b;
  t a;
  h anc[0];
  h a;
  t a;
  cx d,a;
  tdg a;
  cx c,a;
  t a;
  cx d,a;
  tdg a;
  h a;
  h e;
  cx e,a;
  tdg a;
  cx anc[0],a;
  t a;
  cx e,a;
  tdg a;
  cx anc[0],a;
  t a;
  h a;
  t a;
  cx d,a;
  tdg a;
  cx c,a;
  t a;
  cx d,a;
  tdg a;
  h a;
  cx anc[0],a;
  t a;
  cx e,a;
  tdg a;
  cx anc[0],a;
  t a;
  cx e,a;
  h e;
  h anc[0];
  cx b,anc[0];
  tdg anc[0];
  cx a,anc[0];
  t anc[0];
  cx b,anc[0];
  tdg anc[0];
  cx a,anc[0];
  t anc[0];
  cx a,b;
  tdg b;
  cx a,b;
  s b;
  h anc[0];
}
qreg a[6];
tof4 a[0],a[1],a[2],a[3],a[4];
tof4 a[0],a[1],a[2],a[3],a[5];
```

The compiler has optimized the implementation of `tof4` itself, removing 4 `t` gates, but it's missed other gate cancellations between the two instances of `tof4` in the circuit body -- such optimizations are _interprocedural_ or _whole-program_ optimizations. To apply optimizations across the whole program with synthewareQ, the can be _inlined_ first via the `--inline` or `-i` flag. In this case, inlining *before* applying the rotation folding optimization removes another 10 `t` gates.

```console
foo@bar:$ ./synthewareQ -S --inline -r -f resources showcase.qasm
Resource estimates for showcase.qasm:
  depth: 85
  h: 20
  s: 8
  qubits: 7
  cx: 52
  t: 42
```

Rotation folding can often result in adjacent gates which are inverse, and can then be cancelled. To catch these additional optimizations activated by rotation folding, it is often useful to add a gate cancellation pass via the flag `--simplify` or `-s`. In this case, two `h` and `cx` each can be removed.

```console
foo@bar:$ ./synthewareQ -S -i -r --simplify -f resources showcase.qasm
Resource estimates for showcase.qasm:
  depth: 83
  h: 18
  s: 8
  qubits: 7
  cx: 50
  t: 42
```

This common inline, rotation-fold, simplify sequence can be applied simply with the `-O2` optimization flag, while `-O1` applies the comparable intraprocedural (i.e. not inlined) optimization. The resulting circuit compiled with `-O2` is shown below.

```console
foo@bar:$ ./synthewareQ -S -O2 showcase.qasm
OPENQASM 2.0;
include "qelib1.inc";

qreg anc[1];

qreg a[6];
h anc[0];
cx a[1],anc[0];
tdg anc[0];
cx a[0],anc[0];
t anc[0];
cx a[1],anc[0];
tdg anc[0];
cx a[0],anc[0];
t anc[0];
cx a[0],a[1];
tdg a[1];
cx a[0],a[1];
t a[0];
h anc[0];
h a[0];
t a[0];
cx a[3],a[0];
tdg a[0];
cx a[2],a[0];
t a[0];
cx a[3],a[0];
tdg a[0];
h a[0];
h a[4];
cx a[4],a[0];
tdg a[0];
cx anc[0],a[0];
t a[0];
cx a[4],a[0];
tdg a[0];
cx anc[0],a[0];
t a[0];
h a[0];
t a[0];
cx a[3],a[0];
tdg a[0];
cx a[2],a[0];
t a[0];
cx a[3],a[0];
tdg a[0];
h a[0];
tdg a[0];
cx anc[0],a[0];
t a[0];
cx a[4],a[0];
tdg a[0];
cx anc[0],a[0];
t a[0];
cx a[4],a[0];
h a[4];
h anc[0];
cx a[1],anc[0];
cx a[0],anc[0];
cx a[1],anc[0];
cx a[0],anc[0];
s a[1];
cx a[1],anc[0];
sdg anc[0];
cx a[0],anc[0];
s anc[0];
cx a[1],anc[0];
sdg anc[0];
cx a[0],anc[0];
s anc[0];
cx a[0],a[1];
sdg a[1];
cx a[0],a[1];
s a[0];
h anc[0];
h a[0];
t a[0];
cx a[3],a[0];
tdg a[0];
cx a[2],a[0];
t a[0];
cx a[3],a[0];
tdg a[0];
h a[0];
h a[5];
cx a[5],a[0];
tdg a[0];
cx anc[0],a[0];
t a[0];
cx a[5],a[0];
tdg a[0];
cx anc[0],a[0];
t a[0];
h a[0];
t a[0];
cx a[3],a[0];
tdg a[0];
cx a[2],a[0];
t a[0];
cx a[3],a[0];
tdg a[0];
h a[0];
cx anc[0],a[0];
t a[0];
cx a[5],a[0];
tdg a[0];
cx anc[0],a[0];
t a[0];
cx a[5],a[0];
h a[5];
h anc[0];
cx a[1],anc[0];
tdg anc[0];
cx a[0],anc[0];
t anc[0];
cx a[1],anc[0];
tdg anc[0];
cx a[0],anc[0];
t anc[0];
cx a[0],a[1];
tdg a[1];
cx a[0],a[1];
s a[1];
h anc[0];
```

### Device mapping

### Output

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