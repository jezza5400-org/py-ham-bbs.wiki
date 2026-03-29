# **Technical Comparative Analysis of FM and FM-D Operational Modes in the Icom IC-705 Transceiver Architecture**

The evolution of amateur radio equipment from traditional analog circuitry to high-performance software-defined radio (SDR) architectures has necessitated a more nuanced approach to signal routing and mode definitions. In the Icom IC-705, this evolution is manifest in the distinction between standard Frequency Modulation (FM) and Frequency Modulation Data (FM-D). While both modes utilize frequency modulation as the underlying method for superimposing information onto a radio frequency carrier, they represent fundamentally different signal processing paths and hardware configurations within the transceiver's digital signal processing (DSP) environment.<sup>1</sup> To understand the operational and technical differences between these modes, one must examine the official documentation provided by Icom Inc., the underlying hardware architecture of the IC-705, and the specific software-driven logic that governs audio routing, filtering, and transmitter control.

## **Official Documentation and Hierarchy of Guidance**

The primary source for identifying the documented differences between FM and FM-D modes is the Icom IC-705 Basic Manual. Icom maintains a centralized repository for its manuals, and the specific link to the official documentation describing these modes is available at the following URL: https\://www\.icomeurope.com/wp-content/uploads/2024/06/IC-705\_ENG\_IM\_Basic\_7.pdf.<sup>1</sup> Within this document, specifically in the sections detailing the "Set Mode" and "Operating Mode" selections (typically found in chapters 3 and 8), the manufacturer outlines the functional intent of each mode.<sup>1</sup>

The documentation hierarchy for the IC-705 is structured to provide increasing levels of technical depth across different manuals. The Basic Manual serves as the foundational guide for initial setup and fundamental operations, including the selection of operating modes.<sup>1</sup> For a more granular understanding of the data communication protocols and the internal logic of the digital signal processing, the IC-705 Advanced Manual provides exhaustive detail on the "Connectors" menu, which is where the primary differentiation between FM and FM-D is configured.<sup>4</sup> Furthermore, for developers and users wishing to control these modes via computer software, the CI-V Reference Guide provides the specific hexadecimal commands required to toggle between standard and data modes.<sup>4</sup>

|                        |                                               |                                                                   |
| ---------------------- | --------------------------------------------- | ----------------------------------------------------------------- |
| **Document Title**     | **Primary Content Focus**                     | **Relevant Mode Section**                                         |
| IC-705 Basic Manual    | Hardware setup and core mode selection        | Chapter 3 (Basic Operation), Chapter 8 (Set Mode)                 |
| IC-705 Advanced Manual | In-depth menu configuration and data setup    | Section 2 (Data Communication), Section 18 (Advanced Connections) |
| CI-V Reference Guide   | Digital control commands and serial interface | Mode selection commands (Command 06)                              |
| Firmware Update Info   | Added features and tone control adjustments   | Tone Control settings in Data mode (V1.20+)                       |

The official documentation defines FM as the standard operating mode for voice communications, where the audio gain control (AGC) is fixed to a fast constant and the signal is optimized for human speech.<sup>1</sup> Conversely, FM-D is explicitly defined as the "Data mode" version of FM, utilized when the transceiver is controlled by PC-based software for digital communications such as packet radio or APRS.<sup>1</sup>

## **Hardware Architecture and Signal Path Logic**

The IC-705 employs a sophisticated signal processing architecture that varies based on the operating frequency. For signals below 25 MHz, the device utilizes an RF direct sampling system.<sup>2</sup> In this configuration, the incoming RF signal is immediately converted to digital data by an analog-to-digital converter (ADC) and processed within a field-programmable gate array (FPGA). This methodology eliminates many of the noise-inducing stages of traditional analog mixers. When operating above 25 MHz—which encompasses the 6-meter, 2-meter, and 70-centimeter bands where FM and FM-D are most frequently utilized—the transceiver adopts a down-conversion intermediate frequency (IF) sampling method.<sup>2</sup> In this mode, the signal is mixed down to an IF of 38.85 MHz before being digitized for the FPGA.

The significance of this architecture regarding FM and FM-D lies in the fact that both modes are essentially "software flags" within the FPGA's processing logic.<sup>9</sup> When the operator selects FM, the FPGA applies a specific set of algorithms designed for voice. When FM-D is engaged, the FPGA alters the signal path to prioritize transparency and digital integrity.

### **The Mechanism of Modulation Source Routing**

