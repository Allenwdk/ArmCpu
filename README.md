# ArmCpu

ARM generic interrupt controller and timer.

starts the CPU, GIC and timer on sheng and on the QEMU virt machine.

Build and interface details: [documentation](https://unixnu.com/reference/components). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).

With `armcpu-spi-ipi=1`, the GIC redistributor enables SGI 0 and PPI 27. The experimental sweep of all SGIs returns before sending an interrupt. The IPI self-test uses the configured SPI transport.
