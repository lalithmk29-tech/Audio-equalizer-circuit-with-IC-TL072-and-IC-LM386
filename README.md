# Audio Equalizer & Power Amplifier Circuit (IC TL072 & IC LM386)
Third undergraduate ECE hardware project: A 2-band analog audio equalizer (TL072) and power amplifier (LM386) with independent Gain, Bass, Treble, and Volume controls.

An analog hardware audio equalizer and power amplifier circuit built using a low-noise **TL072** dual JFET-input operational amplifier for active tone control and an **LM386** low-voltage audio power amplifier to drive an 8-ohm speaker.

---

## 1. Objective
To design, assemble, and test a multi-band analog audio equalizer capable of selectively boosting or attenuating bass, midrange, and treble frequencies from a 3.5mm AUX audio source before amplifying the signal cleanly to drive an 8-ohm speaker.

---

## 2. Detailed Components & Specifications

### Active Components (ICs)
| Component | Specification | Quantity | Function |
| :--- | :--- | :---: | :--- |
| **IC TL072** | Dual JFET-Input Op-Amp (8-pin DIP) | 1 | Input buffering and active tone control (Bass/Treble equalizer) |
| **IC LM386** | Low-Voltage Audio Power Amp (8-pin DIP) | 1 | Final power amplification stage to drive the 8-ohm speaker |

### Potentiometers
| Component | Value & Taper | Quantity | Function |
| :--- | :--- | :---: | :--- |
| **Tone Controls** | 100kΩ Linear (B100K) | 2 (or 3) | Adjusts Bass, (Midrange), and Treble frequency bands |
| **Master Volume** | 10kΩ Logarithmic (A10K) | 1 | Controls overall output loudness before the LM386 input |

### Resistors (1/4W, ±5% Carbon Film)
| Value | Quantity | Function |
| :--- | :---: | :--- |
| **10kΩ** | 4 | Virtual ground voltage divider ($V_{CC}/2$) and TL072 biasing/feedback |
| **1kΩ – 2.2kΩ** | 2 | Series limiting resistors in the RC tone-control network |
| **10Ω** | 1 | Output Zobel network (paired with 47nF capacitor to prevent oscillation) |

### Capacitors
| Value | Type | Quantity | Function |
| :--- | :--- | :---: | :--- |
| **1µF – 10µF** | Electrolytic (16V+) | 1 | Audio input DC-blocking (coupling) capacitor |
| **22nF – 47nF** | Ceramic / Film | 2 | Low-frequency (Bass) RC filter network |
| **2.2nF – 4.7nF** | Ceramic / Film | 1 | High-frequency (Treble) RC filter network |
| **10µF** | Electrolytic (16V+) | 1 | LM386 internal gain boost (connected across Pins 1 and 8) |
| **220µF – 470µF** | Electrolytic (16V–25V) | 1 | LM386 output coupling capacitor (blocks DC from reaching the speaker) |
| **47nF (0.047µF)** | Ceramic | 1 | Zobel network at LM386 output (Pin 5 to GND) |
| **100nF (0.1µF)** | Ceramic | 2 | High-frequency power supply decoupling across IC rails |
| **100µF** | Electrolytic (16V+) | 1 | Main power rail smoothing and virtual ground stabilization |

### Hardware & Peripherals
* **Speaker:** 8Ω, 0.5W – 2W dynamic speaker
* **Audio Input:** 3.5mm AUX jack & shielded audio cable
* **Power Supply:** 9V DC battery (with snap connector) or regulated 9V–12V DC supply
* **Prototyping:** Breadboard / Zero PCB, 8-pin IC bases (2x), and jumper wires
---

## 3. Circuit Architecture & Working Principle

[Circuit Schematic](circuit_diagram.jpeg)

The circuit operates in three distinct stages:

### Stage 1: Input Coupling & Pre-Amplification (TL072 - Op-Amp A)
* Audio enters via the 3.5mm AUX cable and passes through an input coupling capacitor to block any DC offset from the source device.
* A resistive voltage divider sets a virtual ground reference VCC so the TL072 can amplify AC audio signals cleanly using a single-ended DC supply.

