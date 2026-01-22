# Instruction Memory Diagram

```mermaid
graph LR
    subgraph Instruction [Instr-Mem]
        direction LR
        MainBody["Instruction Memory<br/> Instruction storage rom "]
    end


    %% Left Side Interface
    subgraph L_Signals [Global Clock]
        direction TB
        I_clk([clk])
    end

    %% Right Side Interface
    subgraph R_Signals [Instruction Decoder]
        direction TB
        O_instr(["instr [31:0]"])
        O_val(["instr_valid"])
        O_sel([next_instr])
    end

    I_clk ----> Instruction

    Instruction --"32"--> O_instr
    Instruction ----> O_val
    Instruction <---- O_sel

    %% Styling for "Bigness"
    style Instruction fill:#e1f5fe,stroke:#01579b,stroke-width:4px,color:#01579b,font-weight:bold
    style MainBody fill:#fff,stroke:none
    style L_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5
    style R_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5
```
