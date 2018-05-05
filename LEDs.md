# Configuração


    // Configure GPIO34 as a GPIO output pin
    EALLOW;
    GpioCtrlRegs.GPBMUX1.bit.GPIO34 = 0;
    GpioCtrlRegs.GPBDIR.bit.GPIO34 = 1;
    EDIS;

    // cpu_timer0_isr - CPU Timer0 ISR that toggles GPIO32 once per 500ms
    GpioDataRegs.GPBTOGGLE.bit.GPIO34 = 1;