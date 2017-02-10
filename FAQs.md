## Some of the Frequently Asked Questions regarding SimpleCPU

### How this whole thing of GSoC works? How do I write a proposal?
Please, take a look at https://summerofcode.withgoogle.com/how-it-works/ 
We have attached a proposal template at the bottom of the page. It would help you write a good proposal. 

### How should I start in order to make a proposal for SimpleCPU?
Basically, a first good step for all projects is to get familiar with the SimpleCPU development work flow.  Start reading the [SimpleCPU wiki](https://github.com/SimpleCPU/SimpleCPU/wiki), get the work flow set up. Try running few tests on mips implementation to get a feel of SimpleCPU's co-simulation environment. Check our [issues page](https://github.com/SimpleCPU/SimpleCPU/issues), pick up an issue depending on your interest and start contributing. You can always contact us via our freenode channel @freenode.net ##simplecpu to get any help you need. 

### I am unable to setup the modelsim workflow even after following the steps mentioned in wiki?
Setting up modelsim on linux could be tricky but if you follow the steps exactly as mentioned in the wiki it should just work fine. Though if you still face issues, feel free to contact us either on our freenode channel @freenode.net ##simplecpu or by mailing us - simplecpu@googlegroups.com Make sure you do have the logs ready as our devs would definitely ask for a failing log. 
 
### How does the SimpleCPU's co-simulation environment works?
The SimpleCPU simulation is carried out in the following way. The entire simulation can be started by simply running the "run.pl" perl script. The script compiles the model version (the C-models present inside the iss/src/) and dumps the .so file. This .so file is used by the simulator for C-DPI calls. The testbench has certain calls to the model's API for checking the sanity of the RTL simulation. As soon as an instruction retires from the CPU, the model is allowed to run for one cycle. The model loads the instruction from the current PC and then executes it. This is how we are able to check the current PC, the current opcode and the different registers/immediate values used by the instruction. It removes the need for having a self-checking test since now the checking is performed by model itself!

### I am interested in the new processor implementation project. How should I start?
First of all you should have the SimpleCPU development flow set up and working. Then you could probably start looking at the Instruction set architecture of your chosen implementation. This should give you a good heads up about the project. 

##Project Proposal Template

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