The most fundamental difference between FM and FM-D is the routing of the modulation source. In the IC-705, the "Data Mode" setting acts as a toggle for the input source matrix.<sup>1</sup> The transceiver allows the user to independently define which physical input provides the modulation signal depending on whether Data mode is active or inactive.

In the internal "Connectors" menu, located at SET > Connectors > MOD Input, the device offers two primary configuration points: "DATA OFF MOD" and "DATA MOD".<sup>1</sup> Under standard conditions, "DATA OFF MOD" is set to "MIC," which routes the audio from the hand microphone (HM-243) or a Bluetooth headset (VS-3) to the modulator.<sup>8</sup> When the radio is switched to FM-D, the system automatically shifts its attention to the source defined in "DATA MOD," which is typically set to "USB".<sup>1</sup>

This separation is critical for modern digital operations. If an operator were to use standard FM for a digital mode like FT8 or Winlink, any ambient noise in the room—such as a fan, a conversation, or the clicking of a keyboard—would be picked up by the microphone and transmitted alongside the data tones. This "hot mic" scenario is not only technically inefficient but can lead to interference that prevents other stations from decoding the digital signal.<sup>8</sup> By utilizing FM-D, the IC-705 physically or logically disconnects the microphone circuit and relies solely on the digital audio stream coming through the micro-USB port or the WLAN interface.<sup>8</sup>

### **Comparative Input Source Matrix**

|                      |                    |                                 |                               |
| -------------------- | ------------------ | ------------------------------- | ----------------------------- |
| **Modulation State** | **Default Source** | **Typical Physical Interface**  | **Purpose**                   |
| FM (Data OFF)        | MIC                | 2.5mm/3.5mm Jack or Bluetooth   | Voice Communication           |
| FM-D (Data ON)       | USB                | Micro-USB Port (Internal Codec) | PC-based Digital Modes        |
| FM-D (Alternative)   | LAN                | Wireless LAN / WLAN             | Remote Operation (RS-BA1)     |
| User Defined         | MIC, USB           | Combined Inputs                 | Mixed Voice/Data (e.g., MT63) |

The ability to set the source to "MIC, USB" allows for specialized operations where voice and data might coexist on the same frequency, a configuration sometimes used in emergency communications (EmComm) nets to provide rapid transitions between verbal instructions and digital manifests.<sup>8</sup>

## **Signal Conditioning and Audio Processing**

Beyond simple routing, the IC-705 applies different conditioning algorithms to the audio signal in FM versus FM-D modes. Human speech is highly irregular, with a wide dynamic range and specific spectral peaks. Analog FM voice communication typically uses pre-emphasis at the transmitter and de-emphasis at the receiver to improve the signal-to-noise ratio at higher audio frequencies.<sup>16</sup>

### **Pre-emphasis and De-emphasis in FM Voice**

In standard FM mode, the IC-705 applies a standard pre-emphasis curve, usually increasing at a rate of 6 dB per octave.<sup>16</sup> This compensates for the fact that in FM, the noise floor increases with frequency. By boosting the high-frequency components of the voice before transmission, the radio ensures they remain above the noise floor. The receiving radio then applies de-emphasis, which rolls off the high frequencies (along with the noise), restoring the natural balance of the voice.<sup>16</sup>

For many digital modes, however, this emphasis is undesirable. Modes like 9600 baud packet or high-speed VARA FM require a "flat" audio response, as they encode data using precise frequency shifts or phase changes that could be distorted by the pre-emphasis curve.<sup>17</sup> While the IC-705's implementation of FM-D is designed to provide a more transparent path than standard FM, technical reviews have noted that some level of processing may still be present due to the limitations of the internal DSP's fixed filters for FM bandwidths.<sup>17</sup>

### **Disabling Voice Processing Features**

Standard FM mode in the IC-705 allows for the use of several features designed to enhance voice "punch" and clarity, which are often automatically bypassed or should be manually disabled when switching to FM-D:

1. **Speech Compression:** The speech compressor (COMP) increases the average talk power by reducing the dynamic range of the voice signal.<sup>1</sup> In FM-D, this must be avoided, as any non-linear amplification of a digital waveform can lead to intermodulation distortion and excessive bandwidth occupancy.<sup>1</sup>

2. **Tone Control (EQ):** The IC-705 features adjustable bass and treble settings for both transmit and receive audio. Firmware version 1.20 explicitly added separate Tone Control settings specifically for Data mode, recognizing that the optimal equalization for a human voice is rarely the optimal equalization for a digital modem.<sup>13</sup>

