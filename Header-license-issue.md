
## Clean room implementation

Proposal by Bastien.
The following is a clean room description of annex G of verilog standard. If you want to implement you should not read it, but only read this description.

Proposal by Guilherme. Alternatively we could run publicly available Verilog-AMS files thru admsXml with empty headers, and let if fail. Then we pick-up the error message update the header and start over. This way we can figure out which constants and disciplines are expected. This would be like reverse engineering the LRM without looking at it. This should be scripted, and part of the repository to give us some backing that we are not just copying from the standard. (yeah I know, convoluted but might work). We should anyway warn the user that the headers we provide are not LRM compliant. I am not sure that providing an easy way to download the headers would be accepted on Debian. Perhaps we need a non-free package just for the headers? 

## File CONSTANTS_VA:

This file is guarded by classical `ifdef CONSTANTS_H `else `define CONSTANTS_H `endif

The following variable are defined, value are best value from NIST. Mathematical constant are at least suitable for double precision.
* M_E -> e^1
* M_LOG2E -> ln(e)/ln(2)
* M_LOG10E -> ln(e)/ln(10)
* M_LN2 -> ln(2)
* M_LN10 -> ln(10)
* M_PI -> archimedian constant
* M_TWO_PI -> 2*M_PI
* M_PI_2 -> M_PI/2
* M_PI_4 -> M_PI/4
* M_1_PI -> 1/M_PI
* M_2_PI -> 2/M_PI
* M_2_SQRTPI -> 2/sqrt(M_PI)
* M_SQRT2 -> sqrt(2)
* M_1_SQRT2 -> 1/sqrt(2)
* P_Q -> electron charge (SI unit)
* P_C -> speed of light in vacuum (SI unit)
* P_K -> Bolzman constant (SI unit)
* P_H -> Plank constant (SI unit)
* P_ESP0 -> vacuum permittivity (SI unit)
* P_MU0 -> vacuum permeabilitty (SI unit)
* P_CELSIUS0 -> 0°C in kelvin
