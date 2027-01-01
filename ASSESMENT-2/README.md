# Assignment 2 --- Student-ID-Based Pipelined Arithmetic

> **Coursework:** TL-Verilog / Digital Design\
> **Simulation environment:** Makerchip\
> **Student ID:** `25eg504d07`

## 1. Project Snapshot

This assignment implements a small arithmetic datapath as a two-stage
pipeline. The circuit evaluates the expression:

\[ Y = (A `\times `{=tex}B) + C \]

The operation, pipeline depth, and input-valid behaviour are selected
using the specified digits of the student ID.

  -----------------------------------------------------------------------------------
  Configuration                 ID digit Rule applied     Selected configuration
  item                                                    
  ---------------- --------------------- ---------------- ---------------------------
  Valid-control         First digit: `2` `0–2`: accept    Continuous input acceptance
  mode                                   every cycle      

  Pipeline depth      Second-last digit: `0–2`: two       2 stages
                                     `0` stages           

  Arithmetic             Last digit: `7` `6–7`: multiply, (Y=(A`\times `{=tex}B)+C)
  operation                              then add         
  -----------------------------------------------------------------------------------

## 2. Design Objective

The goal is to express the arithmetic calculation as separate pipeline
stages in TL-Verilog, simulate the design in Makerchip, and inspect the
waveform to check the data and valid signals.

The design is organised as follows:

-   **Stage 1:** Multiply the two operands, (P=A`\times `{=tex}B).
-   **Stage 2:** Add the delayed third operand, (Y=P+C).
-   **Valid tracking:** Carry the input-valid indication through the
    same pipeline so it stays aligned with the result.

## 3. Test Inputs and Expected Result

The current implementation uses these constant operands:

  Signal     Decimal value
  -------- ---------------
  A                     25
  B                      5
  C                      4

Expected arithmetic:

\[ P = 25 `\times 5`{=tex} = 125 \]

\[ Y = 125 + 4 = `\boxed{129}`{=tex} \]

**Expected output:** `129` (when `valid_out` indicates that the output
is valid).

> **Input-selection note:** The assignment description refers to
> extracting operands from a five-digit numeric ID, while the supplied
> student ID is alphanumeric. The values above are the constants used in
> the current implementation; confirm the operand-selection convention
> with the instructor if the assessment requires a different extraction
> rule.

## 4. Pipeline Architecture

``` text
          A = 25       B = 5
              \         /
               \       /
             +-----------+
             |  STAGE 1  |
             | Multiply  |
             +-----------+
                   |
              P = 125
                   |
                   |  delayed C = 4
                   v
             +-----------+
             |  STAGE 2  |
             |   Add     |
             +-----------+
                   |
               Y = 129
                   |
               valid_out
```

Pipelining separates the calculation into stages. Once the pipeline is
filled, successive transactions can overlap; with continuous valid
inputs, the design can produce a result every cycle after the pipeline
latency.

## 5. TL-Verilog Implementation Notes

The design uses a pipeline named `calc` and two stages.

### Stage 1 --- Operand setup and multiplication

-   Assign the operands to 8-bit signals.
-   Set `valid_in` when reset is inactive.
-   Compute the product and store it in a 16-bit signal.

### Stage 2 --- Addition and valid propagation

-   Bring the product from the preceding stage using the stage-delay
    notation.
-   Bring the matching delayed `C` operand forward.
-   Add the two values to produce `y`.
-   Delay `valid_in` by the same number of stages to produce
    `valid_out`.

The 8-bit operands can represent the selected small positive input
values. The 16-bit product/result path provides sufficient width for
this example.

## 6. Verification in Makerchip

Open the TL-Verilog design in Makerchip, run the simulation, and inspect
the generated waveform. Check that:

1.  The input signals show `A = 25`, `B = 5`, and `C = 4`.
2.  The multiplication result is `125`.
3.  The second stage adds the corresponding delayed `C` value.
4.  The final result is `129`.
5.  `valid_in` is asserted when reset is inactive.
6.  `valid_out` is aligned with the output transaction.

## 7. Evidence / Screenshots

Add your own Makerchip screenshots in the locations below. Use the exact
titles as captions so the evidence is easy to follow.

### Screenshot 1 --- TL-Verilog Source Code

`![Screenshot 1 — TL-Verilog Source Code](screenshots/01-tlverilog-source.png)`

*Place a screenshot showing the complete two-stage TL-Verilog
implementation.*

### Screenshot 2 --- Makerchip Simulation Result

`![Screenshot 2 — Makerchip Simulation Result](screenshots/02-makerchip-simulation.png)`

*Place a screenshot showing the simulation has run successfully.*

### Screenshot 3 --- Pipeline Waveform

`![Screenshot 3 — Pipeline Waveform](screenshots/03-pipeline-waveform.png)`

*Place a waveform screenshot with the input operands, product, output,
reset, and valid signals visible.*

### Screenshot 4 --- Final Output Verification

`![Screenshot 4 — Final Output Verification](screenshots/04-final-output.png)`

*Place a close-up showing the output value `129` while `valid_out` is
asserted.*

> Create a folder named `screenshots` in the repository and save the
> images using the filenames shown above. If your screenshots use
> different filenames, update the image paths in this README.

## 8. Important Signals

  -----------------------------------------------------------------------
  Signal                  Purpose                 Expected value /
                                                  behaviour
  ----------------------- ----------------------- -----------------------
  `reset`                 Resets the design       Active during reset

  `a`                     First operand           `25`

  `b`                     Second operand          `5`

  `c`                     Third operand           `4`

  `product`               Intermediate            `125`
                          multiplication result   

  `y`                     Final arithmetic result `129`

  `valid_in`              Indicates an accepted   High when reset is
                          input transaction       inactive

  `valid_out`             Indicates a valid       Delayed to match the
                          output transaction      pipeline result
  -----------------------------------------------------------------------

## 9. Key Concepts Demonstrated

-   **TL-Verilog:** A hardware-description language that provides a
    pipeline-oriented way to describe hardware.
-   **Pipeline stage:** One step in a multi-stage hardware operation.
-   **Clock cycle:** A timing interval in which registered pipeline data
    advances.
-   **Valid signal:** Indicates whether the associated data represents a
    real transaction.
-   **Throughput:** The rate at which completed results are produced. A
    filled pipeline accepting an input each cycle can sustain one result
    per cycle.

## 10. Conclusion

The assignment demonstrates a two-stage pipelined arithmetic circuit in
TL-Verilog. The first stage calculates the product of `A` and `B`, and
the second stage adds `C`. For the current test operands, the expected
result is **129**. Makerchip simulation and waveform inspection are used
to verify the arithmetic result and the alignment of the valid signal.

------------------------------------------------------------------------

**Repository contents (suggested)**

``` text
Assignment-2/
├── README.md
├── src/
│   └── arithmetic_pipeline.tlv
└── screenshots/
    ├── 01-tlverilog-source.png
    ├── 02-makerchip-simulation.png
    ├── 03-pipeline-waveform.png
    └── 04-final-output.png
```

*The folder and source filenames above are a suggested, distinct
organisation. Rename them to match the files you actually upload.*
