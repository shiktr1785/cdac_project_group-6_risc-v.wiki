# Instruction Memory Diagram

```mermaid
graph LR
    subgraph Instruction [Instr-Mem]
        direction LR
        MainBody["Instruction Memory<br/> Instruction storage ram "]
    end


    %% Left Side Interface
    subgraph L_Signals [Global Clock & Inputs]
        direction TB
        I_clk([clk])
        I_rstn([reset_n])
        I_store_en([store_en])
        I_store_addr(["store_address [5:0]"])
        I_store_dat(["store_data [31:0]"])
    end

    %% Right Side Interface
    subgraph R_Signals [Instruction Decoder]
        direction TB
        O_instr(["instr [31:0]"])
        O_val(["instr_valid"])
        O_sel([next_instr])
    end

    I_clk ----> Instruction
    I_rstn ----> Instruction
    I_store_en ----> Instruction
    I_store_addr --"6"--> Instruction
    I_store_dat --"32"--> Instruction
    Instruction --"32"--> O_instr
    Instruction ----> O_val
    Instruction <---- O_sel

    %% Styling for "Bigness"
    style Instruction fill:#e1f5fe,stroke:#01579b,stroke-width:4px,color:#01579b,font-weight:bold
    style MainBody fill:#fff,stroke:none
    style L_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5
    style R_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5
```
