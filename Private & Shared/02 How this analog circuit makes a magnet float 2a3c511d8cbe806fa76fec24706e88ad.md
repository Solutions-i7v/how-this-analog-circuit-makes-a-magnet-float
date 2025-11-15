# 02. How this analog circuit makes a magnet float

Status: In progress

### About project

 Nikon Z9:
Resolution: 3840 × 2160 (4K)
Frame rate: 30p
Color depth: 12-bit
Gamma: N-Log
Format: NEV
 DaVinci:
Timeline resolution: 4128 × 2322
Timeline frame rate: 30
Pixel aspect ratio: Square
Playback frame rate: 30

![1. stepp](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image.png)

1. stepp

![1. node add lut ](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image%201.png)

1. node add lut 

![2. node shapen](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image%202.png)

2. node shapen

![3. node noise reduction
](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image%203.png)

3. node noise reduction

![4. node film grain](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image%204.png)

4. node film grain

Color wheels:
Lift:  -0.02
Gamma: +0.03
Gain:  +0.05
Contrast: +0.10
Pivot: 0.35
Saturation: +5  
Playback-proxyhandling- prefer proxys 
Timeline playback resolution- quarter

1. A few weeks ago, I ordered a  magnetic levitation  kit just out of curiosity.
I wanted to see how it’s built and understand the basic idea behind its levitation.
So I took it apart and went through each component to see how the circuit is arranged.
Even though it’s a simple design, the way it keeps balance is surprisingly precise.

  2. A magnet is a material that produces a **magnetic field,**  invisible force capable of attracting certain metals like iron, nickel, and cobalt, and interacting with other magnets. This field always flows from the **north pole** to the **south pole** outside the magnet, creating regions of attraction and repulsion.

![image.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image%205.png)

![image.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image%206.png)

1. Magnets can be either **permanent** or **electromagnetic**.

**Permanent magnets** are made from materials that retain their magnetism even after the external magnetic field is removed.

Common examples include neodymium (NdFeB)  one of the strongest types used in maglev systems, hard drives, and electric motors, where compact but powerful magnetic fields are needed.
Samarium cobalt (SmCo) known for its heat resistance and stability, often found in aerospace, sensors, and precision instruments that operate under high temperatures.
Alnico  a stable alloy of aluminum, nickel, and cobalt, typically used in loudspeakers, guitar pickups, and measuring devices where consistent magnetic performance is essential.
Ferrite  a ceramic magnet that is inexpensive and corrosion resistant, widely used in motors, transformers, and magnetic cores for power electronics.
Electromagnets generate a magnetic field only when an electric current flows through a coil, usually wrapped around a soft iron core, and are used in maglev systems, relays, cranes, and MRI machines when the magnetic field must be switched or adjusted dynamically.

![image.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image%207.png)

1. This maglev kit works without any microcontroller or sensors.

On the top is a strong neodymium magnet that floats in the air.Below it, the base has several copper coils and one big ring magnet made of metal and magnetic material.The ring magnet creates a constant magnetic field, while the coils help fine-tune the balance.Together, they keep the top magnet floating by balancing magnetic force and gravity. 

1. When the 12 volt, 2 amp power adapter is connected, thepower  first passes through a small thermal switch called  **KSD-9700 (65 °C, 5 A)** which acts as a temperature controlled protector.

Inside the thermal protector **KSD-9700 (65 °C, 5 A)** is a thin **bimetal disk** that reacts rapidly to heat. It works on the same principle as a bimetal strip two metals with different expansion rates bend or snap when heated. At normal temperature, the disk stays relaxed and the internal contacts remain closed, allowing current to flow freely through the circuit. When the temperature reaches about **65 °C**, the bimetal disk suddenly snaps, separating the contacts and instantly cutting off power to prevent overheating. As the system cools down, the disk returns to its original shape, the contacts reconnect, and the power is automatically restored.

![image.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image%208.png)

In other words, it doesn’t trip like a fuse it’s a resettable thermal switch that cycles on and off depending on temperature.
It’s connected in series with the positive DC line, right after the input jack and before the capacitors.
Its job is to protect the coils, transistors, and amplifiers from overheating if the magnetic levitation system is overloaded or left running for too long.

1. 

