## Configuração

```c
// Initialize GPIOs for the LEDs and turn them off
EALLOW;
GpioCtrlRegs.GPADIR.bit.GPIO12 = 1;
GpioCtrlRegs.GPADIR.bit.GPIO13 = 1;
GpioDataRegs.GPADAT.bit.GPIO12 = 1;
GpioDataRegs.GPADAT.bit.GPIO13 = 1;
EDIS;
```
## Toogle
```c
GpioDataRegs.GPATOGGLE.bit.GPIO12 = 1;
GpioDataRegs.GPATOGGLE.bit.GPIO13 = 1;
```