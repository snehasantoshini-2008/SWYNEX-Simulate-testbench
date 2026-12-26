
# SWYNEX Task 03: Simulate Testbench

This repository contains the Verilog design and testbench files, simulation output, waveform data, and validation records prepared for **Task 03 – Simulate Testbench** as part of my SWYNEX internship.

## Files Included

* `practice-data.csv`, `data-dictionary.csv`, `validation-template.csv` — Original practice and reference files provided for the task, retained without modifications.
* `controller_logic.v` — Synthesizable Verilog module implementing the digital controller logic.
* `controller_logic_tb.v` — Testbench developed to execute and verify all 18 test cases, including the original practice vectors and additional test scenarios.
* `simulation.txt` — Simulation output log containing the results of the executed test cases.
* `dump.vcd` — Value Change Dump file generated during simulation, containing signal transition information for waveform analysis.
* `validation_results.csv` — Completed validation record containing the test cases, expected results, observed outputs, and verification status.
* `simulation_screenshot.png` — Screenshot showing the simulation results and verification evidence.

## Tools & Simulation Environment

* **Simulation Platform:** EDA Playground
* **HDL:** Verilog
* **Simulator:** Icarus Verilog 12.0
* **Waveform Viewer:** EPWave
* **Waveform Format:** VCD (Value Change Dump)

## Simulation & Verification Process

* **Design Compilation:** The Verilog design and testbench were compiled using the Icarus Verilog simulator.
* **Testbench Execution:** The testbench was executed to check the controller's behaviour under different input combinations.
* **Simulation Logging:** The generated output was saved in `simulation.txt` for reference and result verification.
* **Waveform Generation:** The simulation generated `dump.vcd`, which was opened in EPWave to inspect signal transitions.
* **Result Comparison:** Expected outputs were compared with observed simulation results and recorded in `validation_results.csv`.

## Test Cases & Validation

* **Practice Test Cases (T01–T16):** Executed all 16 original test vectors to verify the controller's expected behaviour under different input combinations.
* **Unknown Input Test (T17):** Checked the handling of an unknown input condition and verified the corresponding output.
* **Constraint Violation Test (T18):** Tested the additional constraint-related input condition and checked its simulation response.
* **Validation Status:** All 18 test cases were executed and verified successfully.

## Conclusion

Successfully completed the simulation and verification of the digital controller using Verilog HDL and Icarus Verilog. This task provided practical experience in testbench execution, simulation result analysis, waveform inspection, and validation of digital logic behaviour.
