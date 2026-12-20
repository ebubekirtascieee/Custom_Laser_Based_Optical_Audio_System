# Custom Laser-Based Optical Audio System

An open-source analog laser microphone and optical audio receiver designed from scratch in Altium Designer and fabricated as a single-layer CNC-milled PCB (Özyeğin University — EE301). The system projects a 650 nm red laser beam onto a vibrating surface and recovers voiceband audio from the reflected optical modulation using a reverse-biased **BPW34** PIN photodiode, an **OPA2197** transimpedance amplifier (TIA) with an active DC ambient-light cancellation servo, and an **NE5532** selectable-gain bandpass/headphone output stage.

<p align="center">
  <img src="Images/Main_PCB.jpg" alt="Assembled CNC-Milled Optical Receiver PCB" height="250"/>
  &nbsp;
  <img src="Images/TOP_3D.png" alt="Altium 3D PCB Render" height="250"/>
</p>

## Key Features

* **Optical Front-End:** Vishay **BPW34** silicon PIN photodiode paired with an **OPA2197IDR** low-noise transimpedance amplifier.
* **Active DC Ambient-Light Servo:** Integrator-driven BJT current sink (`OPA2197` + `BC847C`) cancels steady background daylight and laser DC photocurrent at the TIA summing node, preventing saturation without degrading AC voiceband gain.
* **Analog Audio Conditioning:** Multi-stage **NE5532** preamplifier with selectable LOW/HIGH gain, active voiceband filtering (~300 Hz – 3.4 kHz), onboard volume trim, and a 3.5 mm stereo headphone output driver.
* **Integrated Laser Driver:** Onboard adjustable current/brightness driver powering a 650 nm red laser diode module.
* **Ultra-Low-Noise Dual-Rail Supply:** Powered by a companion ±9 V hybrid power supply (±10.5 V switching pre-regulators post-regulated by **TPS7A4701** positive and **TPS7A3301** negative LDOs, verified at `+8.92 V / -8.98 V`).
* **In-House CNC Fabrication:** Single-layer bare-copper FR-4 board milled in-house, optically baffled with a black tube over the BPW34 to suppress ambient daylight shot noise and artificial lighting flicker, and sealed against oxidation with clear acrylic varnish.

## System Specifications

| Parameter | Specification |
| :--- | :--- |
| **Optical Wavelength** | 650 nm (Visible Red Laser Diode) |
| **Photodetector** | Vishay BPW34 Silicon PIN Photodiode (Top-View, 7.5 mm²) |
| **TIA & DC Servo Op-Amp** | TI OPA2197IDR |
| **Preamp / Filter / Output Driver** | NE5532 Dual Low-Noise Op-Amps |
| **Supply Rails** | Dual ±9 V (Measured: `+8.92 V` / `-8.98 V` via TPS7A4701 & TPS7A3301) |
| **Audio Output** | 3.5 mm TRS Headphone Jack (32 Ω headphone drive; line/mic recording via attenuator) |
| **PCB Fabrication** | Single-Layer CNC-Milled FR-4 (Altium Designer) |

## Repository Structure

| Folder | Description |
| :--- | :--- |
| [`Images/`](Images/) | Altium 3D/2D renders, bench assembly photos, and field-testing images (`TOP_3D.png`, `Main_PCB.jpg`). |
| [`Laser-Based-Optical-Audio-PCB/`](Laser-Based-Optical-Audio-PCB/) | Altium Designer project files, schematics, PCB layout, fabrication outputs, and Bill of Materials (BOM). |
| [`Recorded Audio/`](Recorded%20Audio/) | Audio recordings captured over the optical laser link during bench and outdoor night field tests. |
| [`Sim/`](Sim/) | Circuit simulation files (TIA stability, DC servo loop response, voiceband frequency response, and noise analysis). |

<!-- Optional: uncomment once you copy these into Images/
## Schematic & PCB Layout
<p align="center">
  <img src="Images/Sim_Circuit.png" alt="Full Receiver Schematic" width="48%"/>
  <img src="Images/TOP_2D.png" alt="2D PCB Layout" width="48%"/>
</p>
-->

## Hardware & Field-Testing Notes

* **Optical Baffling:** Because the bare BPW34 has wide visible/near-IR sensitivity, placing a short matte-black tube over the photodiode eliminates indoor LED/fluorescent flicker and sharply reduces daylight shot noise.
* **Power Supply Noise Isolation:** The negative supply rail feeds the DC servo current-sink stage, making negative-rail ripple rejection critical when steady laser light turns the servo transistor on. Post-regulating the switching rails with `TPS7A4701` / `TPS7A3301` LDOs (~1.5 V headroom) eliminates switching whine under illumination.
* **Recording on Laptops / Smartphones:** The onboard 3.5 mm jack (`J2`) is a 3-pole TRS headphone output. To record into a laptop or phone 4-pole TRRS combo jack, use a TRRS mic/headphone splitter with a `47 kΩ / 2.2 kΩ` resistive attenuator on the microphone input so the host detects an external mic and does not clip.
* **Laser Safety:** Never look directly into the 650 nm laser beam or direct specular reflections during optical alignment.

## Authors

* **Ebubekir Taşcı** — [@ebubekirtascieee](https://github.com/ebubekirtascieee)
* **Salih Burak Aydoğdu** — [@salihburock](https://github.com/salihburock)
  
## License

This project is released under the **MIT License** — see the [LICENSE](LICENSE) file for details.
