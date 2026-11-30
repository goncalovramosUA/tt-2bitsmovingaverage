<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This circuit implements a 4-sample moving average filter for 2-bit input samples (IN0 and IN1), displaying the integer result (`0` to `3`) directly on a 7-segment display equivalent to floor((x(n) + x(n-1) + x(n-2) + x(n-3)) / 4). A toggle flip-flop connected to the decimal point (DP) indicates each clock cycle.

## How to test

1. Set the input switches `IN[0]` (LSB) and `IN[1]` (MSB) to represent a 2-bit number between 0 and 3 (00, 01, 10, 11 in binary).
2. Press the Step button (clk) once per sample in manual clock mode (or set the clock frequency to `1 Hz` so you have enough time to observe the changes) to shift each sample into the register chain. The decimal point on the 7-segment display toggles on and off with each clock pulse to confirm that a new sample was captured.
3. Observe the 7-segment display:
   - Starting with all registers cleared, set the input to '3' (`IN[1:0] = 11`) and pulse the clock 4 times. The display will update on each clock edge as follows:
     - First Pulse:  samples = [3, 0, 0, 0], the sum is 3, displaying floor(3/4) = `0`
     - Second Pulse: samples = [3, 3, 0, 0], the sum is 6, displaying floor(6/4) = `1`
     - Third Pulse:  samples = [3, 3, 3, 0], the sum is 9, displaying floor(9/4) = `2`
     - Fourth Pulse: samples = [3, 3, 3, 3], the sum is 12, displaying floor(12/4) = `3`
   - General output behavior: Because the division truncates the fractional part (integer division by 4), the display shows `0` for sums equal to 0-3, `1` for sums equal to 4-7, `2` for sums equal to 8–11, and `3` for sum equal to 12.

## External hardware

None
