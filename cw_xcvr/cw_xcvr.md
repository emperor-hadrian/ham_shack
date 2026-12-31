# My first attempt at an actual radio, not just accessories like a tuner

## Resources

* Image rejection: https://rahsoft.com/2021/08/21/how-to-remove-the-image-signal-in-heterodyne-receiver/
* Image rejection: https://www.youtube.com/watch?v=v9C76WgMO4s
* Filter calculator: https://markimicrowave.com/technical-resources/tools/lc-filter-design-tool/
* Mixers: https://blog.minicircuits.com/a-quick-guide-to-mixer-topologies/
* IQ Mixing video: https://www.microwaves101.com/encyclopedias/i-q-mixers
* RX image-reject demo: https://www.desmos.com/calculator/maszbj538v
* Practical electronics for inventors: https://archive.org/details/fe_Practical_Electronics_For_Inventors/page/150/mode/1up
* Smith chart: https://onlinesmithchart.com
* Circuit solver: https://onlinecircuitsolver.com/
* L Calculator: https://coil32.net

## Design software

* KiCad
* Rusty Logic (https://github.com/emperor-hadrian/rusty_logic_core). The folder `rusty_logic_circuits` has to be added to the rusty logic library list.

## Design requirements

* Multi-band from 160m to 10m
* The ONLY digital part will be the calibration/tuning for the VFOs relative to a crystal or maybe GPS in the future.
* Output power 100W
* Reciever input close to 50 ohms (idk if this is important, seems good though to make reciever efficient)
* 700 Hz sidetone (fixed by hardware)

## Receiver

I&Q Image reject mixer
For LO I and Q generation, a digital phase splitter is used. It will be implemented using the 74AC11074N (Digikey 296-32790-5-ND) with a propagation delay from 1.5 to 8.2 ns. 2 D FFs are used except one's output goes to both inputs, which makes the phase offset deterministic. Extra gates (all on the same chip) will be used to make the propagation times identical for both I and Q signals.
4 XOR gates (SN74AC86N, digikey 296-4345-5-ND) will be used to invert the clock and provide extra delays.
There is a circuit `rusty_logic_circuits/phase_shifter.json` for simulating the phase shifter.

Need to phase shift sidetone by 90 degrees, very important to have same amplitude for image cancellation.

### Mixer design

Diode ring mixer with RF and AF transformers
Diode ring desctiption: https://hevirred.blogspot.com/2017/08/diode-ring-mixer.html
Toroid tool: https://toroids.info/FT50-75.php, discord user (pyth0n_master) says to have the reactance of each coil be a MINIMUM of 4x the impedance at the lowest frequency.

RF Transformers: Z = 500 ohm, Fmin = 1.8 MHz
For frequency range, FT50-75 toroid was selected using toroid tool
Zmin at 1.8 MHz = 4 * 500 ohm = 2 Kohm, toroid tool gives 8 turns for each winding (1:1 so its the same)

### Audio 90 degree phase shift

https://ombhatia99.github.io/Oscillator-Vlab/RC%20Phase%20Shift%20Oscillator/main%20ckt/theory%20page/theory.html

Two stage RC lowpass filter to shift phase 45 degrees per stage
degrees = atan(Xc/R) where `Xc` is the imaginary reactance of the capacitor. 45 degrees is simple because that is where `Xc = R`
Starting with an arbitrary R value of 8K (10K pot with adjustment margin), `1/(wC)=8K`, solve for C: `C=1/(w*8K)`, plug in numbers: `C=1/(700Hz*2pi*8K)=28.4nF`. Actual values are rounded to a standard value of 27nF.
The circuit solver website was used to verify this solution as well as finding the loss to be 9.5dB. An amplifier before the network will be given a max gain of 11 (adjustable) which will compensate for this.

## Transmitter

Based on: https://qrp-labs.com/qcx/qro.html

Topology: VFO TX -> Phase splitting transformer -> Power MOSFETs -> 1:48 impedance transformation -> 7th order LPF to remove harmonics (selectable by band).

6x IRF510 MOSFETs will be used in a class C near-100% duty cycle amplifier with 3 per phase. The drain (RF Hot) is connected to the heat sink tabs, so insulated hardware is needed to attach to heat sinks.

Transformers: Bifilar (T2 in 2nd circuit) will /4 impedance. T3 (regular transformer) will instead be 2:7 turns or 4:49 impedance. Result: 50 Ohms / (4 * (49 / 4)) = 1.02 Ohms.

The MOSFETs have a resistance of about 0.5 Ohms each or 0.17 total (3 per phase) so the total resistance will be 1.2 Ohms.

Assume 12V DC supply. 12/1.2 = 10 A or 120 W. That is for the output + dissipation in the FETs. The output power will be 10 A ^ 2 * 1.02 Ohms = 102 W. Good.

HOWEVER this is the magnitude of a square wave some of which will be returned by the LPF. To find the peak output voltage on the other side of the LPF (assume only fundamental goes through) the Fourier series for a square wave must be used. According to https://www.desmos.com/calculator/baqmhg0orv the pure sine has a peak amplitude of 1.27 times the input square wave amplitude.

The power ratio would be (1.27 ^ 2) / 2 = 0.8. the /2 is because the RMS voltage should be used instead of peak. So for a DC assumption from earlier of 104 W the output will be 81 W.

## VFOs

There are 2 VFOs, both voltage controlled by a microcontroller. The digital display shows the frequency of VFO A.
Discrete logic ICs will be used to frequency-count both VFOs which will be read by the microcontroller in a feedback loop to adjust the control voltages.
The timing reference will be a crystal oscillator, possibly GPS in the future.

| Name | Freq range (MHz) | Purpose |
| - | - | - |
| VFO A | 2 x 1.8 - 2 x 29.7 | TX |
| VFO B | 2 x 1.7993 - 2 x 29.6993 | RX LO for 700 Hz sidetone |

The TX VFO is double frequency so that the output Z meter can perform IQ mixing to find the load impedance.

The RX VFO is also double frequency for RX IQ mixing.

### Colpitts oscillator

Good resource: https://www.scribd.com/document/606555324/Hartley-ColpittsOscillator
2N3904 NPN BJT: https://www.onsemi.com/pdf/datasheet/2n3904-d.pdf

Oscillation will occur when the loop gain is >= 1 and the phase shift is exactly 360 degrees (180 degrees with inverting amplifier).

Using the figure 17 from the datasheet I picked Ic = 2mA for a Zin of 2K Ohm.

| Parameter | Value |
| - | - |
| V+ | 5 V |
| Ic | 2 mA |
| Zin | 2 KΩ |
| Vce | 2.6 V |
| Rc + Re | 1.2 KΩ |

<img src="bjt_small_signal_with_re.jpg"></img>

Next I need to find the Q point Vce which will be between V+ and Vsat.

`Vce = (V+ + Vsat) / 2 = (5 + 0.2) / 2 = 2.6 V`

The remaining voltage across both Rc and Re will be 2.4 V.

`Rc + Re = (V+ + Vce) / Ic = (5 - 2.6) / 0.002 = 1.2 KΩ`

Now I need to find the input resistance `rπ`.

`rπ = (β+1) Vt / Ic = ~100 * 0.026 / 0.002 = 1.3 KΩ`

Base voltage:

`Vb = Ic * Re + 0.7 V = `

2N2222: Re=1K, Rc=2K, Gain=~2, Lower base bias = 1.1V, upper = 2.1V

### Counter math

Bith VFOs 
60Mcounts / 4 = 24 bit counter for 1 second.

### Adjustment DAC Bit Resolution

The VFOs are tuned by varicaps connected to DACs. There will be 2 DACs (for TX and RX).

The best case scenario for number of bits: Widest band is 10m which is 1.7 MHz wide, maximum frequency resolution 10 Hz, `1.7 MHz / 10 Hz = 170K`, `log2(170k) = 17.35 = 18 bits`.

That assumes that the VFO response is linear wrt input voltage which is not true due to how the varicaps work. Meaning that possibly much higher bit resolution will be needed to achieve fine resolution on the speepest part of the response.

## LPF, 7th order

The filter can have some ripple in the passband which is fine, but it must have a steep cutoff to reduce harmonics.

Values for each band: https://qrp-labs.com/images/lpfkit/gqrplpf.pdf