### Stage 2: Active Tone Control / Equalizer (TL072 - Op-Amp B)
* The second op-amp inside the TL072 is configured in an active feedback tone-control topology.
* Frequency-selective RC networks paired with potentiometers alter the impedance in the feedback path:
  * **Low Frequencies (Bass):** Controlled by larger-value capacitors that pass low frequencies while blocking highs.
  * **High Frequencies (Treble):** Controlled by smaller-value capacitors that bypass high frequencies across the potentiometer wiper.
* Turning a potentiometer toward one end boosts that frequency band; turning it toward the opposite end attenuates it.

### Stage 3: Power Amplification (LM386)
* The equalized signal from the TL072 is fed into the volume potentiometer and into the non-inverting input (Pin 3) of the LM386.
* The LM386 provides current and voltage gain (default internal gain of 20, or up to 200 with a capacitor across Pins 1 and 8) to drive the low-impedance **8-ohm speaker** through a large output coupling capacitor (typically 220µF–470µF).

---
## 4. Gain vs. Volume Control

Although both affect loudness, **Gain** and **Volume** operate at different points in the circuit and serve distinct purposes:

### 1. Volume Control (Signal Attenuation)
* **Location:** Placed between the output of the TL072 equalizer stage and **Pin 3** (non-inverting input) of the LM386.
* **How it works:** The **10kΩ potentiometer** acts as a variable voltage divider. Turning it down shunts more of the equalized audio signal to ground before it reaches the power amplifier.
* **Effect:** Changes the overall listening loudness smoothly without altering the amplifier's internal amplification factor or frequency response.

### 2. Gain Control (Signal Amplification)
* **Location:** Controlled internally by the **LM386** across **Pins 1 and 8**.
* **How it works:** The LM386 has an internal 1.35kΩ feedback resistor that sets its baseline voltage gain. Bypassing this resistor increases the amplification:
  * **Pins 1 & 8 left open:** Default gain = **20 (26 dB)** — lowest noise and cleanest output for strong sources like smartphones/laptops.
  * **10µF capacitor across Pins 1 & 8:** Maximum gain = **200 (46 dB)** — useful for weak audio inputs, though high input levels may clip.
  * **10µF capacitor + resistor in series across Pins 1 & 8:** Sets a custom gain between **20 and 200** (for example, adding a 1.2kΩ resistor sets the gain to approximately **50**).

### 3. Frequency Band Gain (Equalizer Stage)
* Inside the **TL072** stage, each tone potentiometer varies the feedback impedance for its specific frequency band, providing roughly **±12 dB to ±15 dB** of boost or cut for Bass and Treble independently of the master volume.

## 5. Hardware Prototype & Testing

### Breadboard / Hardware Setup
[Hardware Prototype](equilizer1.jpeg)

### Hardware Demonstration Video
* **Watch the working demo:** [Click here to watch the circuit test video](https://youtu.be/2joY_0gxFIY)

---

## 6. Results & Key Observations
* **Frequency Shaping:** Adjusting the equalizer potentiometers produced clear, audible changes in bass depth and treble clarity without clipping the audio signal.
* **Noise Floor:** Using the JFET-input TL072 minimized input bias noise and hiss compared to general-purpose op-amps.
* **Drive Capability:** The LM386 stage delivered sufficient current gain to drive the 8-ohm speaker cleanly from a standard smartphone AUX output.

---

## 7. Challenges & Troubleshooting Notes
* **Ground Loops & Hum:** Initial breadboard testing introduced 50Hz mains hum; resolved by adding decoupling capacitors (100nF ceramic + 100µF electrolytic) directly across the VCC and GND rails and shortening jumper leads.
* **Power Supply Stability:** Added a Zobel network (10Ω resistor in series with a 0.047µF capacitor) at the LM386 output pin to prevent high-frequency oscillation.
