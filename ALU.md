# ALU Diagram

```mermaid
graph LR
    subgraph ALU [ALU]
        direction LR
        MainBody["Arithmetic Unit<br/>Logic Unit<br/>Control Unit"]
    end

    %% Left Side Interface
    subgraph L_Signals [Instruction Decoder]
        direction TB
        I_imme(["imme_value [31:0]"])
        I_rs_value(["rs_data [31:0]"])
        I_rs_valid([rs_data_valid])
        I_rs_sel([rs_data_sel])
        I_op(["opcode [10:0]"])        
    end

    %% Right Side Interface
    subgraph R_Signals [Register File]
        direction TB
        O_out(["alu_data_out [31:]"])
        O_valid([alu_data_valid])
        O_op_d([op_done])
    end

    %% Connections
    I_imme --"32"--> ALU
    I_rs_value --"32"--> ALU
    I_rs_valid ----> ALU
    I_rs_sel ----> ALU
    I_op ----> ALU

    ALU --"32"--> O_out
    ALU ----> O_valid
    ALU ----> O_op_d

    %% Styling for "Bigness"
    style ALU fill:#e1f5fe,stroke:#01579b,stroke-width:4px,color:#01579b,font-weight:bold
    style MainBody fill:#fff,stroke:none
    style L_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5
    style R_Signals fill:none,stroke:#ccc,stroke-dasharray: 5 5

```
