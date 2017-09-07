Below C Level, or BCL, simulates the execution of x86 assembly instructions. Features of BCL include the [instruction text field](#instructionTextFieldHeader), the [instruction list](#instructionListHeader), simulation [buttons](#buttonHeader), the [register view](#registerHeader), the [program stack](#stackHeader), and the [status flags](#statusFlagsHeader).

# <a name="instructionTextFieldHeader"></a> Entering New Instructions
A text field is located in the top left corner so the user may add instructions to the instruction list. Error checking is provided in order to ensure correct instructions are entered into the list. This feature is also provided if the user chooses to import a text file using the "Load" option in the "File" menu. The instruction is parsed and an error message appears with the given reason so the user may correct the error. 

# <a name="instructionListHeader"></a> Instruction List
Any x86 instructions added to the list will appear below the instruction text field in the instruction list. [Buttons](#buttonHeader) or the simulation menu may be used for moving forward and backward through the list. Editing, deleting, and toggling a breakpoint can be accessed by [right-clicking](#rightClickHeader) the desired instruction. [Detailed information](#iLTooltips) regarding an instruction appears when the mouse clicks on the specified instruction. Beginning another program or [multiple programs](#tabHeader) with their own specific stack and register panes, instruction lists, and status flags is possible by creating or loading a new file. 

### <a name="buttonHeader"></a> Buttons
To progress through the instruction list, the user may choose to use the five buttons provided at the bottom of the file or use the options in the simulation menu. 
- The leftmost button restarts the simulation of the instructions at any point in the execution. The stack, registers, and history return to their initialized state. 
- The next button, or _rewind_ button, allows the user to step back by one instruction in the simulation. This gives the user the opportunity to identify how the execution of a specific instruction affects the program stack and registers. 
- The _play_ button will scroll back to the current instruction when the user has scrolled to another position in the instruction list and wishes to reach the next instruction to be executed quickly.
- The _fast forward_ button steps forward through the execution by one instruction. Relevant registers and the stack are updated.
- The rightmost button runs to the end of the instruction list. It simulates the execution of the entirety of the provided code.

### <a name="rightClickHeader"></a> Right-click Menu
The right-click menu can be accessed by simply right-clicking an instruction in the instruction list.
- Editing: In order to edit an instruction, select the "Edit" option in the right-click menu. The specified instruction will appear in the text field above the instruction list, and the background color will change to blue in edit mode. To ensure the edited instruction is valid, the instruction is parsed. If invalid, an error message will appear below the text field and the background color of the text field will change to red. It remains in edit mode until a valid instruction is entered.
- Deleting: Right-click the desired instruction to be deleted and select the "Delete" option from the menu. The instruction will be deleted from the list.
- Toggle Breakpoint: Breakpoints may be toggled on and off in the right-click menu. If a breakpoint is toggled on, clicking the run to end button will stop the simulation at the breakpoint. Breakpoints assist in ensuring the execution of a program runs as expected and understanding how a set of instructions affect the program stack, registers, and flags. 

### <a name="iLTooltips"></a> Instruction List Tooltips
Detailed information describing an x86 instruction can be accessed by clicking on the desired instruction. Details such as an instruction's operation, any value(s), their sources, and the updated value's destination can be discovered here.
 
### <a name="tabHeader"></a> Multiple Tabs
New instruction lists can be created by selecting the "+" tab or loading an imported text file. Simulations of these programs remain separate and the tabs can be switched between with instruction lists, register and stack panes, and status flags that are specific to an individual program displayed. 

# <a name="registerHeader"></a> Register View
The register view displays the set of x64/86 architecture registers. The most prominent registers are presented at the top of the register view to allow the user to see how the current or next instruction will affect relevant registers. In order to demonstrate how the current instruction which uses a register which hasn't been used in the past several progressions, the register which will be used is displayed at the top to show the register's previous value before altering the value stored in it. The origin of the register view refers to the most recent instruction line of the instruction list that used the register.

### Register View Tooltips ###
The 64-bit registers of x64/86 architecture are displayed in the table, but the lower 32, 16, and 8 bits of each register are addressable. By hovering over any register, the user can see the values currently stored lower bits of each register. The stack pointer and its lower portions can be viewed in the register view as well.

# <a name="stackHeader"></a> Stack View
The program stack can be viewed in the upper right-hand corner of the BCL window. Values are pushed on or popped off the top of the stack. The rsp register which is displayed in the register view, is the stack pointer and always points to the top of the stack. When values are added to the top of the stack, it grows downward. 

The stack view is ordered by descending addresses. The start and end columns indicate the starting and ending addresses of a value. The origin column displays the instruction line of the last instruction to alter the value at the specified address.

# <a name="statusFlagsHeader"></a> Status Flags
The status flags located below the register view indicate the result of the last instruction. The flags alternate between 1 and 0. 1 signifies the flag is set while 0 signifies the flag is not set.
- SF: The sign flag is set to the most significant bit, or the sign bit, of the result. 0 indicates a positive value while 1 indicates a negative value. 
- ZF: The zero flag is set to 1 if the result is 0. 
- OF: The overflow flag is set if the result is too large or too small to fit in the destination operand. Two's complement or signed arithmetic will set this flag. 
- CF: The carry flag is set when overflow occurs for unsigned arithmetic. It will be set when the instruction operation produces a carry or borrow-out of the most significant bit of the result, and the result is too large to be stored in the destination. 