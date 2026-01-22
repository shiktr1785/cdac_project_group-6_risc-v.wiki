# Instruction Decoder Diagram

```mermaid
graph LR
    subgraph Decoder [DECODER UNIT]
        direction LR
        MainBody["Internal Decoding Logic &<br/>Control State Machine"]
    end

    %% Left Side Interface
    
    %% Left Side Interface
    subgraph L_Signals [Global Clock]
        direction TB
        I_clk([clk])
    end

    subgraph L_Signals [Instruction Memory]
        direction TB
        I_clk([clk])
        I_instr(["instr [31:0]"])
        I_valid([instr_valid])
        
        O_next([next_instr])
    end

    %% Right Side Interface
    subgraph R_Signals [ALU & Register]
        direction TB
        O_imme(["imme_data [31:0]"])
        O_op(["opcode [3:0]"])
        O_rs1rs2rd(["rs1_rs2_rd [14:0]"])
        O_rsv([rs_addr_valid])
        O_rwe([rd_wr_en])
        O_rsst([rs_store])
        O_rdsel([rd2_imme_sel])
        O_done([op_done])

    end

    %% Connections
    I_clk --"clk_i"--> Decoder
    I_instr --"32"--> Decoder
    I_valid ----> Decoder
    O_next <---- Decoder
    

    Decoder --"32"--> O_imme
    Decoder --"4"--> O_op
    Decoder --"15"--> O_rs1rs2rd
    Decoder ----> O_rsst
    Decoder ----> O_rsv
    Decoder ----> O_rwe
    Decoder <---- O_done
    Decoder ----> O_rdsel

    %% Styling for "Bigness"
    style Decoder fill:#e1f5fe,stroke:#01579b,stroke-width:4px,color:#01579b,font-weight:bold
    style MainBody fill:#fff,stroke:none
    style L_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5
    style R_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5

```

# Description

- `op_done` is input to `Decoder` from `REG-FILE`
- `next_inst` is output of `Decoder` to `instruction-memory`