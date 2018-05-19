## Configuração

```c
// Initialize GPIOs for the LEDs and turn them off
EALLOW;
GpioCtrlRegs.GPADIR.bit.GPIO12 = 1; // LED D9
GpioCtrlRegs.GPADIR.bit.GPIO13 = 1; // LED D10
EDIS;
```
## Data
```c
GpioDataRegs.GPADAT.bit.GPIO12 = 1; // LED D9
GpioDataRegs.GPADAT.bit.GPIO13 = 1; // LED D10
```
## Toogle
```c
GpioDataRegs.GPATOGGLE.bit.GPIO12 = 1; // LED D9
GpioDataRegs.GPATOGGLE.bit.GPIO13 = 1; // LED D10
```