## Project Ideas (in no particular order)

Here is the list of some of the projects and planned future work to be carried out in SimpleCPU project. Please do check our [Project Timeline](https://github.com/SimpleCPU/SimpleCPU/wiki/Project-Timeline) wiki page to get a better grab on the project. 

### **Your own project**

If you have a project idea relevant to SimpleCPU or you feel that the project would benefit other students learning Computer Architecture, don’t worry if it’s not listed here. For a good student with an interesting project we’ll almost definitely have an appropriate mentor. You are strongly recommended to get in touch either on the mailing list or directly to discuss the idea though.

### **Adding Floating point instructions to the current implementations**

**Description:** The current MIPS implementations (both single-cycle and 5-stage pipeline) do not have the floating point unit integrated. Most of the modern day processors support floating point instructions and even the MIPSISA provides support for the same. Adding a simple FP adder, multiplier, etc would make a great project. The project would require similar updates to the C-model as well which would help in checking the progress on the RTL. 

**Difficulty:** Intermediate 

**Skills Required:** Verilog, C, Computer Architecture basics

**Links:** [FP Adder](https://github.com/SimpleCPU/SimpleCPU/blob/master/mips/references/fp-adder.png), [MIPSISA](https://github.com/SimpleCPU/SimpleCPU/blob/master/mips/references/MIPSISA.pdf)

**Contact:** [Rahul Behl](mailto:raulbehl@gmail.com)

**Suggested Timeline:**

| Project Title | Q1            | Q2            | Q3     | Q4 |
| ---------------  | --------------- |:-------------:| :-------:| -----|
|**Adding Floating point instructions to the current implementations** |  Set up dev flow, Go throug docs, Understand FP instruction in MIPS hardware | Develop coding strategy, Start working on fast model and hex-gen to support FP instrs | Complete FP implementation in C and hex-gen tool, Start verilog implementation | Complete verilog implementation and flush out any bugs |

### **Implementing Tomasulo's Algorithm based Out-of-Order Core**

**Description:** Tomasulo’s algorithm is a computer architecture hardware algorithm for dynamic scheduling of instructions that allows out-of-order execution, designed to efficiently utilize multiple execution units. This could be used to create one of the most simplistic out-of-order core. There are many researchers currently working on optimising the instruction throughput hence it becomes essential to have an out-of-order core implementation within SimpleCPU. The project involves advanced computer architecture knowledge along with a good control over Verilog and C. 

**Difficulty:** Advanced 

**Skills Required:** Advanced Computer Architecture, Verilog, C

**Links:** [System Architecture](https://github.com/SimpleCPU/SimpleCPU/blob/master/mips/references/tomasulo.png), [Tomasulo Algorithm](https://en.wikipedia.org/wiki/Tomasulo_algorithm)

**Contact:** [Rahul Behl](mailto:raulbehl@gmail.com)

**Suggested Timeline:**

| Project Title | Q1            | Q2            | Q3     | Q4 |
| ---------------  | --------------- |:-------------:| :-------:| -----|
|**Implementing Tomasulo's Algorithm based Out-of-Order Core** |  Set up dev flow, Go throug docs, Understand OoO concepts | Develop coding plan, Begin algorithm coding in C/C++ | Complete C/C++ implementation and start HDL implementation | Complete HDL implementation and flush out any bugs |

### **Developing a new processor implementation**

**Description:** SimpleCPU repo currently contains the MIPS single-cycle and pipeline implementations only. Though most of the universities use MIPS in their Computer Architecture labs, it would be good to have other implementations as well. RISC-V, LC-3b machine could be some of the cores which would make a good project. The project would involve updating the hex_gen tool, C-models and the HDL implementation. 

**Difficulty:** Intermediate 

**Skills Required:** C/C++, Verilog/VHDL

**Links:** [RISCV ISA](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2014/EECS-2014-54.pdf), [LC3b ISA] (https://courses.engr.illinois.edu/ece411/mp/LC3b_ISA.pdf)

**Contact:** [Sanchi Gupta](mailto:guptasanchi2007@gmail.com), [Dhruv](mailto:dhruvbhl@gmail.com)

**Suggested Timeline:**

| Project Title | Q1            | Q2            | Q3     | Q4 |
| ---------------  | --------------- |:-------------:| :-------:| -----|
|**Developing a new processor implementation** |  Set up dev flow, Understand the selected ISA | Choose a subset of ISA to be supported, Complete the simulator | Work on HDL modules/testbenches | Add SimpleCPU's ISS based checking flow and fix away the bugs |

### **Documentation, Examples and Tutorials**

**Description:** SimpleCPU is a great tool for hardware designers and students who want to design and learn about processor architecture. It reduces the work effort required as SimpleCPU helps the students by using intuitive simulation techniques. It is a great way to make students understand the entire flow for processor architecture design. But the SimpleCPU library lacks a good tutorial/lab section. So most of the time, people find it difficult to understand the underlying concept without actually implementing it. We would like someone to study SimpleCPU code-base properly and make a proper lab tutorial and documentation for SimpleCPU.

**Difficulty:** Beginner 

**Skills Required:** C/C++, Verilog

**Contact:** [Sanchi Gupta](mailto:guptasanchi2007@gmail.com)

**Suggested Timeline:**

| Project Title | Q1            | Q2            | Q3     | Q4 |
| ---------------  | --------------- |:-------------:| :-------:| -----|
|**Documentation, Examples and Tutorials** |  Set up dev flow, Start reading various tool's Wiki | Plan few lab tutorials, start updating code to omit tutorial section | Start documenting the labs | Fix any bugs and Check-in the labs/tutorial |

### **Converting the current C-models/hex gen into an object-oriented platform**

**Description:** All the C-models as well as the hex-gen tools have been written in pure C. For code re-usability it would be essential to convert the current implementation into an object oriented version preferably using C++. The student is expected to come up with the entire class flow framework and then integrate the same to the SimpleCPU project. 

**Difficulty:** Beginner/Intermediate 

**Skills Required:** C++, Object Oriented Concepts, Basic Computer Architecture

**Contact:** [Dhruv](mailto:dhruvbhl@gmail.com)

**Suggested Timeline:**

| Project Title | Q1            | Q2            | Q3     | Q4 |
| ---------------  | --------------- |:-------------:| :-------:| -----|
|**Converting the current C-models/hex gen into an object-oriented platform** |  Set up dev flow, Understand the C-models and hex gen code base | Plan an OOP structure, Begin updating the tools | Setup tools to work in current env | Test and fix bugs which may come |

### **Developing Universal Verification Methodology (UVM) based testbenches for advanced verification**

**Description:** UVM has become the standard methodology to test and verify the HDL code for integrated circuits. The UVM class library brings much automation to the SystemVerilog language such as sequences and data automation features (packing, copy, compare) etc. The project involves converting the current testbenches into an UVM based methodology. The project requires a good command on systemVerilog as well as verilog. 

**Difficulty:** Advanced 

**Skills Required:** Advanced System Verilog, UVM

**Links:** [UVM Basics](https://www.doulos.com/knowhow/sysverilog/uvm/)

**Contact:** [Rahul Behl](mailto:raulbehl@gmail.com)

**Suggested Timeline:**

| Project Title | Q1            | Q2            | Q3     | Q4 |
| ---------------  | --------------- |:-------------:| :-------:| -----|
|**Developing Universal Verification Methodology (UVM) based testbenches for advanced verification** |  Set up dev flow, Understand UVM | Plan UVM based flow, Begin SV coding | Have one implementation support UVM | Test the flow with the new UVM testbenches and fix/report new bugs found |

### **Developing memory hierarchy by adding caches to the CPUs and models to create a multi-core system**

**Description:** The current processor implementations lack Caches and support for multi-core simulation. It would make an interesting project to implement both the L1 I-side and D-side caches and an external L2 cache (which may act like a snoop filter as well). Once these components are added the project could be further extended to include a multi-core implementation as well. This would require updates to the SimpleCPU testbench infrastructure to support multi-core simulations. 

**Difficulty:** Advanced 

**Skills Required:** Verilog, Advanced Computer Architecture, Multi-core simulations

**Links:** [Cache Architecture](https://cseweb.ucsd.edu/classes/fa14/cse240A-a/pdf/08/CSE240A-MBT-L15-Cache.ppt.pdf)

**Contact:** [Rahul Behl](mailto:raulbehl@gmail.com)

**Suggested Timeline:**

| Project Title | Q1            | Q2            | Q3     | Q4 |
| ---------------  | --------------- |:-------------:| :-------:| -----|
|**Developing memory hierarchy by adding caches to the CPUs and models to create a multi-core system** |  Set up dev flow, Plan the entire multi-core architecture | Start adding caches to model and RTL | Integrate caches to one implementation, Update TB to support multi-core sims  | Complete the flow and test it using hex-gen |

### **Developing various branch predictor and hardware prefetcher algorithms and adding flow to measure performance numbers**

**Description:** There are number of interesting branch predictor and hardware prefetcher algorithms. These RTL blocks are usually added for optimising processor performance and hence don't cause any functional errors. The development of such blocks should be parameterized such that the end user should be able to plug it in any of the implementations. Since these modules are responsible for improving performance - the project should also implement a flow to measure these performance numbers. 

**Difficulty:** Advanced 

**Skills Required:** Advanced Computer Architecture, C/C++, Verilog/VHDL

**Links:** [Branch Prediction techniques in MIPS](http://home.deib.polimi.it/silvano/FilePDF/ARC-MULTIMEDIA/Lesson_2_Branch_Prediction.pdf), [Prefetching Techniques](http://www.ece.cmu.edu/~ece447/s15/lib/exe/fetch.php?media=onur-447-spring15-lecture25-prefetching-afterlecture.pdf)

**Contact:** [Sanchi Gupta](mailto:guptasanchi2007@gmail.com), [Rahul Behl](mailto:raulbehl@gmail.com)

**Suggested Timeline:**

| Project Title | Q1            | Q2            | Q3     | Q4 |
| ---------------  | --------------- |:-------------:| :-------:| -----|
|**Developing various branch predictor and hardware prefetcher algorithms and adding flow to measure performance numbers** |  Set up dev flow, Read docs, Plan perf flow | Start coding various algo for model and RTL | Develop the perf flow to work on various impls | Run perf tests and compare diff algo |

### **Adding virtual memory support to the processor and the C-model**

**Description:** Most of the modern day processors support a hardware based virtual address to physical address mapping. The project involves developing the Translation Look-aside buffers and a complete Memory Management Unit (MMU) module to enable virtual memory support to the processor. The modules should be generic enough to support binding with caches as well. 

**Difficulty:** Intermediate 

**Skills Required:** C/C++, Verilog/VHDL, Computer Architecture

**Links:** [Paging hardware](http://surendar.chandrabrown.org/teach/spr08/cse30341/videos/Lecture20.pdf)

**Contact:** [Dhruv](mailto:dhruvbhl@gmail.com), [Rahul Behl](mailto:raulbehl@gmail.com)

**Suggested Timeline:**

| Project Title | Q1            | Q2            | Q3     | Q4 |
| ---------------  | --------------- |:-------------:| :-------:| -----|
|**Adding virtual memory support to the processor and the C-model** |  Set up dev flow, Read about TLBs | Begin updating model and RTL to support VM | Complete support for single stage VA-PA | Test the entire flow and fix bugs |

### **Adding atomic load linked and store conditional instructions to MIPS**

**Description:** Atomic instructions are special hardware instructions that perform an operation on one or more memory locations atomically. An atomic operation either succeeds or fails in its entirety, regardless of what instructions are being executed by other processors. In MIPS there are paired instructions, Load Linked and Store Conditional, that can be used to perform atomic read-modify-write of word and doubleword cached memory locations. Addition of these instructions would ensure the coded sequences to have one of several synchronization primitives, including test-and-set, bit-level locks, semaphores, and sequencers/event counts. 

**Difficulty:** Intermediate 

**Skills Required:** C/C++, Verilog/VHDL, Synchronization 

**Links:** [ISA](http://www.cs.cmu.edu/afs/cs/academic/class/15740-f97/public/doc/mips-isa.pdf)

**Contact:** [Rahul Behl](mailto:raulbehl@gmail.com)

**Suggested Timeline:**

| Project Title | Q1            | Q2            | Q3     | Q4 |
| ---------------  | --------------- |:-------------:| :-------:| -----|
|**Adding atomic load linked and store conditional instructions to MIPS** |  Set up dev flow, Read about atomic ops | Add and test atomic ops to model | Start updating RTL for atomic ops | Integrate model checking and fix bugs |

***Still got questions? Check out our [FAQ](https://github.com/SimpleCPU/SimpleCPU/wiki/FAQs) page to get some help :)***

## Project Proposal Template

Writing a good project proposal is the most essential part. You have to elaborate your project and yet be brief about it. When applying for SimpleCPU the project proposal must follow the following template:

* **Title**: SimpleCPU:<Project Title>
* Student Information
   - Name
   - Email
   - Contact number
   - **TimeZone**
   - IRC nick
   - Other information
* University Information
   - University Name
   - Degree and Major (if any)
   - Graduation Year
* Project Abstract
* Detailed project description
* Detailed Project Timeline, goals and milestones
* Your contribution to SimpleCPU (solved issues, bugs, docs, etc)
* Any other information that you find relevant which would amaze us