This is a list of things to do!

* **Global state**
  * How should it be handled? (You can't rid of it.)
    * A: Probably just going to keep most of it in a custom object/dictionary-like type.
    * But are there other options?
  * **Scene graph**
    * Integration with global state.
    * Making scene graph cache friendly
* **Compute**
  * See melon library about this
  * We want `Custom GLSL-like Language` → `Custom Language Compiler` → `SPIR-V` (ASC) → `SPIR-V Platform Translator` → `Native CPU or GPU Code` *at runtime*
    * `SPIR-V` since it is standard.
  * We also want good CPU/GPU interop
  * Also want a mode where you can push raw binaries to GPU >:3
* **Graphics**
  * Implement as a pipeline, like GPUs
    * Make sure that a normal Vulkan/OpenGL/etc. pipeline could be a drop-in replacement for any of the steps
       * Would help with performance
  * Should be fairly straightforward
  * ... if you can understand everything well :)
* **Scripting**
  * Define the language
    * Pointers? Or references? Nither?
    * Coroutines?
  * **Compiler**
    * Lexer (tokeniser)
    * Parser
    * Abstract code generator (?)
    * Abstract optimiser (?)
    * Code generator
    * Optimiser 
  * **Interpreter (VM)**
    * Reading bytecodes
    * How instructions are called (e.g. switch case? jump table?)
* **Audio**
  * Good APIs?
  * Or how much should we implement (note: no audio APIs in melon atm)
  * **Effects**
    * Echo
    * Reverb
    * Gain
  * Mixxing
* **Inputs**
  * Again, go to melon about this
* **Physics and PCG library**
  * Similar in design to a maths library