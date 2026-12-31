# Assignment 2: Student-ID-Based Pipelined Arithmetic Using TL-Verilog

## Overview

This assignment implements a two-stage pipelined arithmetic circuit in **TL-Verilog using Makerchip**. The operation, pipeline depth and valid-control behaviour are selected from the student ID, as specified in the assessment.

The design calculates:

\[
Y = (A \times B) + C
\]

The arithmetic is divided across two pipeline stages so that the multiplication is performed first and the addition is performed in the next stage.

## Student Details

| Item | Value |
|---|---|
| Student ID | `25eg504d07` |
| Assigned operation | \(Y = (A \times B) + C\) |
| Pipeline depth | 2 stages |
| Valid-control condition | Accept input every cycle |
| Input values used in the implementation | A = 25, B = 5, C = 4 |
| Expected output | 129 |

**Parameter note:** The arithmetic values above follow the values used in the submitted implementation (`A = 25`, `B = 5`, `C = 4`). The assessment describes operand extraction for a five-digit numeric ID; since the institute ID is alphanumeric and contains more than five numeric characters, confirm the operand-extraction convention with the instructor if a different convention was specified in class.

## 1. Student-ID-Based Selection

According to the assessment rules:

- The last digit selects the arithmetic operation.
- The second-last digit selects the number of pipeline stages.
- The first digit selects the valid-control condition.

For this implementation, the selected configuration is:

- **Operation:** \(Y = (A \times B) + C\)
- **Pipeline:** 2 stages
- **Valid control:** Input data is accepted every cycle.

## 2. Arithmetic Operand Values

The values used by the design are:

| Operand | Value |
|---|---:|
| A | 25 |
| B | 5 |
| C | 4 |

The expected result is calculated manually:

\[
\begin{aligned}
Y &= (A \times B) + C \\
  &= (25 \times 5) + 4 \\
  &= 125 + 4 \\
  &= \boxed{129}
\end{aligned}
\]

The output should be treated as meaningful only when `valid_out = 1`.

## 3. Pipeline Architecture

The calculation is split into two stages:

| Pipeline stage | Operation | Output |
|---|---|---|
| Stage 1 (`@1`) | Multiply A and B | `product = A × B = 125` |
| Stage 2 (`@2`) | Add C to the delayed product | `y = product + C = 129` |

### Pipeline diagram

Place the pipeline architecture diagram here.

**Image path:** `images/pipeline_diagram.png`

The diagram should show the input operands A and B entering the multiplier in Stage 1. The product is then passed to Stage 2, where it is added to C to generate Y. The valid signal should be shown moving alongside the data through the pipeline.

![Two-stage pipeline diagram](images/pipeline_diagram.png)

## 4. TL-Verilog Implementation

The design is written in TL-Verilog and simulated in Makerchip. The first stage calculates the product, while the second stage adds the delayed product and C. The valid signal is delayed by one pipeline stage to keep it aligned with the output.

### Source-code screenshot

Place a clear screenshot of the complete TL-Verilog code here.

**Image path:** `images/tlverilog_code.png`

![TL-Verilog source code](images/tlverilog_code.png)

The source code is also maintained in the repository as `top.tlv` (if this is the filename used for the submitted design).

## 5. Simulation and Waveform

The design is simulated using the Makerchip environment. The waveform should be checked to confirm that:

- The input values are applied as expected.
- Stage 1 produces the multiplication result, 125.
- Stage 2 produces the final result, 129.
- `valid_out` is asserted when the output is meaningful.
- The data and valid signals remain aligned across the pipeline stages.

### Waveform screenshot

Place the Makerchip waveform screenshot here. Make sure the signal names, values and clock cycles are readable.

**Image path:** `images/waveform.png`

![Makerchip simulation waveform](images/waveform.png)

## 6. Cycle-by-Cycle Data Propagation

The following describes the intended pipeline behaviour. Exact cycle labels should be matched to the waveform captured from Makerchip.

| Pipeline activity | Data operation | Valid signal |
|---|---|---|
| Input accepted | A = 25, B = 5, C = 4 | `valid_in = 1` |
| Stage 1 | `product = 25 × 5 = 125` | Valid advances with the product |
| Stage 2 | `y = 125 + 4 = 129` | `valid_out = 1` when Y is valid |

Because the selected valid-control condition accepts input every cycle, a new input can enter the pipeline on each active cycle. Once the pipeline is filled, the design can produce a valid result every cycle, provided the input and valid signals are correctly aligned.

## 7. Pipeline Partitioning Justification

The arithmetic expression contains a multiplication followed by an addition. The design separates these operations into two stages:

1. **Stage 1:** Performs the multiplication \(A \times B\).
2. **Stage 2:** Adds C to the product.

This partition follows the required two-stage pipeline depth and keeps the operations in their natural dependency order. The product from Stage 1 is delayed and used in Stage 2, while the valid signal is delayed by the same number of pipeline boundaries to maintain alignment.

## 8. Expected Result

For the selected input values:

- `A = 25`
- `B = 5`
- `C = 4`

The expected output is:

\[
\boxed{Y = 129}
\]

The simulation result should be compared with this manually calculated value. The output is considered valid only when `valid_out` is high.

## 9. Conclusion

The assignment demonstrates the implementation of a student-ID-based arithmetic circuit using TL-Verilog. The required expression is divided into two pipeline stages: multiplication in the first stage and addition in the second stage. The expected result for the selected inputs is 129. The Makerchip waveform is used to verify the data flow and the alignment of the valid signal through the pipeline.

## Repository Structure

```text
.
├── README.md
├── top.tlv
└── images
    ├── pipeline_diagram.png
    ├── tlverilog_code.png
    └── waveform.png
```

Replace the three image placeholders with your actual screenshots/diagram, keeping the filenames and folder structure the same.
