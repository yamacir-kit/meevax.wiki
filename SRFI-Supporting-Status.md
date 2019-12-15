# SRFI Supporting Status

|  Number |  Name                                                                        | Status      |
|--------:|:-----------------------------------------------------------------------------|:-----------:|
|       0 | Feature-based conditional expansion construct                                |
|       1 | List Library                                                                 |
|       2 | AND-LET\*: an AND with local bindings, a guarded LET\* special form          |
|       3 | List-Set Library                                                             |
|       4 | Homogeneous numeric vector datatypes                                         |
|       5 | A compatible let form with signatures and rest arguments                     |
|       6 | Basic String Ports                                                           |
|       7 | Feature-based program configuration language                                 |
|       8 | receive: Binding to multiple values                                          |
|       9 | Defining Record Types                                                        |
|      10 | #, external form                                                             |
|      11 | Syntax for receiving multiple values                                         |
|      12 | Exception Handling                                                           |
|      13 | String Libraries                                                             |
|      14 | Character-set Library                                                        |
|      15 | Syntax for dynamic scoping                                                   |
|      16 | Syntax for procedures of variable arity                                      |
|      17 | Generalized set!                                                             |
|      18 | Multithreading support                                                       |
|      19 | Time Data Types and Procedures                                               |
|      20 | Simple object system                                                         |
|      21 | Real-time multithreading support                                             |
|      22 | Running Scheme Scripts on Unix                                               |
|      23 | Error reporting mechanism                                                    |
|      24 | Define-syntax in local lexical scopes                                        |
|      25 | Multi-dimensional Array Primitives                                           |
|      26 | Notation for Specializing Parameters without Currying                        |
|      27 | Sources of Random Bits                                                       |
|      28 | Basic Format Strings                                                         |
|      29 | Localization                                                                 |
|      30 | Nested Multi-line Comments                                                   |
|      31 | A special form 'rec' for recursive evaluation                                |
|      32 | Sort Libraries                                                               |
|      33 | Integer Bitwise-operation Library                                            |
|      34 | Exception Handling for Programs                                              |
|      35 | Conditions                                                                   |
|      36 | I/O Conditions                                                               |
|      37 | args-fold: a program argument processor                                      |
|      38 | External Representation for Data With Shared Structure                       |
|      39 | Parameter objects                                                            |
|      40 | A Library of Streams                                                         |
|      41 | Streams                                                                      |
|      42 | Eager Comprehensions                                                         |
|      43 | Vector library                                                               |
|      44 | Collections                                                                  |
|      45 | Primitives for Expressing Iterative Lazy Algorithms                          |
|      46 | Basic Syntax-rules Extensions                                                |
|      47 | Array                                                                        |
|      48 | Intermediate Format Strings                                                  |
|      49 | Indentation-sensitive syntax                                                 |
|      50 | Mixing Scheme and C                                                          |
|      51 | Handling rest list                                                           |
|      52 | Permitting and Supporting Extended Character Sets                            |
|      53 | Syntactic computations with computation-rules                                |
|      54 | Formatting                                                                   |
|      55 | require-extension                                                            |
|      56 | Binary I/O                                                                   |
|      57 | Records                                                                      |
|      58 | Array Notation                                                               |
|      59 | Vicinity                                                                     |
|      60 | Integers as Bits                                                             |
|      61 | A more general cond clause                                                   |
|      62 | S-expression comments                                                        | Implemented                                                                                    |
|      63 | Homogeneous and Heterogeneous Arrays                                         |
|      64 | A Scheme API for test suites                                                 |
|      65 | define-immutable: A Syntax to Define Identifiers With Immutable Values       |
|      66 | Octet Vectors                                                                |
|      67 | Compare Procedures                                                           |
|      68 | Comprehensive I/O                                                            |
|      69 | Basic hash tables                                                            |
|      70 | Numbers                                                                      |
|      71 | Extended LET-syntax for multiple values                                      |
|      72 | Hygienic macros                                                              |
|      73 | Exact Infinities                                                             |
|      74 | Octet-Addressed Binary Blocks                                                |
|      75 | R6RS Unicode data                                                            |
|      76 | R6RS Records                                                                 |
|      77 | Preliminary Proposal for R6RS Arithmetic                                     |
|      78 | Lightweight testing                                                          |
|      79 | Primitive I/O                                                                |
|      80 | Stream I/O                                                                   |
|      81 | Port I/O                                                                     |
|      82 | Stream Ports                                                                 |
|      83 | R6RS Library Syntax                                                          |
|      84 | Universal Identifiers                                                        |
|      85 | Recursive Equivalence Predicates                                             |
|      86 | MU and NU simulating VALUES & CALL-WITH-VALUES, and their related LET-syntax |
|      87 | => in case clauses                                                           |
|      88 | Keyword objects                                                              |
|      89 | Optional positional and named parameters                                     |
|      90 | Extensible hash table constructor                                            |
|      91 | Extended ports                                                               |
|      92 | ALAMBDA and ALAMBDA\*                                                        |
|      93 | R6RS Syntax-Case Macros                                                      |
|      94 | Type-Restricted Numerical Functions                                          |
|      95 | Sorting and Merging                                                          |
|      96 | SLIB Prerequisites                                                           |
|      97 | SRFI Libraries                                                               |
|      98 | An interface to access environment variables                                 |
|      99 | ERR5RS Records                                                               |
|     100 | define-lambda-object                                                         |
|     101 | Purely Functional Random-Access Pairs and Lists                              |
|     102 | Procedure Arity Inspection                                                   |
|     103 | Library Files                                                                |
|     104 | Library Files Utilities                                                      |
|     105 | Curly-infix-expressions                                                      |
|     106 | Basic socket interface                                                       |
|     107 | XML reader syntax                                                            |
|     108 | Named quasi-literal constructors                                             |
|     109 | Extended string quasi-literals                                               |
|     110 | Sweet-expressions (t-expressions)                                            |
|     111 | Boxes                                                                        |
|     112 | Environment Inquiry                                                          |
|     113 | Sets and bags                                                                |
|     114 | Comparators                                                                  |
|     115 | Scheme Regular Expressions                                                   |
|     116 | Immutable List Library                                                       |
|     117 | Queues based on lists                                                        |
|     118 | Simple adjustable-size strings                                               |
|     119 | wisp: simpler indentation-sensitive scheme                                   |
|     120 | Timer APIs                                                                   |
|     121 | Generators                                                                   |
|     122 | Nonempty Intervals and Generalized Arrays                                    |
|     123 | Generic accessor and modifier operators                                      |
|     124 | Ephemerons                                                                   |
|     125 | Intermediate hash tables                                                     |
|     126 | R6RS-based hashtables                                                        |
|     127 | Lazy Sequences                                                               |
|     128 | Comparators (reduced)                                                        |
|     129 | Titlecase procedures                                                         |
|     130 | Cursor-based string library                                                  |
|     131 | ERR5RS Record Syntax (reduced)                                               |
|     132 | Sort Libraries                                                               |
|     133 | Vector Library (R7RS-compatible)                                             |
|     134 | Immutable Deques                                                             |
|     135 | Immutable Texts                                                              |
|     136 | Extensible record types                                                      |
|     137 | Minimal Unique Types                                                         |
|     138 | Compiling Scheme programs to executables                                     |
|     139 | Syntax parameters                                                            |
|     140 | Immutable Strings                                                            |
|     141 | Integer division                                                             |
|     142 | Bitwise Operations                                                           |
|     143 | Fixnums                                                                      |
|     144 | Flonums                                                                      |
|     145 | Assumptions                                                                  |
|     146 | Mappings                                                                     |
|     147 | Custom macro transformers                                                    |
|     148 | Eager syntax-rules                                                           |
|     149 | Basic Syntax-rules Template Extensions                                       |
|     150 | Hygienic ERR5RS Record Syntax (reduced)                                      |
|     151 | Bitwise Operations                                                           |
|     152 | String Library (reduced)                                                     |
|     153 | Ordered Sets                                                                 |
|     154 | First-class dynamic extents                                                  |
|     155 | Promises                                                                     |
|     156 | Syntactic combiners for binary predicates                                    |
|     157 | Continuation marks                                                           |
|     158 | Generators and Accumulators                                                  |
|     159 | Combinator Formatting                                                        |
|     160 | Homogeneous numeric vector libraries                                         |
|     161 | Unifiable Boxes                                                              |
|     162 | Comparators sublibrary                                                       |
|     163 | Enhanced array literals                                                      |
|     164 | Enhanced multi-dimensional Arrays                                            |
|     165 | The Environment Monad                                                        |
|     166 | Monadic Formatting                                                           |
|     167 | Ordered Key Value Store                                                      |
|     168 | Generic Tuple Store Database                                                 |
|     169 | Underscores in Numbers                                                       |
|     170 | POSIX API                                                                    |
|     171 | Transducers                                                                  |
|     172 | Two Safer Subsets of R7RS                                                    |
|     173 | Hooks                                                                        |
|     174 | POSIX Timespecs                                                              |
|     175 | ASCII character library                                                      |
|     176 | Version flag                                                                 |
|     177 | Portable keyword arguments                                                   |

