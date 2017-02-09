##Timeline for various SimpleCPU Projects

The following table suggests the timeline to complete each of the mentioned project within the 3 months coding period. 
The 12-weeks coding period is divided into four 4 quarters respectively.

| Project Title | Q1            | Q2            | Q3     | Q4 |
| -------  | ------------- |:-------------:| :-----:| ---|
|**Adding Floating point instructions to the current implementations** |  Set up dev flow, Go throug docs, Understand FP instruction in MIPS hardware | Develop coding strategy, Start working on fast model and hex-gen to support FP instrs | Complete FP implementation in C and hex-gen tool, Start verilog implementation | Complete verilog implementation and flush out any bugs |
|**Implementing Tomasulo's Algorithm based Out-of-Order Core** |  Set up dev flow, Go throug docs, Understand OoO concepts | Develop coding plan, Begin algorithm coding in C/C++ | Complete C/C++ implementation and start HDL implementation | Complete HDL implementation and flush out any bugs |
|**Developing a new processor implementation** |  Set up dev flow, Understand the selected ISA | Choose a subset of ISA to be supported, Complete the simulator | Work on HDL modules/testbenches | Add SimpleCPU's ISS based checking flow and fix away the bugs |
|**Documentation, Examples and Tutorials** |  Set up dev flow, Start reading various tool's Wiki | Plan few lab tutorials, start updating code to omit tutorial section | Start documenting the labs | Fix any bugs and Check-in the labs/tutorial |
|**Converting the current C-models/hex gen into an object-oriented platform** |  Set up dev flow, Understand the C-models and hex gen code base | Plan an OOP structure, Begin updating the tools | Setup tools to work in current env | Test and fix bugs which may come |
|**Developing Universal Verification Methodology (UVM) based testbenches for advanced verification** |  Set up dev flow, Understand UVM | Plan UVM based flow, Begin SV coding | Have one implementation support UVM | Test the flow with the new UVM testbenches and fix/report new bugs found |
|**Developing memory hierarchy by adding caches to the CPUs and models to create a multi-core system** |  Set up dev flow, Plan the entire multi-core architecture | Start adding caches to model and RTL | Integrate caches to one implementation, Update TB to support multi-core sims  | Complete the flow and test it using hex-gen |
|**Developing various branch predictor and hardware prefetcher algorithms and adding flow to measure performance numbers** |  Set up dev flow, Read docs, Plan perf flow | Start coding various algo for model and RTL | Develop the perf flow to work on various impls | Run perf tests and compare diff algo |
|**Adding virtual memory support to the processor and the C-model** |  Set up dev flow, Read about TLBs | Begin updating model and RTL to support VM | Complete support for single stage VA-PA | Test the entire flow and fix bugs |
|**Adding atomic load linked and store conditional instructions to MIPS** |  Set up dev flow, Read about atomic ops | Add and test atomic ops to model | Start updating RTL for atomic ops | Integrate model checking and fix bugs |