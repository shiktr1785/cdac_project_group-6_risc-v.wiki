# REG-FILE Diagram

```mermaid
graph LR
    subgraph REG-FILE [REG-FILE]
        direction LR
        MainBody["Register File<br/> R0 - R31 <br/> x0 = 0"]
    end

    

    %% Left Side Interface
    subgraph L_Signals [Instruction Decoder]
        direction TB
        I_clk([clk])
        I_rs_valid([rs_addr_valid])
        I_rd(["rs1_rs2_rd [14:0]"])
        I_we([rd_wr_en])
        I_opd(["op_done"])
        I_rs(["rs_data_mux [31:0]"])
        I_rsst(["rs_store"])
        I_imme(["imme_data [31:0]"])
        
    end

    %% Right Side Interface
    subgraph R_Signals [ALU & Register]
        direction TB
        O_rs(["rs_data [31:0]"])
        
        O_asv([alu_data_valid])
        O_out(["alu_data_out [31:0]"])
        
    end

    %% Connections
    I_clk --"clk_i"--> REG-FILE
    I_rs <---- REG-FILE
    I_rsst ----> REG-FILE
    I_imme ----> REG-FILE
    I_rs_valid ----> REG-FILE
    I_we ----> REG-FILE
    I_opd<---- REG-FILE
    I_rd ----> REG-FILE
    
    REG-FILE <---- O_out
    REG-FILE --"32"--> O_rs
    
    REG-FILE <---- O_asv

    %% Styling for "Bigness"
    style REG-FILE fill:#e1f5fe,stroke:#01579b,stroke-width:4px,color:#01579b,font-weight:bold
    style MainBody fill:#fff,stroke:none
    style L_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5
    style R_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5
```

# Description

- `imme_data [31:0]` is input to `REG-FILE` from `Decoder`
- `rs_data_mux [31:0]` is input to `mux` from `REG-FILE`
- `op_done` is input to `Decoder` from `REG-FILE`
- `alu_data_out [31:0]` is input to `REG-FILE` from `ALU`
- `alu_data_valid` is input to `REG-FILE` from `ALU`