3. **Microphone Gain:** In FM mode, the ALC (Automatic Level Control) meter is often used to set the microphone gain. In FM-D, the input level is controlled primarily by the "USB MOD Level" setting in the radio's menu or the "Playback" levels in the PC's operating system.<sup>1</sup>

## **Filtering and Bandwidth Characteristics**

A common misconception in amateur radio is that the IF filters for FM can be narrowed in the same way they are for Single Sideband (SSB) or Continuous Wave (CW). In the IC-705, the filtering architecture for FM and FM-D is distinct from the SSB-D (Data) modes.<sup>21</sup>

### **The Fixed Nature of FM Filtering**

In modes like SSB-D, the operator can adjust the Digital Twin PBT (Passband Tuning) to narrow the window to as little as 50 Hz to reject adjacent channel interference.<sup>21</sup> However, FM is a wideband mode by definition. The IC-705 provides three preset filters (FIL1, FIL2, and FIL3) for FM and FM-D, but these are generally fixed in width based on the required deviation of the signal.<sup>2</sup>

|                      |                      |                       |                                        |
| -------------------- | -------------------- | --------------------- | -------------------------------------- |
| **Filter Selection** | **Bandwidth (6 dB)** | **Bandwidth (40 dB)** | **Standard Application**               |
| **FIL 1 (Wide)**     | 15 kHz               | 22 kHz                | Standard FM (5 kHz Deviation)          |
| **FIL 2 (Mid)**      | 10 kHz               | 20 kHz                | FM-Narrow (2.5 kHz Deviation)          |
| **FIL 3 (Narrow)**   | 7.0 kHz              | 15 kHz                | Restricted Bandwidth/High Interference |

The technical documentation specifies that when the operator selects FIL 2 or FIL 3 in FM mode, the transceiver typically switches to "FM-Narrow" transmission.<sup>21</sup> This reduces the peak deviation from $\pm 5.0$ kHz to $\pm 2.5$ kHz. For digital modes, using FM-D with FIL 1 is the standard approach to ensure that the entire bandwidth of the data tones—especially for high-speed modes like VARA FM—is transmitted and received without clipping.<sup>2</sup>

### **Impact on Data Decoding**

The choice between FIL 1 and more restrictive filters in FM-D has direct consequences for data integrity. High-speed digital modes occupy a significant portion of the FM channel. If an operator mistakenly selects FIL 3 (7 kHz) while trying to run 9600 baud packet radio, the filter will cut off the high-frequency sidebands of the G3RUH or similar modulation, making the signal impossible for the receiving station to decode.<sup>17</sup> This is why FM-D is often paired with a "Flat" or "Wide" configuration in the internal DSP logic.

## **Control Interface and PTT Logic**

The method of triggering the transmitter—commonly referred to as Push-to-Talk (PTT)—is another area where FM and FM-D diverge. In standard FM, PTT is usually a physical event: the operator presses the button on the side of the microphone.<sup>8</sup> In the world of digital data, the transition to transmit must be automated and precisely timed.

### **CI-V and Hardware Keying**

In FM-D mode, the IC-705 expects the PTT command to arrive via the digital interface. This is accomplished in one of two ways:

1. **CAT Control (CI-V):** The computer sends a digital command over the USB cable using the Icom CI-V protocol. This is the most robust method, as it allows the software to confirm the radio's frequency and mode before transmitting.<sup>8</sup>

2. **RTS/DTR Keying:** The IC-705's USB interface creates two virtual COM ports. One is typically used for CAT control, while the second (often referred to as the "B" port) can be configured so that the "Request to Send" (RTS) or "Data Terminal Ready" (DTR) pins act as hardware PTT triggers.<sup>8</sup>

The documentation in the Advanced Manual describes the configuration of these ports under SET > Connectors > USB SEND/Keying.<sup>13</sup> A common issue for new users is attempting to use VOX (Voice Operated Xmit) for data. While the IC-705 supports VOX for the microphone in FM mode, many users have reported that "Data VOX" is not supported or is highly unreliable in FM-D mode, necessitating the use of the CAT or RTS methods for reliable operation.<sup>8</sup>

## **Contextualizing FM-D within Digital Ecosystems**

It is important to distinguish FM-D from other digital modes available on the IC-705, such as D-STAR. While FM-D is an analog frequency-modulated carrier used to transport digital sounds (AFSK), D-STAR is a natively digital protocol.<sup>2</sup>

