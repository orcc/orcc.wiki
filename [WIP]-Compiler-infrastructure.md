

This page describes the infrastructure of Orcc.
Enhancement of the compilation infrastructure by the way of modern
software engineering techniques such as meta-modeling. A compiler is
a complex piece of software that requires reliability and robustness
offered by .


Enhanced Dataflow-specific Compilation Infrastructure {#sec:enhancement}
-----------------------------------------------------

### Multi-Target Compilation Infrastructure

The compilation infrastructure for dataflow programs, included in
toolset @orcc, on which we have worked during this thesis is introduced
by Figure [fig:orcc-flow]. Started by Wipliez @Wipliez2010a, this
compilation infrastructure is a *trans-compiler*, also called a
*source-to-source compiler*, that basically translates dataflow
descriptions into more traditional source codes, instead of generating
directly machine codes like many compilers. But, the compilation flow
stays very similar to traditional compilers @Aho2007 and may be summed
up by the following three steps performed consecutively:

1.  **Front-end** (*orcc-fe*): The input program, written in a textual
    language, is parsed and translated into an . The is then transformed
    into another that allows fast analysis and advanced optimizations
    using complex data-structure. During this step, the front-end
    performs semantic validation, type inference, and expression
    evaluation.

2.  **Middle-end** (*orcc-core*): Target-independent optimizations are
    repeatedly performed as transformations on the . Since aim to make
    easier optimizations, the same program can be successively described
    with several during its optimization.

3.  **Back-end** (*orcc-be*): Target-specific optimizations are finally
    performed before the code generation, which translates the optimized
    into the targeted source code. In fact, a is often translated into
    general-purpose programming languages to benefit from the power of
    industrial-level compilers. The interaction with target compilers is
    simplified by the generation of build scripts along with the
    generation of the source code.

![Multi-target trans-compilation infrastructure](orcc-compiler "fig:")
[fig:orcc-flow]

The is the key data structure of any compilation infrastructure in the
sense that analysis and optimizations are applied on it. Actually, one
of the shortcoming problems of compiler design is the increasing
complexity of the since more and more information is required to perform
advanced optimizations @Jezequel2012. Similarly to , domain-specific
address a part of this problem by focusing on the specificity of the
application domain and, additionally, by breaking down complex structure
into smaller pieces.

In his thesis @Wipliez2010a, Wipliez describes the implementation of an
dedicated to dataflow compilers and shows naturally that such a
domain-specific is well suited for performing advanced analysis and
optimizations on dataflow programs. Now, we show how modern software
engineering techniques, such as meta-modeling and aspect-oriented
programming, can improve the manipulation of this and the whole
compilation flow.

### Model-driven Compilation Infrastructure

The use of meta-models and technologies speeds up the software
development by automating time-consuming and error-prone tasks:

-   **Maintainability:** The global homogeneity of the software is
    increased thanks to the generative approach of the meta-tools.

-   **Documentation:** Models are inherent source of documentation,
    equivalent to UML.

![Compilation flow based on meta-tools](modeling "fig:")
[fig:model-flow]

Meta-modeling also offers many advantages for a compiler infrastructure
@Floch2011 [@Jezequel2012]. As presented in Figure [fig:model-flow], the
three consecutive steps of our compilation flow are built upon specific
meta-tools that aim to solve their particular problematics:

orcc-fe
:   has been implemented on top of Xtext @Efftinge2012, a framework
    dedicated to the development of that generates parser, linker and
    editor from the grammar of the language.

orcc-core
:   is build upon our dataflow-specific , which has been modeled with
    the @Steinberg2008, an open-source framework implementing the
    specifications. offers many useful methods for manipulating a data
    structure thanks to the containment relationship. also offers the
    automatic serialization of the allowing incremental compilation.

    Additionally, the model describing the is annotated with a set of
    constraints , expressed in , that guarantees its semantic validity.
    An constraint may be an invariant that must be valid between each
    transformation. An constraint may also be a post/pre condition that
    must be verified before/after the realization of an operation.
    Theses constraints are transformed automatically into the equivalent
    Java code.

orcc-be
:   realizes the code generation using Xtend @Efftinge2006a, which
    provides a flexible template-based code generation approach that is
    accessible for non-expert in compilation, thanks to a simplified
    programming language based on Java and fully integrated within
    Eclipse, while providing an efficient code generation.

In fact, the definition of models allows the developer to skip most of
the implementation details and to focus on the specification.
Additionally, the modeling approach also forces the developer to deeply
specify the model without leaving out any details.

### Unified Graph Library

Most data structures in compilation are related to graph theory, this is
especially true for the compilation of dataflow programs. Consequently,
we choose to develop a graph library containing a unified model of graph
(Figure [fig:model-graph]) and the implementation of state-of-the-art
algorithms to increase the code reutilization and speed-up the
development of new features.

![Class diagram of Graph](uml-graph "fig:") [fig:model-graph]

Our model of graph, presented in Figure [fig:model-graph], is composed
of three classes:

Graph
:   is the top-level class of the model. A Graph object contains a list
    of vertices and a list of edges. Since dataflow graphs are naturally
    hierarchical, the Graph class inherits from Vertex.

Vertex
:   is a class that describes one kind of element of a Graph object. A
    *vertex* references a list of *incoming* and *outgoing* edges from
    which it deduces a list of *successors* and *predecessors*.

Edge
:   is a class that implements the directed edges of the graph. An edge
    references its *source* and *target* vertices.

The library implements a set of algorithms for searching in a graph
following well-known strategies, such as Breadth-First Search and
Depth-First Search @West2001, for finding strongly connected components,
or additionally for computing the dominator or the post-dominator of a
given vertex.

### Separation of Concerns

We have chosen to divide the into dataflow aspect and procedural aspect.
Whereas dataflow modeling naturally separates networks from actors; the
analysis and transformations performed on dataflow programs by the
compilers do not usually respect such a separation. On the one hand,
dataflow compilers can perform procedural analysis and transformation
just as general-purpose compilers @Wipliez2010a [@Aho2007]. On the other
hand, compilers can really benefit from the formalism upon dataflow by
performing dataflow-level analysis and transformation @Wipliez2012
[@Boutellier2011a; @Jerbi2012]. Thus, our dataflow-specific is likewise
divided in two distinct models:

-   The low-level model that contains the classical procedural
    description including the instructions, expressions, blocks or even
    the , and

-   The high-level model that is related to the dataflow information,
    such as the interconnection between the components or their
    production/consumption rates.

Moreover, such a separation of concerns within our makes easier its
manipulation by the meta-tools, knowing that one of the major limitation
of is the scalability of meta-tools @Jezequel2012, i.e. their efficiency
on large models.

### Procedural Aspect of the Intermediate Representation

The procedural aspect of our dataflow-specific describes the
computation, in the sense of the computational step of the imperative
programming paradigm. This aspect is composed of the following classes:

Procedure
:   is the top-level class of the procedural level of our that
    corresponds to a piece of program (Figure [fig:uml-proc]). A
    procedure has a *name* and is composed of an ordered set of
    *blocks*, and a set of local *variables* without the notion of the
    scope.

    ![Class diagram related to Procedure](uml-proc "fig:")
    [fig:uml-proc]

Var
:   is a class that implements the concept of variable (Figures
    [fig:uml-proc] and [fig:uml-inst]), i.e. the association of a
    storage location and an identifier. A variable has a name, a type
    and may be assignable. A variable refers to its definitions as well
    as its utilizations. A variable may be local or global according to
    its containment.

Param/Arg
:   are two classes (Figure [fig:uml-proc]) used to implement the
    parametrization of an object (procedures, actors, networks, etc). In
    fact, the parametrization is a useful mechanism to increase the
    re-usability within the code. For instance, a parametrized actor may
    be more easily reused in several descriptions.

Use/Def
:   are two classes that model respectively the utilizations and the
    definitions of the variables (Figures [fig:uml-inst] and
    [fig:uml-expr]). To do so, the two classes refer to a unique
    variable. On the one hand, a *def* is created every time an
    instruction sets a variable. On the other hand, a *use* is created
    when the value of a variable is required by an instruction. This
    kind of variable management is commonly used to make easier the
    static analysis and transformations of procedural code. Def/use are,
    for example, heavily used to convert a code into its form @Aho2007.

Block
:   is an abstract class that describes a common program structure
    (Figure [fig:uml-proc]). The blocks organize the sequences of
    instructions in respect to the semantic of the program. There are
    three subclasses of Block:

    -   BlockBasic is the simplest structure that contains a list of
        ordered *instructions* without branching.

    -   BlockIf describes conditional structures. Such a block contains
        an expression, the *condition*, and two ordered lists of Block
        objects (*thenBlocks* and *elseBlocks*) as well as a specific
        basic block, called *joinBlock*, used by the form.

    -   BlockWhile describes similarly loop structures.

CFG
:   is a direct subclass of Graph that describes the control flow within
    a procedure (Figure [fig:uml-proc]). The vertices of the graph refer
    to the basic blocks, and the edges of the graph describe the
    branching between the blocks. Such a representation is useful to
    perform many static analysis and code optimizations.

    We have chosen to not directly use the graph as the structural
    representation of the control-flow of a procedure in our considering
    the difficulty to maintain the graph all along the compilation flow.
    Consequently, we have chosen to model the control flow of a
    procedure using the control blocks as well as the block hierarchy
    from which the *cfg* may be directly deduced.

Instruction
:   is an abstract class that describes a set of statements that can be
    performed within a procedure (Figure [fig:uml-inst]). The subclasses
    of Instruction are:

    -   InstAssign that simply describes the assignment of an expression
        to a local variable.

    -   InstLoad and InstStore that describe the accesses to variables
        that require memory (i.e. state variables and arrays), and may
        refer to an indexing expression in case of an array.

    -   InstCall and InstReturn that model function-specific
        instructions.

    -   InstPhi that is a special instruction required by the form,
        closely related to a conditional assignment.

    Actually, the distinction between memory accesses (load/store) and
    temporary assignments is very important in a trans-compiler due to
    the variety of targets. For instance in hardware languages like
    VHDL, the accesses to registers and are totally different.

    ![Class diagram related to Instruction](uml-inst "fig:")
    [fig:uml-inst]

Expression
:   is an abstract class that models the evaluation of a combination of
    constants, variables, values, operators and functions (Figure
    [fig:uml-expr]). The subclasses of Expression are:

    -   ExprVar that models the evaluation of a variable or a constant.
        Such an expression contains a *use* that refers to the
        associated variable/constant following the Use/Def mechanism.

    -   ExprInt, ExprString and so on that contain directly a value of
        the corresponding type.

    -   ExprCall that models the evaluation of a function. Such an
        expression contains a list of *arguments* that are required to
        evaluate the referenced *procedure*.

    -   ExprUnary and ExprBinary that model the evaluation of a
        contained expression (respectively a combination of contained
        expressions) according to a contained operator.

    ![Class diagram related to Expression and Type](uml-expr "fig:")
    [fig:uml-expr]

Type
:   is the upper abstract class of our type system, which is limited to
    compile-time type inference in order not to reduce the portability
    of the applications @Wipliez2010. Our type system is composed of 7
    subclasses:

    -   TypeInt and TypeUint, both for the type of the integers.

    -   TypeBool for the booleans.

    -   TypeFloat for the floating-points.

    -   TypeString for the sequence of characters.

    -   TypeList for the lists.

    -   TypeVoid for the procedures that do not return any value.

    As opposed to general purpose , our dataflow-specific does not
    provide a pointer type. In fact, we argue that the use of pointers
    is an answer to the lack of functionality of the type system in the
    application domain, which should not occur with well-designed
    domain-specific . In addition of being a well-known source of bug,
    the use of pointer requires complex pointer analysis that can
    ultimately lead to the inefficiency of the optimizations @Hind2001.

The procedural aspect of our is generic, which means that nothing
related to dataflow programming is included. But, the procedural aspect
of our is also restricted to our application domain, especially the type
system. All of this makes that this aspect of our can be considered as a
subset of general-purpose used in industrial compilers. While
general-purpose , such as the one used in @Lattner, mainly inherit from
compilation experiences, our benefits from both compilation and
@Jezequel2012.

### Dataflow Aspect of the Intermediate Representation {#sec:dataflow-aspect}

Applications that are developed using dataflow programming are composed
of additional pieces of information in comparison with classical
programming:

Network
:   is the top-level class of the dataflow level of our , which inherits
    directly from the Graph class (Figure [fig:uml-network]). A
    *network* has a *name* and contains two sets of ports, *inputs* and
    *outputs*. A network also contains a set of *connections* and a set
    of vertices called *children*, that may be constituted indifferently
    by Entity or Instance.

    ![Class diagram related to Network](uml-network "fig:")
    [fig:uml-network]

Entity
:   is a class that simply contains a set of input and output ports that
    may be view as a superclass between Actor, Network and Instance. In
    fact, an *entity* is used to make easier the instantiation of Actor
    and Network.

Connection
:   is a class that inherits directly from Edge. A *connection* models
    the communication channel between two *entities* of the network.
    Additionally to its *source* and *target*, a connection refers to
    its *sourcePort* and *targetPort*, as well as its *size*.

Actor
:   is a class that represents the basic component of a dataflow program
    (Figure [fig:uml-actor]). An *actor* contains two sets of ports,
    *inputs* and *outputs*, that defines its interfaces. An *actor* also
    contains a set of *procedures*, a set of variables called
    *stateVars*, and a set of *actions* ordered according to their
    priorities. An actor may also contains an *fsm*, used to schedule
    its actions, and a set of *parameters* to increase its re-usability.

    ![Class diagram related to Actor](uml-actor "fig:") [fig:uml-actor]

Instance
:   is a subclass of Vertex. Instance is useful to reference a single
    entity, network or actor, several times in the same description
    without duplicating it. An instance may refer a set of arguments if
    the referenced entity is parametrized.

Port
:   is a class that implements the external interface of Entity, Actor
    or Network. A *port* has a *name* and a specific *type*.

FSM
:   is a direct subclass of Graph that implements a by representing
    states by vertices and transitions by edges. Here, an *fsm*
    describes, in a practical manner, a partial order between the action
    executions. Using an to describe the action scheduling is not only a
    practical structure of the programming language, it allows a
    factorization of the generated code as well.

Action
:   is a class that implements the firing function. An action is
    composed of two procedures: Its *body* that models the processing of
    the action, i.e. the firing function, and its *scheduler* that
    describes its guard, i.e. the firing rule. An action also contains
    three patterns: An *inputPattern* and an *outputPattern* that
    correspond to the token production/consumption of the action, as
    well as a *peekPattern*that corresponds to the amount of tokens that
    has to be validated by the *scheduler*, i.e. the guard.

Pattern
:   is a useful class to abstract the use of communication channel
    inside the procedural code. In fact, a *pattern* describes a mapping
    between the input/output *ports* of an actor and the procedural
    *variables* that will contain the consumed/produced/accessed tokens
    by an action. A *pattern* also describes the amount of tokens that
    are concerned.

    As a result, communication-specific functions are no longer required
    in the procedural code, neither access functions (*read*, *write*
    and *peek*) nor conditional function (*hasRooms* and *hasTokens*),
    so that the compiler may perform procedural analysis and
    transformation without taking into consideration the dataflow
    aspect.

Actually, the genericity of our makes it usable to describe most of the
dataflow (, , etc). This is put in evidenced by the fact that our is the
central data structure of two dataflow-based , Orcc (Section [sec:orcc])
and Synflow studio (Section [sec:dataflow~t~ools]), using different
dataflow to target different usages.