Abstract

This mini-project focuses on the design and implementation of a combinational logic circuit capable of performing both binary addition and subtraction using a single mode-control input. The main objective of this project is to understand how arithmetic operations can be performed efficiently using basic digital logic components.

The proposed circuit is designed using XOR gates and full adders. A mode-control input is used to select the required operation, where one mode performs binary addition and the other performs binary subtraction. The XOR gates help control the input bits according to the selected operation, while the full adders perform the required arithmetic calculations.

The circuit is based on the concept of 2's complement subtraction, which allows both addition and subtraction to be performed using the same hardware arrangement. The functionality of the designed circuit is verified by testing different combinations of binary inputs and mode-control signals.

Through this project, we gain practical knowledge of digital arithmetic circuits, logic gates, full adders, and the working principles of arithmetic circuits used in computer systems and processors.

Table of Contents


Nos.	Title	                       Page nos.
1.	Introduction	                              
2.	Problem Statement	                              
3.	Objectives	                              
4.	Literature Survey/ Existing System	                              
5.	System Requirements	                               
6.	System Design	                              
7.	Implementation	                              
8..	Result & Discussion	                              
9.	Conclusion	                               
10.	References	                             
11.	Appendix	                              

1.	INTRODUCTION


Digital computers process information in binary form, using 0s and 1s. Arithmetic operations such as addition and subtraction are essential functions of a computer’s arithmetic logic unit (ALU). These operations are implemented with combinational logic circuits made from logic gates and adders.
This mini-project presents a 4-bit binary adder–subtractor circuit that performs both addition and subtraction using a single mode-control input. The circuit uses four full adders and four XOR gates. The mode input determines whether the second operand is passed unchanged or complemented before it reaches the full-adder chain.
For mode M = 0, the circuit performs A + B. For mode M = 1, it performs A − B by using the 2’s complement identity A − B = A + (NOT B) + 1. Thus, the same hardware can perform two arithmetic operations.

 
Figure 1. Functional block diagram of the 4-bit adder–subtractor.







2.	PROBLEM STATEMENT

The objective of this project is to design a combinational circuit that can perform binary addition and binary subtraction using one common arithmetic circuit. Separate adders and subtractors require additional hardware. The problem is to combine both operations in a single circuit and select the required operation through a mode-control input.
The circuit must accept two 4-bit binary numbers, A and B, and one control bit M. It must produce a 4-bit result and a final carry output. When M = 0, the result must represent A + B. When M = 1, the result must represent A − B using 2’s complement arithmetic.
The designed circuit should be tested with different input combinations to confirm that the mode-control input selects the correct operation and that the output agrees with the expected binary result.

Design equation:
S = A + (B ⊕ M) + M

Here, XOR is applied bit by bit to B, so B ⊕ M means each bit of B is XORed with the same mode bit M. The initial carry input is also connected to M.














3.	OBJECTIVES

•	To understand the basic principles of binary addition and subtraction.
•	To study the operation of XOR gates and full adders in arithmetic circuits.
•	To design a single 4-bit circuit that performs both addition and subtraction.
•	To use a mode-control input to select the required arithmetic operation.
•	To understand subtraction using the 2’s complement method.
•	To construct or simulate the circuit using suitable digital logic components or simulation software.
•	To verify the output for different combinations of binary inputs and control signals.
•	To relate the working of the circuit to arithmetic logic units used in computers.

 
Figure 2. XOR gate controlled by the mode input.

Expected outcome: a correctly functioning 4-bit circuit that performs both arithmetic operations with shared hardware.

4.	LITERATURE SURVEY / EXISTING SYSTEM

Binary arithmetic circuits are fundamental building blocks of digital systems. A half adder adds two single-bit inputs, while a full adder adds two input bits along with a carry input. By connecting full adders in sequence, multi-bit binary addition can be performed.
A conventional approach may use separate circuits for addition and subtraction. This can increase the number of hardware components. A combined adder–subtractor uses the same full-adder chain for both operations. XOR gates conditionally complement the bits of the second operand, and the mode input also controls the initial carry.
In subtraction mode, complementing B and adding 1 forms the 2’s complement of B. This allows subtraction to be carried out by the adder. This method is widely used in digital arithmetic and is suitable for understanding the operation of an ALU.

System	Working principle	Observation
Separate adder and subtractor	Different hardware blocks perform addition and subtraction.	Simple concept, but uses more hardware.
Combined adder–subtractor	XOR gates and a mode input allow one full-adder chain to perform both operations.	Uses shared hardware and is compact.

The present project follows the combined adder–subtractor approach. The circuit is a basic educational model; practical processors may use more advanced arithmetic structures for higher speed and wider data sizes.

5.	SYSTEM REQUIREMENTS

A. Hardware requirements
•	Digital logic trainer kit or breadboard (if implementing physically).
•	XOR gates (for example, a 7486 IC or equivalent).
•	Full-adder ICs or equivalent gate-level full-adder circuits.
•	Regulated power supply compatible with the selected IC family.
•	Input switches and output LEDs or logic indicators.
•	Connecting wires and a suitable common ground.

B. Software requirements
•	A digital logic simulator such as Logisim Evolution, Proteus, or an equivalent tool (if simulation is used).
•	A computer to design, simulate, and record the circuit results.

C. Functional requirements
•	Two 4-bit inputs: A3–A0 and B3–B0.
•	One mode-control input M.
•	Four result outputs: S3–S0.
•	One final carry output Cout.

Note: The exact IC numbers and supply voltage must match the components actually used by the team. If the project is simulation-only, physical components are not required.

6.	SYSTEM DESIGN