### **D-STAR (DV Mode) vs. FM-D**

D-STAR uses Gaussian Minimum Shift Keying (GMSK) to transmit digitized voice and data.<sup>9</sup> In the IC-705, this is designated as "DV" mode. Unlike FM-D, which relies on the PC to encode and decode the data, DV mode uses an internal proprietary AMBE+2 codec to handle the digitization process.<sup>23</sup>

|                   |                         |                                |
| ----------------- | ----------------------- | ------------------------------ |
| **Feature**       | **FM-D (Data Mode)**    | **D-STAR (DV Mode)**           |
| Modulation Method | FM (Analog)             | GMSK (Digital)                 |
| Data Encoding     | External (PC Soundcard) | Internal (AMBE Codec)          |
| Bandwidth         | 15.0 kHz                | 6.25 kHz                       |
| Primary Use       | APRS, Winlink, Packet   | Digital Voice, D-PRS           |
| Error Correction  | Software-dependent      | Forward Error Correction (FEC) |

While FM-D is a versatile "wrapper" for any sound-based data mode, D-STAR is a specific standard with built-in networking capabilities, such as the D-STAR Gateway and the DR (D-STAR Repeater) function.<sup>1</sup> The IC-705 excels in both, but they occupy different sectors of the amateur radio digital landscape.

## **Hardware Performance and Sensitivity Analysis**

The performance of the IC-705 in both FM and FM-D is underpinned by the technical excellence of its receiver. For digital modes, sensitivity and dynamic range are paramount, as data packets can easily be lost to noise or receiver desensitization.<sup>26</sup>

### **Sensitivity Benchmarks**

The sensitivity of the FM receiver in the IC-705 is class-leading for a portable unit. Icom defines sensitivity as the minimum signal level required to achieve a 12 dB SINAD (Signal-to-Noise and Distortion ratio).

|               |                               |                   |
| ------------- | ----------------------------- | ----------------- |
| **Band**      | **Sensitivity (12 dB SINAD)** | **Preamp Status** |
| 28.0–29.7 MHz | 0.5 μV                        | Preamp 1 ON       |
| 50.0–54.0 MHz | 0.25 μV                       | Preamp 2 ON       |
| 144/430 MHz   | 0.18 μV                       | Preamp ON         |

Technical evaluations by independent researchers have confirmed these figures, noting that the MDS (Minimum Discernible Signal) in SSB mode can be as low as -141 dBm on the 2-meter band.<sup>10</sup> This high level of sensitivity ensures that even when operating with the 5 watts of power provided by the internal BP-272 battery, the operator can receive weak data packets from distant APRS digipeaters or Winlink gateways.<sup>2</sup>

### **RMDR and Phase Noise**

Reciprocal Mixing Dynamic Range (RMDR) is a measure of the receiver's ability to hear a weak signal in the presence of a strong adjacent signal. This is particularly relevant in dense urban environments or during contests where FM and FM-D signals might be closely spaced. The IC-705 achieves an RMDR of approximately 115 dB at a 20 kHz offset.<sup>26</sup> This performance is largely due to the low phase noise of the internal clock generator. However, because the IC-705 is an SDR, it can suffer from "ADC Overflow" (OVF) if an extremely strong signal (above -8 dBm) hits the front end, which can cause the receiver to block momentarily.<sup>26</sup>

## **Integrated Features and Preset Capabilities**

Recognizing the complexity of switching between voice (FM) and data (FM-D), Icom introduced the "PRESET" menu in firmware version 1.20.<sup>13</sup> This is one of the most powerful tools for the digital operator.

### **Utilizing the PRESET Menu for Data**

A "Preset" is a collection of radio settings saved to a memory location. This includes the operating mode (FM-D), the filter (FIL 1), the modulation input (USB), and even the display brightness.<sup>13</sup> By creating a "Digital" preset, an operator can switch the radio from a voice-optimized handheld to a computer-controlled data modem with a single touch of the screen.

Icom typically includes several factory-programmed presets, such as "VHF Packet," which are specifically designed to set the radio up for FM-D operation at 1200 or 9600 baud.<sup>15</sup> This feature mitigates the risk of forgetting a critical setting, such as leaving the speech compressor on or the modulation source set to the microphone, which could ruin a digital connection.

### **Wireless Data: Bluetooth and WLAN**

