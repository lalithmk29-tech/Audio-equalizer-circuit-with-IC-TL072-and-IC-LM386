# Audio Equalizer & Power Amplifier Circuit (IC TL072 & IC LM386)
Third undergraduate ECE hardware project: A 2-band analog audio equalizer (TL072) and power amplifier (LM386) with independent Gain, Bass, Treble, and Volume controls.

An analog hardware audio equalizer and power amplifier circuit built using a low-noise **TL072** dual JFET-input operational amplifier for active tone control and an **LM386** low-voltage audio power amplifier to drive an 8-ohm speaker.

---

## 1. Objective
To design, assemble, and test a multi-band analog audio equalizer capable of selectively boosting or attenuating bass, midrange, and treble frequencies from a 3.5mm AUX audio source before amplifying the signal cleanly to drive an 8-ohm speaker.

---

## 2. Bill of Materials (Components Used)

| Component | Specification / Value | Role in Circuit |
| :--- | :--- | :--- |
| **IC TL072** | Dual JFET-Input Op-Amp | Input buffering and active Baxandall tone control (equalizer stage) |
| **IC LM386** | Low-Voltage Audio Power Amp | Final power amplification to drive the speaker load |
| **Potentiometers** | 10kΩ / 100kΩ Linear & Log | Individual frequency band adjustment (Bass/Mid/Treble) and master volume |
| **Resistors** | Various (1kΩ – 100kΩ) | Voltage divider biasing, feedback loops, and filter damping |
| **Capacitors** | Electrolytic & Ceramic | DC blocking (coupling), RC frequency-selective networks, and power decoupling |
| **Speaker** | 8-Ohm, 0.5W – 2W | Acoustic output transducer |
| **Audio Input** | 3.5mm Stereo/Mono AUX Jack | Line-level audio input from smartphone or laptop |
| **Power Supply** | 9V – 12V DC | Regulated DC supply for both IC stages |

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

## 4. Hardware Prototype & Testing

### Breadboard / Hardware Setup
[Hardware Prototype](equilizer1.jpeg)

### Hardware Demonstration Video
* **Watch the working demo:** [Click here to watch the circuit test video](https://youtu.be/2joY_0gxFIY)

---

## 5. Results & Key Observations
* **Frequency Shaping:** Adjusting the equalizer potentiometers produced clear, audible changes in bass depth and treble clarity without clipping the audio signal.
* **Noise Floor:** Using the JFET-input TL072 minimized input bias noise and hiss compared to general-purpose op-amps.
* **Drive Capability:** The LM386 stage delivered sufficient current gain to drive the 8-ohm speaker cleanly from a standard smartphone AUX output.

---

## 6. Challenges & Troubleshooting Notes
* **Ground Loops & Hum:** Initial breadboard testing introduced 50Hz mains hum; resolved by adding decoupling capacitors (100nF ceramic + 100µF electrolytic) directly across the VCC and GND rails and shortening jumper leads.
* **Power Supply Stability:** Added a Zobel network (10Ω resistor in series with a 0.047µF capacitor) at the LM386 output pin to prevent high-frequency oscillation.
