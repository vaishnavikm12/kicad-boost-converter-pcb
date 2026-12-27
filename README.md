# Boost converter PCB design in KiCad

This project explores a step-up DC–DC converter through a KiCad PCB design. The design is shared as a Word document.

[Open the project report](Boost%20converter%20pcb%20design%20using%20kicad%20software%20design.docx) · DOCX

## Reading the design

A boost converter stores energy in the inductor while the switch conducts. When the switch opens, the inductor delivers energy through the rectifier to the output. The output capacitor smooths the voltage between switching cycles.

## Worked example

For an ideal boost converter in continuous conduction, `Vout = Vin / (1 − D)`, where `D` is the duty cycle. A 5 V input and a duty cycle of 0.5 give an ideal 10 V output. This calculation illustrates the topology. The uploaded design has no verified output rating here.

## Available files

The report is the only design artifact. Editable KiCad files, Gerbers and bench measurements are absent.

[Compare the step-down buck converter](https://github.com/vaishnavikm12/kicad-buck-converter-pcb)

---

[Explore my other projects](https://github.com/vaishnavikm12/vaishnavikm12#readme)
