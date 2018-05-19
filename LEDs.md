## Configuração

```c
   // Initialize GPIOs for the LEDs and turn them off
   //
   EALLOW;
   GpioCtrlRegs.GPADIR.bit.GPIO12 = 1;
   GpioCtrlRegs.GPADIR.bit.GPIO13 = 1;
   GpioDataRegs.GPADAT.bit.GPIO12 = 1;
   GpioDataRegs.GPADAT.bit.GPIO13 = 1;
   EDIS;
```
## Toogle
```c
// cpu_timer0_isr - CPU Timer0 ISR that toggles GPIO32 once per 500ms
GpioDataRegs.GPBTOGGLE.bit.GPIO34 = 1;
```