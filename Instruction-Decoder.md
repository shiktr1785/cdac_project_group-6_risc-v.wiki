# Instruction Decoder Diagram

```mermaid
graph LR
    subgraph Decoder [DECODER UNIT]
        direction LR
        MainBody["Internal Decoding Logic &<br/>Control State Machine"]
    end

    %% Left Side Interface
    subgraph L_Signals [Instruction Memory]
        direction TB
        I_clk([clk])
        I_instr([instr 31:0])
        I_valid([instr_valid])
        I_done([op_done])
        O_next([next_instr])
    end

    %% Right Side Interface
    subgraph R_Signals [ALU & Register]
        direction TB
        O_imme([imme_value 31:0])
        O_op([opcode 10:0])
        O_rd([rd_addr 4:0])
        O_rs([rs_addr 4:0])
        O_sel([rs_sel])
        O_rsv([rs_addr_valid])
    end

    %% Connections
    I_clk ----> Decoder
    I_instr ----> Decoder
    I_valid ----> Decoder
    I_done ----> Decoder
    O_next <---- Decoder

    Decoder ----> O_imme
    Decoder ----> O_op
    Decoder ----> O_rd
    Decoder ----> O_rs
    Decoder ----> O_sel
    Decoder ----> O_rsv

    %% Styling for "Bigness"
    style Decoder fill:#e1f5fe,stroke:#01579b,stroke-width:4px,color:#01579b,font-weight:bold
    style MainBody fill:#fff,stroke:none
    style L_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5
    style R_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5

```