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
        I_rs(["rs_addr [4:0]"])
        I_valid([rs_addr_valid])
        I_rs_sel([rs_addr_sel])
        I_rd(["rd_addr [4:0]"])
        I_we([wr_en])
        I_out([alu_out 31:0])
        I_val([alu_valid])
        
    end

    %% Right Side Interface
    subgraph R_Signals [ALU & Register]
        direction TB
        O_rs(["rs_data [31:0]"])
        O_sel([rs_data_sel])
        O_rsv([rs_data_valid])
    end

    %% Connections
    I_clk --"clk_i"--> REG-FILE
    I_rs--"5"--> REG-FILE
    I_valid ----> REG-FILE
    I_rs_sel ----> REG-FILE
    I_rd ----> REG-FILE

    REG-FILE --"32"--> O_rs
    REG-FILE ----> O_sel
    REG-FILE ----> O_rsv

    %% Styling for "Bigness"
    style REG-FILE fill:#e1f5fe,stroke:#01579b,stroke-width:4px,color:#01579b,font-weight:bold
    style MainBody fill:#fff,stroke:none
    style L_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5
    style R_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5
```
