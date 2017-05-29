**VPSYS** can works as a calculator. It supports calculations with integers, floating point, complex and rational numbers. Integers can be represented in decimal, binary or hexadecimal form (but result is always decimal). 

     >> 0b10 + 0xFF + 3
     260

For floating point number can be used dot, 'e' or 'E'.

There are some constants in **VPSYS**: %i - complex unit, %pi - 3.1415..., %e - Euler's number. Notice that name of constant (and variable) must begin with '%'. 

     >> pow(%e, %i*%pi)
     -1.000000-i*0.000000
 