On the board there are four 220 microfarad, 10 volt electrolytic capacitors. They do not filter the entire 12 volt rail, instead, they form a local bias and stabilization network for the analog control section. Their role is to smooth small variations and maintain a steady reference. In this design, there is no large reservoir capacitor on the board; most of the bulk filtering occurs inside the 12volt adapter. The first measurement was taken at the power input. The adapter supplies about 12.6 volts DC, with a ripple of roughly one volt peak to peak. That’s typical behavior for a small switching power adapter under load. 

![ulazni napon.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/ulazni_napon.png)

When viewed in AC coupling mode, the ripple becomes more visible around 800 millivolts peak to peak. It’s a clean, uniform noise pattern, confirming that the adapter’s internal capacitors are doing most of the smoothing. 

![ripple clean.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/ripple_clean.png)

When the magnet isn’t levitating, these capacitors sit at about 1.18 volts, with a ripple of roughly 0.37 volts peak to peak. The control loop is mostly idle here, only making minor corrections as it waits to detect the magnetic field.

![kondenz.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/kondenz.png)

Once the magnet starts floating, the DC bias rises slightly to around 1.30 volts, while the ripple remains close to 0.37 volts peak to peak. That small increase in bias voltage shows the feedback loop becoming active. The small oscillations in the waveform represent the system’s fine real time corrections that maintain stable levitation. 

![kondenz2.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/kondenz2.png)

Together, the input stage and these local capacitors form the foundation of the entire system  filtering the incoming power, creating the analog reference, and stabilizing the voltage for the amplifiers and sensors. The next stage will focus on how the Hall sensors detect even the smallest change in the magnetic field and feed that information back to the control loop.

7.

This part of the circuit uses three HW-101A-G Hall sensors, positioned between the four coils. Each sensor is based on indium antimonide InSb  a highly sensitive material that responds to changes in magnetic flux.They operate in constant voltage mode at around one volt and generate a tiny differential output voltage that varies with the strength and direction of the magnetic field.Each Hall element has four pins. Pins one and three power the sensor, while pins two and four provide the output signal  the actual Hall voltage.

![hall sensor pins.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/hall_sensor_pins.png)

![hall voltage.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/hall_voltage.png)

![hall current.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/hall_current.png)

In a steady magnetic field, this voltage stays nearly constant, but as the magnet moves closer or farther away, the voltage shifts by few hundred millivolts. Those small variations carry all the positional information needed for the control system. The three sensors work together, continuously detecting how the magnetic field is distributed across the coils. When the magnet drifts slightly toward one side, the Hall voltage from that sensor increases, while the others drop. This forms a closed analog feedback loop that keeps the magnet centered and stable.The operational amplifiers compare these differences in real time and instantly adjust the current in the corresponding coils.

1. 

This blue component is a Baoter 3296 precision trimmer potentiometer. It defines the mid bias voltage for the analog control section  roughly half of the 12 volt supply.

![baoter.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/baoter.png)

![baoter .png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/baoter_.png)

I soldered the probe directly to the center pin, the wiper, which carries this reference point. Here, the measured voltage swings between 5.40 and 6.42 volts, giving about one volt peak to peak ripple. That ripple doesn’t come from the power adapter, it’s generated by the feedback loop itself.

![image.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image%209.png)

As the operational amplifiers continuously correct the current through the coils, they slightly modulate this bias point. In other words, this small oscillation is the signature of the control system working in real time. When the trimmer is properly adjusted, the bias stays near six volts and the magnet hovers stably. But just a few turns on the screw shift the balance enough for the loop to lose equilibrium  and the magnet drops.

9.

After the Hall sensors and the trimmer, the control signals go into two LM324 amplifier chips.
Each LM324 chip has four separate amplifiers built inside and can work from a single power supply between 3 and 32 volts.
In this levitation circuit, both chips are powered from the same 12 volt line (pin 4) and connected to ground (pin 11).

![Screenshot 2025-11-10 at 19.04.10.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/Screenshot_2025-11-10_at_19.04.10.png)

Each amplifier receives a differential signal from one Hall sensor, where the raw output amplitude is typically between 10 mV and 50 mV, depending on the magnetic field intensity and distance of the floating magnet. These voltages are far too small to drive the control system directly, so the LM324 stages amplify them by a factor of roughly 50 –150, depending on the feedback resistor configuration.

During operation, each LM324 channel continuously compares its input (the Hall signal) with the mid bias reference defined by the trimmer potentiometer .

