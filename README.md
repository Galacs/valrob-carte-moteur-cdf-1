# Carte moteur CDF 1

*Rev 1: 2025-11-23 - 2025-11-24 | Rev 2: 2025-11-24 - 2026-01-21*

ESP32-S3-WROOM-1 Dual 5A DC motor driver

## IC List

- ESP32-S3-WROOM-1 (Main MCU Module)
- AP2112K (MCU 3v3 LDO)
- DRV8874 (Integrated FETs H-bridge)

## Related repositories

- [Valrobotik/k-r1bou_moteur_ctrl](https://github.com/Valrobotik/k-r1bou_moteur_ctrl) (firmware for this board)
- [Galacs/valrob-carte-actionneurs-cdf-1](https://github.com/Galacs/valrob-carte-actionneurs-cdf-1) (related 2026 CDF board)
- [Galacs/valrob-carte-alim-cdf-1](https://github.com/Galacs/valrob-carte-alim-cdf-1) (related 2026 CDF board)
- [Galacs/valrob-carte-ihm-cdf-1](https://github.com/Galacs/valrob-carte-ihm-cdf-1) (related 2026 CDF board)
- [Galacs/valrob-pami-cdf-1](https://github.com/Galacs/valrob-pami-cdf-1) (related 2026 CDF board)

## Top preview

![Board top preview](docs/preview_top.png)

## Preview 3d render

![Board 3D preview](docs/preview_iso.png)

![Board bottom preview](docs/preview_bottom.png)

## Pin definitions

```c
#define EN_1_PIN 2
#define PH_1_PIN 3
#define SLEEP_1_PIN 5
#define FAULT_1_PIN 6
#define IPROPRI_1_PIN 7

#define EN_2_PIN 14
#define PH_2_PIN 17
#define SLEEP_2_PIN 21
#define FAULT_2_PIN 38
#define IPROPRI_2_PIN 18

#define SPI_CS_0_PIN 10
#define SPI_CS_1_PIN 8
#define SPI_MOSI_PIN 11
#define SPI_MISO_PIN 13
#define SPI_SCLK_PIN 12

#define ALERT_1_PIN 47
#define ALERT_2_PIN 48

#define BATT_SENSE_PIN 9
```
