This page provides an overview of the synthewareQ library and the overall directory structure.

# Repository

| Directory | Description |
| --- | --- |
| [`include`](#source) | The main source code directory |
| [`libs`](#included-libs) | External header libraries |
| `qasm` | Example openQASM source files |
| [`synthewareQ`](https://github.com/meamy/synthewareQ/wiki/The-synthewareQ-compiler) | The main synthewareQ compiler |
| [`tools`](https://github.com/meamy/synthewareQ/wiki/The-synthewareQ-tool-suite) | Holds the synthewareQ tool suite |
| `unit_tests` | Unit tests for the synthewareQ library |

## Source

| Directory | Description |
| --- | --- |
| `include/ast` | Holds the class hierarchy for representing QASM syntax trees (ASTs). Doubles as the library IR |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../semantic.hpp` | Holds semantic analysis & type checking routines |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../visitor.hpp` | Defines a [visitor](https://en.wikipedia.org/wiki/Visitor_pattern) interface for ASTs |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../replacer.hpp` | Concrete visitors for performing node insertion, deletion and replacement |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../traversal.hpp` | Concrete visitor for performing post-order traversal of ASTs |
| `include/gates` | Holds representations & tools for working with particular gate sets |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../channel.hpp` | Tools for working with Clifford gates in the [channel representation](https://arxiv.org/abs/1308.4134) -- that is, Clifford gates represented as permutations of the Pauli group and arbitrary Pauli-axis rotations as sums of Paulis |
| [`include/mapping`](#mapping) | Classes & algorithms for mapping to physical/constrained hardware |
| `include/optimization` | Optimizations on QASM ASTs |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../rotation_folding.hpp` | An optimization to merge or cancel non-Clifford rotation gates (e.g. `t`, `tdg`, `rx`, ...) when possible |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../simplify.hpp` | A basic adjacent gate cancellation optimization |
| `include/output` | Transpilers from QASM into other languages |
| `include/parser` | Holds the openQASM parser |
| `include/synthesis` | Algorithms for synthesizing various types of circuits |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../linear_reversible.hpp` | Contains algorithms for synthesizing `CX` circuits from permutation matrices, either unconstrained (Gaussian elimination) and constrained by physical architectures ([Steiner tree](https://arxiv.org/abs/1904.00633) based) |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../cnot_dihedral.hpp` | Contains algorithms for synthesizing `CX`+`rz` circuits from their [Fourier expansions](https://en.wikipedia.org/wiki/Analysis_of_Boolean_functions#Fourier_expansion). Implements both [unconstrained](https://arxiv.org/abs/1712.01859) and [topologically constrained](https://arxiv.org/abs/1904.01972) versions |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../logic_synthesis.hpp` | Implements synthesis of quantum circuits from classical Verilog files. Uses the [EPFL](https://github.com/lsils/lstools-showcase) tools & [implementation](https://github.com/gmeuli/caterpillar) of [LUT-based Hierarchical Reversible Logic Synthesis](https://arxiv.org/abs/1706.02721) |
| `include/tools` | Contains miscellaneous tools for working with QASM ASTs |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../ast_printer.hpp` | Prints the raw AST, as an alternative to the source code printer (`<<` overload) |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../resource_estimator.hpp` | Computes the gate/depth/qubit counts of a circuit |
| `include/transformations` | Utility AST transformations |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../desugar.hpp` | Transformation to expand all gates applied to registers |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../inline.hpp` | Configurable AST inliner. Can be used to inline only certain gates |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../oracle_synthesizer.hpp` | Replaces oracle declarations with synthesized circuits |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../substitution.hpp` | Generic substitution routines. Includes simple variable substitution, as well as a powerful register substitution framework |
| `include/utils` | Miscellaneous utilities |

### Mapping

| Directory | Description |
| --- | --- |
| `include/mapping/device.hpp` | Defines the physical device class, as well as some example devices |
| `include/mapping/layout` | Algorithms and tools for generating an initial layout of a circuit onto a device |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../basic.hpp` | Assigns physical qubits in order to logical qubits |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../bestfit.hpp` | Assigns physical qubits so that the highest fidelity couplings are mapped to the logical qubits with the most `CX` gates |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../eager.hpp` | Assigns physical qubits on a 'by-need' basis -- that is, assigns a valid physically coupled pair of qubits whenever an unmapped `CX` gate is found |
| `include/mapping/mapping` | Algorithms and tools for mapping `CX` between uncoupled qubits |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../swap.hpp` | Swaps qubits along a shortest path from the `CX` control to target |
| &nbsp;&nbsp;&nbsp;&nbsp;`.../steiner.hpp` | Re-synthesizes the circuit using a [physically constrained version](https://arxiv.org/abs/1904.01972) of [Gray-synth](https://arxiv.org/abs/1712.01859) |

## Included libs

| Directory | Description |
| --- | --- |
| [`CLI`](https://github.com/CLIUtils/CLI11) | Parsing command line options. EPFL dependency |
| [`caterpillar`](https://github.com/gmeuli/caterpillar) | EPFL library for quantum circuit synthesis |
| [`easy`](https://github.com/hriener/easy) | EPFL library for ESOP manipulation |
| `ez` | EPFL dependency |
| [`fmt`](https://github.com/fmtlib/fmt) | Output formatting. EPFL dependency |
| [`glucose`](https://www.labri.fr/perso/lsimon/glucose/) | SAT solver. EPFL dependency |
| [`googletest`](https://github.com/google/googletest) | GTest unit testing library |
| [`kitty`](https://github.com/msoeken/kitty) | EPFL truth table library  |
| [`lorina`](https://github.com/hriener/lorina) | EPFL library for parsing of classical logic formats |
| [`mockturtle`](https://github.com/lsils/mockturtle) | EPFL library for logic network representation  |
| [`pthreadwin32`](https://sourceware.org/pthreads-win32/) | Windows pthread compatibility. Glucose dependency.  |
| [`rang`](https://github.com/agauniyal/rang) | Terminal colours. EPFL dependency |
| [`sparsepp`](https://github.com/greg7mdp/sparsepp) | Hash map library. EPFL dependency |
| [`tweedledum`](https://github.com/boschmitt/tweedledum) | EPFL library for general purpose quantum compilation  |
| [`zlib`](https://zlib.net/) | Windows zlib compatibility. Glucose dependency.  |

## QASM