The system consists of four XOR gates and four full adders connected as a 4-bit ripple-carry structure. Each bit of operand B is connected to an XOR gate. The other input of every XOR gate is the common mode-control signal M. The XOR outputs are connected to the B inputs of the corresponding full adders.

 
Figure 3. Simplified 4-bit ripple-carry adder–subtractor arrangement.

The initial carry input C0 is connected to M. The carry output of each full adder is connected to the carry input of the next higher bit. The four sum outputs form the final 4-bit result.
Operation:
•	M = 0: B ⊕ 0 = B and C0 = 0. Therefore, S = A + B.
•	M = 1: B ⊕ 1 = NOT B and C0 = 1. Therefore, S = A + NOT B + 1 = A − B.
For unsigned subtraction, a final carry-out of 1 generally indicates no borrow, while a carry-out of 0 indicates a borrow. The 4-bit result is the low four bits of the arithmetic result.

7.	IMPLEMENTATION

The circuit can be implemented by following these steps:

•	Provide two 4-bit binary inputs A and B.
•	Connect each bit of B to one input of an XOR gate.
•	Connect the mode-control input M to the second input of all four XOR gates.
•	Connect the four XOR outputs to the B-side inputs of the four full adders.
•	Connect A3–A0 directly to the corresponding A inputs of the full adders.
•	Connect M to the carry input of the least significant full adder (C0).
•	Connect the carry output of each stage to the carry input of the next stage.
•	Observe the four sum outputs and final carry output.
•	Test the circuit first with M = 0 and then with M = 1 using several input combinations.

Example 1 – Addition:
A = 0101 (5),   B = 0011 (3)
M = 0  →  0101 + 0011 = 1000 (8)

Example 2 – Subtraction:
A = 0101 (5),   B = 0011 (3)
M = 1  →  0101 − 0011 = 0010 (2)

These examples demonstrate how changing only the mode input changes the operation performed by the shared circuit.

8.	RESULTS & DISCUSSION

The circuit is verified by applying different 4-bit input values in both modes. The expected outputs are calculated using ordinary binary arithmetic and compared with the circuit outputs.

A	B	M	Operation	Expected 4-bit result
0101	0011	0	5 + 3	1000
0110	0010	0	6 + 2	1000
0011	0001	0	3 + 1	0100
0101	0011	1	5 − 3	0010
1001	0011	1	9 − 3	0110
0111	0010	1	7 − 2	0101

Discussion: The test cases show that M = 0 selects addition and M = 1 selects subtraction. In subtraction mode, the XOR gates complement B and the initial carry adds the required 1 for 2’s complement subtraction. For unsigned operations, results outside the 0–15 range wrap within the 4-bit result; the carry/borrow information must therefore also be considered.
The result table should be updated if the actual simulation or hardware test produces different observations. Include screenshots or photographs of the completed circuit in the final submitted report if available.

 
9.	CONCLUSION

The mini-project successfully demonstrates the design principle of a 4-bit binary adder–subtractor using a mode-control input. By combining XOR gates with full adders, the same circuit can perform both binary addition and subtraction.
When the mode input is LOW (M = 0), the circuit adds the two binary operands. When the mode input is HIGH (M = 1), it complements the second operand and adds an initial carry of 1, thereby performing subtraction using the 2’s complement method.

This project strengthens the understanding of combinational logic, XOR gates, full adders, carry propagation, and binary arithmetic. It also shows how arithmetic operations can share hardware in the arithmetic logic unit of a computer.
Possible future improvements include extending the circuit to 8-bit or 16-bit operations, studying faster carry-lookahead designs, and integrating the circuit with other ALU functions.

 
10.	REFERENCES

•	M. Morris Mano and Michael D. Ciletti, Digital Design, Pearson.
•	Thomas L. Floyd, Digital Fundamentals, Pearson.
•	R. P. Jain, Modern Digital Electronics, McGraw Hill Education.
•	Computer Organisation and Architecture course notes and classroom materials provided by the subject instructor.
•	Digital logic simulator documentation for the software actually used by the project team (for example, Logisim Evolution documentation, if applicable).

Note: Retain only the books, notes, and software documentation that were actually consulted while preparing or implementing the project.

 
11.	APPENDIX

A.	Full-adder truth table
A	B	Cin	Sum	Cout
0	0	0	0	0
0	0	1	1	0
0	1	0	1	0
0	1	1	0	1
1	0	0	1	0
1	0	1	0	1
1	1	0	0	1
1	1	1	1	1

B.	Important Boolean expressions

•	XOR-controlled B input: B'i = Bi ⊕ M
•	Initial carry: C0 = M
•	Sum output: S = A + (B ⊕ M) + M
•	Full-adder sum: Sum = A ⊕ B' ⊕ Cin
•	Full-adder carry: Cout = AB' + ACin + B'Cin

C.	Mode selection

Mode M	B input to adder	Initial carry	Selected operation
0	B	0	Addition: A + B
1	NOT B	1	Subtraction: A − B
D. Team details: Add the names, roll numbers, class/section, and contribution of each team member here. Add actual circuit screenshots or hardware photographs after implementation.

Simulation & Output Screenshots:

Test-1:

<img width="788" height="542" alt="image" src="https://github.com/user-attachments/assets/cd009226-52cb-42ae-ae20-416b8331ebbc" />

Test-2:

<img width="811" height="562" alt="image" src="https://github.com/user-attachments/assets/439665a4-d0ce-4323-b11b-0819e47932ad" />

Project Demonstration Video:

Circuit Diagram & Simulation: (https://drive.google.com/file/d/1OTAbLhOy2DyJcSnTpk74E2l577oIn04W/view?usp=sharing)

