== Instructions ==

<img src="https://raw.githubusercontent.com/douggilliland/Design_A_CPU/main/Docs/Opcodes.PNG"></img>

== Shift/Rotate Instructions ==

* The bottom 3-bits of the instruction have the count
** Count is set to 1
** Barrel shifter could be written to have other counts

=== SLL - Shift Logical Left ===

* Shift register left by 1
* Shifts in 0 to Least Significant bit

=== SLR - Shift Logical Right ===

* Shift register right by 1
* Shifts in 0 to Most Significant bit

=== SAL - Shift Arithmetic Left ===

* Shift register left by 1
* Shifts in 0 to Least Significant bit

=== SAR - Shift Arithmetic Right ===

* Shift register right by 1
* Shifts in 1 to Most Significant bit

=== RRL - Rotate Register Left ===

* Rotate Register left by 1
* Rotate Register MSB into Register Least Significant bit

=== RRR - Rotate Register Right ===

* Rotate register right by 1
* Rotate Register LSB into Register Most Significant bit

== Flow Control ==

* Various instructions that can alter program flow
* Some are conditional

=== RTS - Return from Subroutine ===

* Pops the program stack to use as a return address

=== ===

=== ===

=== ===

=== ===