The IC-705 is unique in its class for including both Bluetooth and WLAN (Wireless LAN).<sup>2</sup> These interfaces offer alternative paths for FM-D modulation.

1. **Bluetooth:** Primarily used for the VS-3 headset, Bluetooth can also be used for data communications on some Android and iOS apps (such as APRSdroid). In this case, the DATA MOD source is set to "Bluetooth".<sup>8</sup>

2. **WLAN:** The IC-705 can act as an Access Point or a Station. Through the Icom RS-BA1 software or other third-party remote utilities, the FM-D audio can be streamed over a Wi-Fi network. This allows for "true wireless" data operation, where the radio is placed at the antenna feed point and controlled from a laptop inside a house.<sup>2</sup>

## **Practical Application Case Studies**

The difference between FM and FM-D becomes most apparent in practical deployment scenarios, such as Winlink, APRS, and VARA FM.

### **Winlink and VARA FM**

Winlink is a global radio email system that relies heavily on the VARA FM modem software. VARA FM uses orthogonal frequency-division multiplexing (OFDM) to achieve high data rates over standard FM channels. For VARA FM to work at its maximum potential, the radio must be in FM-D mode.<sup>22</sup>

In VARA FM "Wide" mode, the modem expects the radio to provide a full 15 kHz passband and a linear frequency response. If the radio is left in standard FM, the pre-emphasis curve will distort the OFDM carriers, leading to a high bit error rate (BER) and a significant drop in throughput.<sup>18</sup> Furthermore, because Winlink sessions can last several minutes, using FM-D ensures that the transceiver's fan (if using an external amplifier like the PA-705) and power management systems are optimized for the 100% duty cycle of data transmission.<sup>20</sup>

### **APRS and Packet Radio**

Automatic Packet Reporting System (APRS) traditionally uses 1200 baud Bell 202 AFSK. While this mode is relatively robust and can work in standard FM, the use of FM-D is preferred for its "mute" functionality.<sup>15</sup>

When a Raspberry Pi or a PC is running an APRS digipeater (using software like Direwolf), it requires constant access to the radio's receiver. If the radio is in FM mode with a microphone connected, any noise in the room will trigger the software's TNC and could be misinterpreted as a packet or cause the TNC to stay in "busy" mode, preventing it from transmitting its own beacons.<sup>8</sup> Switching to FM-D ensures a clean, isolated interface between the digital controller and the radio.

## **Technical Synthesis and Conclusion**

The distinction between FM and FM-D in the Icom IC-705 is a reflection of the device's dual nature as both a traditional voice transceiver and a sophisticated digital data terminal. While they share the same frequency modulation foundation, their divergence in the digital signal processing chain is absolute.

FM mode is a voice-centric environment. It prioritizes the intelligibility of the human voice through the use of pre-emphasis, speech compression, and specific AGC constants. It is physically tied to the microphone inputs and is designed for the interactive, manual nature of voice communication.<sup>1</sup>

FM-D mode is a data-centric environment. It prioritizes signal transparency and interface isolation. By re-routing modulation to the USB or WLAN ports, bypassing voice-shaping compression, and allowing for "flat" frequency response, FM-D transforms the IC-705 into a transparent pipe for digital information.<sup>1</sup>

For the modern amateur radio operator, the choice is not merely a matter of menu selection but a fundamental configuration of the radio's SDR architecture. Proper use of FM-D ensures spectral purity, prevents "hot mic" interference, and allows for the high-speed throughput required by modern modems. As amateur radio continues to integrate more deeply with computer-based communications, the importance of these "Data Mode" implementations will only increase, making the IC-705 a foundational tool for the next generation of digital operators.<sup>10</sup>

#### **Works cited**

1. IC-705 BASIC MANUAL - Icom, accessed March 19, 2026, <https://www.icomeurope.com/wp-content/uploads/2024/06/IC-705_ENG_IM_Basic_7.pdf>

2. IC-705 | Products - Icom America, accessed March 19, 2026, <https://www.icomamerica.com/lineup/products/IC-705/>

3. Basic Manual: Hf/Vhf/Uhf All Mode Transceiver | PDF | Computer Keyboard | Radio - Scribd, accessed March 19, 2026, <https://www.scribd.com/document/500962136/IC-705-ENG-Basic-Manual-4a-3-24-2021>

4. IC-705 ADVANCED MANUAL - source url, accessed March 19, 2026, <https://static.dxengineering.com/global/images/instructions/ico-ic-705_he.pdf>

