# Maple Mini pinout


| Pin | GPIO | ADC | Timer | I2C | UART | SPI | 5 V? |
|:---:|:----:|:---:|:-----:|:---:|:----:|:---:|:----:| 
| D0 | PB11 | X | X | 2_SDA | 3_RX | X | Yes |
| D1 | PB10 | X | X | 2_SCL | 3_TX | X | Yes |
| D2 | PB2 | X | X | X | X | X | Yes |
| D3 | PB0 | CH8 | 3_CH3 | X | X | X | X |
| D4 | PA7 | CH7 | 3_CH2 | X | X | 1_MOSI | X |
| D5 | PA6 | CH6 | 3_CH1 | X | X | 1_MISO | X |
| D6 | PA5 | CH5 | X | X | X | 1_SCK | X |
| D7 | PA4 | CH4 | X | X | 2_CK | 1_NSS | X |
| D8 | PA3 | CH3 | 2_CH4 | X | 2_RX | X | X |
| D9 | PA2 | CH2 | 2_CH3 | X | 2_TX | X | X |
| D10 | PA1 | CH1 | 2_CH2 | X | 2_RTS | X | X |
| D11 | PA0 | CH0 | 2_CH1_ETR | X | 2_CTS | X | X |
| D12 | PC15 | X | X | X | X | X | X |
| D13 | PC14 | X | X | X | X | X | X |
| D14 | PC13 | X | X | X | X | X | X |
| D15 | PB7 | X | 4_CH2 | 1_SDA | X | X | Yes |
| D16 | PB6 | X | 4_CH1 | 1_SCL | X | X | Yes |
| D17 | PB5 | X | X | 1_SMBA | X | X | X |
| D18 | PB4 | X | X | X | X | X | Yes |
| D19 | PB3 | X | X | X | X | X | Yes |
| D20 | PA15 | X | X | X | X | X | Yes |
| D21 | PA14 | X | X | X | X | X | Yes |
| D22 | PA13 | X | X | X | X | X | Yes |
| D23 | PA12 | X | 1_ETR | X | 1_RTS | X | Yes |
| D24 | PA11 | X | 1_CH4 | X | 1_CTS | X | Yes |
| D25 | PA10 | X | 1_CH3 | X | 1_RX | X | Yes |
| D26 | PA9 | X | 1_CH2 | X | 1_TX | X | Yes |
| D27 | PA8 | X | 1_CH1 | X | 1_CK | X | Yes |
| D28 | PB15 | X | X | X | X | 2_MOSI | Yes |
| D29 | PB14 | X | X | X | 3_RTS | 2_MISO | Yes |
| D30 | PB13 | X | X | X | 3_CTS | 2_SCK | Yes |
| D31 | PB12 | X | 1_BKIN | 2_SMBA | 3_CK | 2_NSS | Yes |
| D32 | PB8 | X | 4_CH3 | X | X | X | Yes |
| D33 | PB1 | CH9 | 3_CH4 | X | X | X | X |

* D32 - on board button (The pin will read HIGH when the button is pressed.)
* D33 - on board LED (PWM supported)

* D23 - USB D+ line
* D24 - USB D- line