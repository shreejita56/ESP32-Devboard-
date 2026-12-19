# ESP32-Devboard-
<img width="722" height="701" alt="Screenshot 2026-12-20 003914" src="https://github.com/user-attachments/assets/a8d13567-ace1-42a7-a121-5cd83057fe56" />

So I made a custom ESP32 Dev board based on ESP32-S3-WROOM-1 which has a total of 30 connector pin 15 on each side. It has a 3.3V voltage regulator AP63203WU with pi filter and reverse polarity protection. It also holds Reset and Boot button also has all the other features that is available on a standard ESP32 like Bluetooth connectivity . It also doesn't need an external flash or oscillator as they are inbuilt into  ESP32-S3-WROOM-1

### Features
- Based on ESP32-S3-WROOM-1
- compact design
- AP63203WU as 3.3V Voltage regulator
- With Pi-filter and reverse polarity  protection
- Has 2 set of 15 connector one on each side


## Bill of Materials (BOM)

### 1. Components

| Name | Description | Quantity | Total Price (USD) | Link |
|---|---|---:|---:|---|
| C2 | 47uF aluminum electrolytic capacitor, 450V | 2 | 1.3448 | [JLCPCB](https://jlcpcb.com/partdetail/3127-KM476M450K25RR0VH2FP0/C2746) |
| C3 | 10uF, 6.3V, X5R, 0603 capacitor | 8 | 0.2060 | [JLCPCB](https://jlcpcb.com/partdetail/2043-CL10A106MQ8NNNC/C1691) |
| C4 | 100nF, 6.3V, X5R, 0201 capacitor | 8 | 0.0380 | [JLCPCB](https://jlcpcb.com/partdetail/MurataElectronics-GRM033R60J104KE19D/C76928) |
| C5 | 22uF, 10V, X5R, 1206 capacitor | 8 | 1.4552 | [JLCPCB](https://jlcpcb.com/partdetail/2211-1206X226K100NT/C1859) |
| C6 | 22uF, 10V, X5R, 1206 capacitor | 8 | 1.4552 | [JLCPCB](https://jlcpcb.com/partdetail/2211-1206X226K100NT/C1859) |
| C1X1, C2X1, C3X1, C5(1UF)1, C6(100NF)1 | 10uF, 16V, X5R, 0805 capacitor | 8 | 0.4300 | [JLCPCB](https://jlcpcb.com/partdetail/2065-CL21A106KOQNNNE/C1713) |
| D1 | 0201 LED indicator | 8 | 0.6140 | [JLCPCB](https://jlcpcb.com/partdetail/MEIHUA-MHT126UGCT/C55613447) |
| D8 | 1N4001 general-purpose diode, DO-41 | 4 | 0.1092 | [JLCPCB](https://jlcpcb.com/partdetail/MDD_Microdiode_Semiconductor-1N4001/C2456) |
| J1 | USB-C receptacle, 16-pin | 0 | 0.0000 | [JLCPCB](https://jlcpcb.com/partdetail/Waveshare-USB_CANA/C22438989) |
| L1 | 2.2uH power inductor, 2.3A | 8 | 0.5380 | [JLCPCB](https://jlcpcb.com/partdetail/SHOUHAN-CY43_22UH/C2929416) |
| L2 | 4.7uH, 0603 inductor | 8 | 0.5000 | [JLCPCB](https://jlcpcb.com/partdetail/Sunlord-SDFL1608Q4R7KTF/C1034) |
| Q1 | AO3401A P-channel MOSFET | 4 | 0.4728 | [JLCPCB](https://jlcpcb.com/partdetail/Alpha_OmegaSemicon-AO3401A/C15127) |
| R1, R2 | 33Ω, 0201 resistor | 8 | 0.0240 | [JLCPCB](https://jlcpcb.com/partdetail/301748-RC01W33R0FT/C320843) |
| R3, R4 | 5.1kΩ, 0201 resistor | 8 | 0.0200 | [JLCPCB](https://jlcpcb.com/partdetail/259874-0201WMF5101TEE/C270344) |
| R6 | 1kΩ, 0201 resistor | 4 | 0.0240 | [JLCPCB](https://jlcpcb.com/partdetail/SAE-1RC0201J0102/C54530604) |
| R1(10K)1, R2(100R)1 | Resettable fuse, 0805 | 4 | 0.5280 | [JLCPCB](https://jlcpcb.com/partdetail/FuzetecTech-FSMD050_0805R/C181350) |
| SW1, SW2 | SPST slide/rocker DIP switch | 4 | 2.1900 | [JLCPCB](https://jlcpcb.com/partdetail/55973-DSIC01LSGET/C54948) |
| U5 | ESP32-S3-WROOM-1U-N16R8 module | 2 | 10.6934 | [JLCPCB](https://jlcpcb.com/partdetail/3522416-ESP32_S3_WROOM_1UN16R8/C3013946) |
| U2 | AP63203WU step-down DC-DC converter | 2 | 0.0000 | [JLCPCB](https://jlcpcb.com/partdetail/DiodesIncorporated-AP63203WU7/C780769) |

### 2.  Cost Breakdown

| Description | Total Price (USD) |
|---|---:|
| Setup Fee | 25.75 |
| Stencil | 8.27 |
| Components (16 items) | 19.19 |
| Feeders Loading Fee | 21.70 |
| SMT Assembly | 0.87 |
| Hand-soldering Labor Fee | 3.61 |
| Manual Assembly | 0.30 |
| X-Ray Inspection | 3.30 |
| Packaging Fee | 0.50 |
| **Standard PCBA Price** | **83.49** |
| Shipping | 11.20 |
| **GRAND TOTAL** | **94.69** |


## Schematics
<img width="1082" height="503" alt="image" src="https://github.com/user-attachments/assets/467f005b-6693-4ebb-8cc2-95b054f77709" />

## PCB
<img width="846" height="706" alt="Screenshot 2026-12-20 003835" src="https://github.com/user-attachments/assets/36dd3ef5-4455-4fce-9a56-8d690cedfd37" />

## CAD
<img width="722" height="701" alt="Screenshot 2026-12-20 003914" src="https://github.com/user-attachments/assets/cb60f205-3d42-4022-a016-f2ac50d26f0f" />
<img width="892" height="757" alt="Screenshot 2026-12-20 003926" src="https://github.com/user-attachments/assets/f24f5dd6-a9b3-49b0-979c-b6611785efbc" />



**Total Cost: $94.69 USD**

    
