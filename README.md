# Havlena-Odeh_MBE-Analysis

This project implements the Havlena and Odeh material balance method in Python to evaluate a saturated oil reservoir with a gas cap. The method is widely used in reservoir engineering to estimate the Original Oil in Place (OOIP, N) and the gas-cap size ratio (m) by linearizing the material balance equation.

The program takes reservoir pressure, production data, and PVT properties as inputs, then calculates expansion terms and underground withdrawal. By plotting F/Eo versus Eg/Eo, the code fits a straight line where:
-The intercept = N (OOIP)
-The slope = N·m, giving the gas-cap size ratio

The project also includes a visualization step that generates the Havlena-Odeh diagnostic plot with regression fit, providing a clear understanding of reservoir behavior under gas-cap drive conditions.
