
# Synthesis

Latest version for MAX7000: Quartus II 13.0 SP1

# Programming

Device can be programmed with USB blaster and Quartus programmer. Alternatively use openocd script.

note: with some EPM7064S device (at least one of mine ...) the programming fails due to some check. Here is such error thrown by openocd

> Error: tdo check error at line 65
> Error:     READ = 0x6b7fd280
> Error:     WANT = 0x0000010
> Error:     MASK = 0x0000018

If so, just set mask to 0 at specified line.