When the magnet shifts slightly in position, the Hall voltage changes by only a few tens of millivolts  but the op-amp instantly reacts, producing a several volt correction at its output. This feedback modulation, typically around 1 Vpp at several tens of kilohertz, represents the active stabilization of the levitation system.

![_DSC0081.JPG](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/_DSC0081.jpg)

![Screenshot 2025-11-10 at 20.07.25.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/Screenshot_2025-11-10_at_20.07.25.png)

1. After the amplifier stage, the processed signals are sent to the CD4066BM bilateral switch. This chip contains four independent electronic switches, each capable of passing both analog and digital signals in either direction that’s why it’s called *bilateral.*

Each switch behaves like a small transistor pair that closes or opens when a control voltage is applied. When the control input goes high (logic “1”), the switch conducts and connects its two signal pins with a typical resistance of about 125 ohms. When the control input is low (logic “0”), the connection is broken and the resistance rises to several megaohms. 

![image.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image%2010.png)

In this maglev circuit, the bilateral switch works as a **signal router** between the operational amplifiers and the transistor pre drivers.The control lines of the CD4066 are driven directly from the LM324 outputs, which means the op-amps decide when each switch turns on or off.

![image.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/image%2011.png)

A sinusoidal signal was applied to pin 1 of the CD4066 bilateral switch, and the output was measured on pin 2 using the oscilloscope, in order to confirm the correct pin configuration and verify the signal path through the switch.

![Screenshot 2025-11-10 at 22.18.53.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/Screenshot_2025-11-10_at_22.18.53.png)

By gating the amplified Hall signals this way, the circuit can dynamically control which coil pairs are energized, keeping the magnetic field balanced on all sides of the floating magnet. Because the CD4066 passes analog voltages directly, it doesn’t distort the signal or introduce delay   it simply acts as an electronic bridge that opens and closes in microseconds.

11.

After passing through the bilateral switch, the control signal reaches the transistor pre driver stage.These small NPN and PNP transistors do not drive the coils directly instead, they shape and buffer the op-amp waveform before it reaches the large power transistors. The oscilloscope capture taken on the collector of the NPN pre driver shows a strong, high-frequency control waveform of about 10 volts pp, oscillating around 30 kilohertz. This is the fully amplified signal coming from the LM324 and gated through the CD4066. 

![kolektor drajvera.png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/kolektor_drajvera.png)

 A second measurement, taken on the base of the pre-driver, shows a much smaller waveform only a few hundred millivolts.This is exactly what we expect: the base emitter junction of an NPN transistor clamps the input to roughly 0.6 to 0.7 volts, preventing the high voltage waveform from appearing at the base. 

![baza  drajvera .png](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/baza__drajvera_.png)

The pre driver simply converts this small control voltage into the appropriate current needed to switch the main output transistors.

From here, the pre driver feeds the bases of the large NPN–PNP transistor pairs mounted next to each coil.Each coil has its own driver pair, allowing the circuit to push and pull current through the windings rapidly and with enough power to generate the magnetic field required for levitation.These fast voltage swings, routed through the CD4066, shaped by the pre drivers, and amplified by the final transistor stage, are what keep the coils dynamically balanced and able to hold the magnet in mid air.

12.

With every stage examined  from the power input and thermal protection, through the bias network, Hall sensors and trimmer, all the way to the LM324 amplifiers, the CD4066 switch, the pre-drivers and the final push pull transistor pairs  the complete signal path of the maglev system is now fully mapped and verified on the oscilloscope.
We traced how a tiny change at the Hall sensors grows through each stage of amplification and switching, becomes a high-power waveform in the driver transistors, and finally turns into the magnetic forces that keep the magnet floating.
This brings the entire analysis to a close: a full end-to-end teardown of how this simple analog circuit achieves stable magnetic levitation. 

### Action items

- [ ]  

### Documents

[Operation amplifier L324.pdf](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/Operation_amplifier_L324.pdf)

[Hall sensor hw-101a_gmw.pdf](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/Hall_sensor_hw-101a_gmw.pdf)

[Fast switching diode1n4148.pdf](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/fast_switching_diode1n4148.pdf)

[Trimer 3296.pdf](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/Trimer_3296.pdf)

[Bilateral switch CD4066BM96G4.PDF](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/Bilateral_switch_CD4066BM96G4.pdf)

[KSD-9700.pdf](02%20How%20this%20analog%20circuit%20makes%20a%20magnet%20float/KSD-9700.pdf)