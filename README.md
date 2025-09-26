# Lab 05 - Combinatorial Logic

In this lab, you’ve learned real world applications of digital logic, as well
as how to assemble your own Verilog modules. In addition, you’ve learned how
the constraints file maps your inputs and outputs to real pins on the FPGA.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Summary
In this lab we took truth tables and created k-maps corresponding to each. We then derived simplified boolean 
expressions from these k-maps that would serve as the boolean expressions for our circuits a and b.
 We then, in the top.v file, assigned the input switches to the input variables as well as the LEDs to the ouputs. In this 
file we also assigned a wire to the ouput of circuit a to connect to the input A variable of circuit b. We also 
had to manually uncomment the command lines that physically allocate the switches and LED pins to the 
sw[n] and led[n] commands respectively for the ports that we used; this was in the constraints file.

## Lab Questions

### 1 - Explain the role of the Top Level file.
The top level file assigns the variables to the switches and the ouputs to the LEDS. It also allows for a wire to be created
that effectively connects the ouput of circuit a to the input A of circuit b.
### 2 - Explain the function of the Constraints file.
The constraints file physically connects the switches and LEDs on the board to the sw[n] and led[n] commands inputted through 
individual lines. A line that allocates a sw command to a physical pin (sw[0] to V17) also sets a voltage standard for that logic pin.
### 3 - Was the selection of Minterm and Maxterm correct for each circuit? What would you have chosen?
The selection of Maxterms for circuit b was correct as there were less 0s than 1s. The selection of using Minterms 
for circuit a was incorrect as the logic table contained mostly 0s, meaning that usage of Maxterms would have been
 quicker/easier.