5. IC-705 ADVANCED MANUAL - Icom UK, accessed March 19, 2026, <https://icomuk.co.uk/files/icom/PDF/advancedManuals/IC-705_ENG_Advanced_1a.pdf>

6. Review - Icom IC-705, accessed March 19, 2026, <http://www.radiomanual.info/schemi/ICOM_HF/IC-705_review_2021.pdf>

7. IC-705 Instructions and FAQs - Icom America, accessed March 19, 2026, <https://icomamericasupport.zendesk.com/hc/en-us/articles/35050966822036>

8. DATA MODE VOX question - Icom705 - Groups.io, accessed March 19, 2026, <https://groups.io/g/icom705/topic/data_mode_vox_question/86020688>

9. IC-705, accessed March 19, 2026, <http://www.radiomanual.info/schemi/ICOM_HF/IC-705_broch.pdf>

10. Icom IC-705 HF/VHF/UHF Multimode Portable Transceiver, accessed March 19, 2026, <https://static.dxengineering.com/global/images/technicalarticles/ico-ic-705_ng.pdf>

11. IC-705, accessed March 19, 2026, <https://static.dxengineering.com/global/images/chartsguides/i/ico-ic-705_xc.pdf>

12. Switching Modes - Icom705 - Groups.io, accessed March 19, 2026, <https://groups.io/g/icom705/topic/switching_modes/101017969>

13. IC-705 Firmware Update Information - Adradiocoms, accessed March 19, 2026, <https://adradiocoms.com/files/icom/files/not-IC-705_ENG_Info_V120_0a-en.pdf>

14. IC-705 | Products | Icom Inc., accessed March 19, 2026, <https://www.icomjapan.com/lineup/products/IC-705/>

15. W3TM Shack - Icom IC-705, accessed March 19, 2026, <https://w3tm.org/shack/ic-705.html>

16. Pre-Emphasis and De-Emphasis - Repeater Builder®, accessed March 19, 2026, <https://www.repeater-builder.com/projects/pre-and-de-emphasis.html>

17. 9k6 Packet Radio with IC 705? : r/amateurradio - Reddit, accessed March 19, 2026, <https://www.reddit.com/r/amateurradio/comments/pocmf6/9k6_packet_radio_with_ic_705/>

18. Yaesu, Icom, Kenwood DATA Jack 6 Pin Mini Wiring Notes - Ham Radio DX, accessed March 19, 2026, <https://hamradiodx.net/yaesu-icom-kenwood-data-port/>

19. ICOM IC-705 Feature Walk-Through - QRZ Forums, accessed March 19, 2026, <https://forums.qrz.com/index.php?threads/icom-ic-705-feature-walk-through.723449/>

20. cw | ve3ips, accessed March 19, 2026, <https://ve3ips.wordpress.com/tag/cw/>

21. IC-7300 Transceiver Basic Manual | PDF | Electromagnetic Interference | Radio - Scribd, accessed March 19, 2026, <https://www.scribd.com/document/831693080/User-Manual-IC-7300>

22. VARA FM Frequency control on IC-705 - Groups.io, accessed March 19, 2026, <https://groups.io/g/VARA-MODEM/topic/vara_fm_frequency_control_on/95606892>

23. D-STAR - Wikipedia, accessed March 19, 2026, <https://en.wikipedia.org/wiki/D-STAR>

24. IC-905 | Products | Icom Inc., accessed March 19, 2026, <https://www.icomjapan.com/lineup/products/IC-905/>

25. ID-52A | Products - Icom America, accessed March 19, 2026, <https://www.icomamerica.com/lineup/products/ID-52A/>

26. IC-705 - TEST - Werner Schnorrenberg , DC4KU - DARC, accessed March 19, 2026, <https://dc4ku.darc.de/IC-705_english.pdf>

27. IC-705 User Evaluation & Test Report - QSL.net, accessed March 19, 2026, <https://www.qsl.net/ab4oj/icom/ic705/705notes.pdf>

28. Portable APRS digipeater using an Icom 705 and Raspberry Pi - K9SWX, accessed March 19, 2026, <https://www.k9swx.com/portable-aprs-digipeater-using-an-icom-705-and-raspberry-pi/>

29. Icom IC-705 HF/VHF/UHF Multimode Portable Transceiver - Classic International, accessed March 19, 2026, <https://www.classicinternational.eu/_clientfiles/info_extra/qst-arrl-review-icom-ic705.pdf>
