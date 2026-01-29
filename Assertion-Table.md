# Assertion Table

## Instruction Memory Assertions

Assertion Name | Intent | SVA Logic
-- | -- | --
instr_valid_one_cycle | instr_valid must be a 1-cycle pulse | `$rose(instr_valid)`
instr_valid_after_next_instr | Instruction valid only after next_instr | `instr_valid`
next_instr_one_cycle | next_instr must be 1 cycle wide | `$rose(next_instr)`
instr_valid_not_overlapping | No back-to-back instr without next_instr | `instr_valid`
instr_data_stable_when_valid | Instruction stable during instr_valid | `instr_valid`

## Decoder Assertions

Assertion Name | Intent | SVA Logic
-- | -- | --
decode_only_when_instr_valid | Decoder works only on valid instruction | `instr_valid`
imme_sel_only_for_I_type | Immediate select only for I-type | `rd2_imme_sel`
rs_addr_valid_with_instr | Source addr latched only when valid | `rs_addr_valid`
rs_latch_only_when_valid | rs1/rs2 latch only if rs_addr_valid | `!rs_addr_valid`
rd_latched_always | rd address always latched | `1'b1`
rd_wr_en_valid_op | Write enable only for legal ops | `rd_wr_en`

## Register File – Addressing & Read Rules

Assertion Name | Intent | SVA Logic 
-- | -- | --
rs1_addr_never_zero | rs1 must never be x0 | rs1_addr != 5'd0;`
rd_addr_never_zero | rd must never be x0 | rd_addr != 5'd0;`
rs2_zero_returns_zero | rs2=0 → data must be 0 | `(rs2_addr==0)`
rs_reads_always_valid | rs ports always readable | `1'b1
rs_addr_only_on_valid | rs addresses change only when valid | `!rs_addr_valid`

## ALU Assertions

Assertion Name | Intent | SVA Logic
-- | -- | --
alu_operand_mux | Operand select correctness | `rd2_imme_sel`
alu_valid_one_cycle | alu_data_valid is 1-cycle | `$rose(alu_data_valid)`
alu_data_stable_when_valid | Output stable when valid | `alu_data_valid`

## Operation Completion & Control Flow

Assertion Name | Intent | SVA Logic
-- | -- | --
op_done_one_cycle | op_done is 1-cycle pulse | `$rose(op_done)`
op_done_after_write | Operation completes after write | `op_done`
next_instr_after_op_done | Next instruction triggered by op_done | `op_done`
no_instr_overlap | No new instr before op done | `instr_valid`


