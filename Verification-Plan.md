# Instruction Memory Verification Plan

| ID    | Feature / Requirement | Stimulus / Space | Coverage Item(s) | Test(s) | Metric Target | Status |
|------|-----------------------|------------------|------------------|---------|---------------|--------|
| IM_01 | Instruction width 32-bit | Random 32-bit patterns | Instruction width coverage | Basic instr fetch test | 100% | OPEN |
| IM_02 | instr_valid single-cycle pulse | Back-to-back and spaced instr | instr_valid pulse width | instr_valid pulse test | 100% | OPEN |
| IM_03 | instr_valid de-asserts correctly | Continuous stream | No multi-cycle instr_valid | Protocol violation test | 0 violations | OPEN |
| IM_04 | next_instr handshake correctness | Decoder driven next_instr | next_instr ordering | Handshake sequencing test | 100% | OPEN |
| IM_05 | No issue without next_instr | Random decoder stalls | next_instr gating | Backpressure test | 100% | OPEN |


# ALU

| ID     | Feature / Requirement     | Stimulus / Space        | Coverage Item(s)           | Test(s)              | Metric Target | Status |
|--------|---------------------------|-------------------------|----------------------------|----------------------|---------------|--------|
| ALU_01 | Opcode functionality      | All valid opcodes       | Opcode functional coverage | ALU functional test  | 100%          | OPEN   |
| ALU_02 | Operand selection         | Toggle rs2_imme_sel     | Operand source coverage    | Operand mux test     | 100%          | OPEN   |
| ALU_03 | Two-cycle latency         | Latency measurement    | Exact 2-cycle latency      | Latency test         | 100%          | OPEN   |
| ALU_04 | alu_data_valid assertion  | Random operands         | Data valid timing          | Data valid test      | 100%          | OPEN   |
| ALU_05 | Output stability          | Hold inputs steady      | No spurious valid          | Stability test       | 100%          | OPEN   |
| ALU_06 | Back-to-back ops          | Continuous stream       | Stress coverage            | Stress test          | 100%          | OPEN   |

# Decoder

| ID     | Feature / Requirement              | Stimulus / Space            | Coverage Item(s)            | Test(s)                    | Metric Target | Status |
|--------|-----------------------------------|-----------------------------|-----------------------------|----------------------------|---------------|--------|
| DEC_01 | Sample instruction only when valid| Random instr_valid toggling | Valid sampling              | Invalid instr test         | 100%          | OPEN   |
| DEC_02 | Opcode width and range            | All opcode values           | Opcode coverage             | Opcode sweep test          | 100%          | OPEN   |
| DEC_03 | Illegal opcode handling           | Invalid opcodes             | Illegal opcode bin          | Negative opcode test       | 100%          | OPEN   |
| DEC_04 | Immediate decode correctness      | Immediate instructions      | Immediate coverage          | Immediate decode test      | 100%          | OPEN   |
| DEC_05 | Register address decode           | Random addresses            | Address field coverage      | Reg addr test              | 100%          | OPEN   |
| DEC_06 | rs_addr_valid behavior            | Valid/invalid instr         | Addr validity coverage      | Addr validity test         | 100%          | OPEN   |
| DEC_07 | rs2_imme_sel correctness          | Mix instr types             | Mux select coverage         | Operand select test        | 100%          | OPEN   |
| DEC_08 | rd_wr_en behavior                 | Write/non-write instr       | Write enable coverage       | Reg write test             | 100%          | OPEN   |
| DEC_09 | next_instr on op_done             | Random ALU latency          | op_done-next_instr cross    | Completion handshake test  | 100%          | OPEN   |

# System End-to-End

| ID     | Feature / Requirement        | Stimulus / Space          | Coverage Item(s)           | Test(s)               | Metric Target | Status |
|--------|------------------------------|---------------------------|----------------------------|-----------------------|---------------|--------|
| SYS_01 | End-to-end instruction flow  | Random instruction stream | Full pipeline coverage     | E2E test              | 100%          | OPEN   |
| SYS_02 | Stall and resume             | Random op_done delays     | No instr loss              | Stall recovery test   | 100%          | OPEN   |
| SYS_03 | Backpressure handling        | Hold next_instr low       | Flow control coverage      | Flow control test     | 100%          | OPEN   |
| SYS_04 | Reset robustness             | Random reset timing       | Reset coverage             | Reset test            | 100%          | OPEN   |

