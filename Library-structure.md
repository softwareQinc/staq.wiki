This page provides an overview of the synthewareQ library and the overall directory structure.

# Repository

| Directory | Description |
| --- | --- |
| [`include`](#library) | The main source code directory |
| [`libs`](#included-libs) | External header libraries |
| [`qasm`](#qasm) | Example openQASM source files |
| `synthewareQ` | The main synthewareQ compiler |
| `tools` | Holds the synthewareQ tool suite |
| `unit_tests` | Unit tests for the synthewareQ library |

# Library

| Directory | Description |
| --- | --- |
| `include/ast` | Holds the class hierarchy for representing QASM syntax trees (ASTs). Doubles as the library IR |
| `.../semantic.hpp` | Holds semantic analysis & type checking routines |
| `.../visitor.hpp` | Defines a [visitor](https://en.wikipedia.org/wiki/Visitor_pattern) interface for ASTs |
| `.../replacer.hpp` | Concrete visitors for performing node insertion, deletion and replacement |
| `.../traversal.hpp` | Concrete visitor for performing post-order traversal of ASTs |
| `include/gates` | Holds representations & tools for working with particular gate sets |
| `.../channel.hpp` | Tools for working with Clifford gates in the [channel representation](https://arxiv.org/abs/1308.4134) -- that is, Clifford gates represented as permutations of the Pauli group and arbitrary Pauli-axis rotations as sums of Paulis |
| [`include/mapping`](#mapping) | Classes & algorithms for mapping to physical/constrained hardware |
| `include/optimization` | Optimizations on QASM ASTs |
| `.../rotation_folding.hpp` | An optimization to merge or cancel non-Clifford rotation gates (e.g. `t`, `tdg`, `rx`, ...) when possible |
| `.../simplify.hpp` | A basic adjacent gate cancellation optimization |
| `include/output` | Transpilers from QASM into other languages |
| `include/parser` | Holds the openQASM parser |
| `include/synthesis` | Algorithms for synthesizing various types of circuits |
| `.../linear_reversible.hpp` | Contains algorithms for synthesizing `CX` circuits from permutation matrices, either unconstrained (Gaussian elimination) and constrained by physical architectures ([Steiner tree](https://arxiv.org/abs/1904.00633) based) |
| `.../cnot_dihedral.hpp` | Contains algorithms for synthesizing `CX`+`rz` circuits from their [Fourier expansions](https://en.wikipedia.org/wiki/Analysis_of_Boolean_functions#Fourier_expansion). Implements both [unconstrained](https://arxiv.org/abs/1712.01859) and [topologically constrained](https://arxiv.org/abs/1904.01972) versions |
| `.../logic_synthesis.hpp` | Implements synthesis of quantum circuits from classical Verilog files. Uses the [EPFL](https://github.com/lsils/lstools-showcase) tools & [implementation](https://github.com/gmeuli/caterpillar) of [LUT-based Hierarchical Reversible Logic Synthesis](https://arxiv.org/abs/1706.02721) |
| `include/tools` | Contains miscellaneous tools for working with QASM ASTs |
| `.../ast_printer.hpp` | Prints the raw AST, as an alternative to the source code printer (`<<` overload) |
| `.../resource_estimator.hpp` | Computes the gate/depth/qubit counts of a circuit |
| `include/transformations` | Utility AST transformations |
| `.../desugar.hpp` | Transformation to expand all gates applied to registers |
| `.../inline.hpp` | Configurable AST inliner. Can be used to inline only certain gates |
| `.../oracle_synthesizer.hpp` | Replaces oracle declarations with synthesized circuits |
| `.../substitution.hpp` | Generic substitution routines. Includes simple variable substitution, as well as a powerful register substitution framework |
| `include/utils` | Miscellaneous utilities |

# Included libs

# QASM