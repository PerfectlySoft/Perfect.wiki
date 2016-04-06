Our goal, quite simply, is to make this project... Perfect. As part of this goal, we want to ensure our methodologies match the spirit of the Swift language as closely as possible. Ergo, this document will be the start of a best practises guide and style guide for future Perfect development, as well as present opportunities to improve the codebase moving forward.

Immediately, our community has suggested some potential improvements. We are cataloguing each, and then will strive to articulate the best practise and then dig through the codebase to ensure these styles are being met.

### Modularity

Perfect should be more modular, not one huge package. Right now, Perfect is one large package, and difficult to use or break apart. Each major section should be independent, with a core library at the centre.

### SPM integration

Perfect should be broken into appropriate sections so that it can be used with the Swift Package Manager.

### Inheritance

inheritance to composition (class -> protocol with extensions, final attribute used by default)

### High-Order Functions

imperative code to functional code (use of higher-order functions)

### Structs over Classes

primarily reference types to primarily value types (struct over class where possible)

"To Struct, or not to Struct". When should Perfect use a struct over a class over a tuple? What criteria might one use to decide whether a struct is appropriate or not in a server environment?

Does Perfect use classes in more places than it should? (Does this feel like Obj-C, or is it appropriately used?) Would this help Perfect feel more native to Swift?

### Mutability

mutability to immutability (let by default, var only if necessary)