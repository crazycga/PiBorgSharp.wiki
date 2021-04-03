The commands in the libraries contain commonalities.  This chart keeps track of them for cross-library compatibility and consistency.

|*Command*|*ThunderBorg*|*Diabolo*|*ZeroBorg*|*UltraBorg*|
|---------|-------------|---------|---------|---------|
| I2C_MAX_LEN | 6 | 4 | 4 / 24 | 4 |
| I2C_ID | 0x15 | 0x37 | 0x40 | 0x36 |
|---------|-------------|---------|---------|---------|
| COMMAND_SET_LED |  |  | 0x01 |  |
| COMMAND_GET_LED |  |  | 0x02 |  |
| COMMAND_SET_LED1 | 0x01 |  |  |  |
| COMMAND_GET_LED1 | 0x02 |  |  |  |
| COMMAND_SET_LED2 | 0x03 |  |  |  |
| COMMAND_GET_LED2 | 0x04 |  |  |  |
| COMMAND_GET_LEDS | 0x05 |  |  |  |
| COMMAND_SET_LED_BATT_MON | 0x06 |  |  |  |
| COMMAND_GET_LED_BATT_MON | 0x07 |  |  |  |
| COMMAND_SET_A_FWD | 0x08 | 0x03 | 0x03 |  |
| COMMAND_SET_A_REV | 0x09 | 0x04 | 0x04 |  |
| COMMAND_GET_A | 0x0A | 0x05 | 0x05 |  |
| COMMAND_SET_B_FWD | 0x0B | 0x06 | 0x06 |  |
| COMMAND_SET_B_REV | 0x0C | 0x07 | 0x07 |  |
| COMMAND_GET_B | 0x0D | 0x08 | 0x08 |  |
| COMMAND_SET_C_FWD |  |  | 0x09 |  |
| COMMAND_SET_C_REV |  |  | 0x0A |  |
| COMMAND_GET_C |  |  | 0x0B |  |
| COMMAND_SET_D_FWD |  |  | 0x0C |  |
| COMMAND_SET_D_REV |  |  | 0x0D |  |
| COMMAND_SET_D |  |  | 0x0E |  |
| COMMAND_ALL_OFF | 0x0E | 0x09 | 0x0F |  |
| COMMAND_GET_DRIVEA_FAULT | 0x0F |  |  |  |
| COMMAND_GET_DRIVEB_FAULT | 0x10 |  |  |  |
| COMMAND_SET_ALL_FWD | 0x11 | 0x0F | 0x10 |  |
| COMMAND_SET_ALL_REV | 0x12 | 0x10 | 0x11 |  |
| COMMAND_MOVE_A_FWD |  | 0x15 |  |  |
| COMMAND_MOVE_A_REV |  | 0x16 |  |  |
| COMMAND_MOVE_B_FWD |  | 0x17 |  |  |
| COMMAND_MOVE_B_REV |  | 0x18 |  |  |
| COMMAND_MOVE_ALL_FWD |  | 0x19 |  |  |
| COMMAND_MOVE_ALL_REV |  | 0x1A |  |  |
| COMMAND_SET_FAILSAFE | 0x13 | 0x11 | 0x12 |  |
| COMMAND_GET_FAILSAFE | 0x14 | 0x12 | 0x13 |  |
| COMMAND_SET_ENC_MODE |  | 0x13 |  |  |
| COMMAND_GET_ENC_MODE |  | 0x14 |  |  |
| COMMAND_GET_ENC_MOVING |  | 0x1B |  |  |
| COMMAND_SET_ENC_SPEED |  | 0x1C |  |  |
| COMMAND_GET_ENC_SPEED |  | 0x1D |  |  |
| COMMAND_SET_ENABLED |  | 0x1E |  |  |
| COMMAND_GET_ENABLED |  | 0x1F |  |  |
|  |  |  |  |  |
| COMMAND_GET_BATT_VOLT | 0x15 |  |  |  |
| COMMAND_SET_BATT_LIMITS | 0x16 |  |  |  |
| COMMAND_GET_BATT_LIMITS | 0x17 |  |  |  |
| COMMAND_WRITE_EXTERNAL_LED | 0x18 |  |  |  |
| COMMAND_RESET_EPO |  | 0x0A | 0x14 |  |
| COMMAND_GET_EPO |  | 0x0B | 0x15 |  |
| COMMAND_SET_EPO_IGNORE |  | 0x0C | 0x16 |  |
| COMMAND_GET_EPO_IGNORE |  | 0x0D | 0x17 |  |
| COMMAND_GET_NEW_IR |  |  | 0x18 |  |
| COMMAND_GET_LAST_IR |  |  | 0x19 |  |
| COMMAND_SET_LED_IR |  |  | 0x1A |  |
| COMMAND_GET_LED_IR |  |  | 0x1B |  |
| COMMAND_GET_ANALOG1 |  |  | 0x1C |  |
| COMMAND_GET_ANALOG2 |  |  | 0x1D |  |
| COMMAND_GET_TIME_USM1 |  |  |  | 0x01 |
| COMMAND_GET_TIME_USM2 |  |  |  | 0x02 |
| COMMAND_GET_TIME_USM3 |  |  |  | 0x03 |
| COMMAND_GET_TIME_USM4 |  |  |  | 0x04 |
| COMMAND_SET_PWM1 |  |  |  | 0x05 |
| COMMAND_GET_PWM1 |  |  |  | 0x06 |
| COMMAND_SET_PWM2 |  |  |  | 0x07 |
| COMMAND_GET_PWM2 |  |  |  | 0x08 |
| COMMAND_SET_PWM3 |  |  |  | 0x09 |
| COMMAND_GET_PWM3 |  |  |  | 0x0A |
| COMMAND_SET_PWM4 |  |  |  | 0x0B |
| COMMAND_GET_PWM4 |  |  |  | 0x0C |
| COMMAND_CALIBRATE_PWM1 |  |  |  | 0x0D |
| COMMAND_CALIBRATE_PWM2 |  |  |  | 0x0E |
| COMMAND_CALIBRATE_PWM3 |  |  |  | 0x0F |
| COMMAND_CALIBRATE_PWM4 |  |  |  | 0x10 |
| COMMAND_GET_PWM_MIN_1 |  |  |  | 0x11 |
| COMMAND_GET_PWM_MAX_1 |  |  |  | 0x12 |
| COMMAND_GET_PWM_BOOT_1 |  |  |  | 0x13 |
| COMMAND_GET_PWM_MIN_2 |  |  |  | 0x14 |
| COMMAND_GET_PWM_MAX_2 |  |  |  | 0x15 |
| COMMAND_GET_PWM_BOOT_2 |  |  |  | 0x16 |
| COMMAND_GET_PWM_MIN_3 |  |  |  | 0x17 |
| COMMAND_GET_PWM_MAX_3 |  |  |  | 0x18 |
| COMMAND_GET_PWM_BOOT_3 |  |  |  | 0x19 |
| COMMAND_GET_PWM_MIN_4 |  |  |  | 0x1A |
| COMMAND_GET_PWM_MAX_4 |  |  |  | 0x1B |
| COMMAND_GET_PWM_BOOT_4 |  |  |  | 0x1C |
| COMMAND_SET_PWM_MIN_1 |  |  |  | 0x1D |
| COMMAND_SET_PWM_MAX_1 |  |  |  | 0x1E |
| COMMAND_SET_PWM_BOOT_1 |  |  |  | 0x1F |
| COMMAND_SET_PWM_MIN_2 |  |  |  | 0x20 |
| COMMAND_SET_PWM_MAX_2 |  |  |  | 0x21 |
| COMMAND_SET_PWM_BOOT_2 |  |  |  | 0x22 |
| COMMAND_SET_PWM_MIN_3 |  |  |  | 0x23 |
| COMMAND_SET_PWM_MAX_3 |  |  |  | 0x24 |
| COMMAND_SET_PWM_BOOT_3 |  |  |  | 0x25 |
| COMMAND_SET_PWM_MIN_4 |  |  |  | 0x26 |
| COMMAND_SET_PWM_MAX_4 |  |  |  | 0x27 |
| COMMAND_SET_PWM_BOOT_4 |  |  |  | 0x28 |
| COMMAND_GET_FILTER_USM1 |  |  |  | 0x29 |
| COMMAND_GET_FILTER_USM2 |  |  |  | 0x2A |
| COMMAND_GET_FILTER_USM3 |  |  |  | 0x2B |
| COMMAND_GET_FILTER_USM4 |  |  |  | 0x2C |
| COMMAND_GET_ID | 0x99 | 0x99 | 0x99 | 0x99 |
| COMMAND_SET_I2C_ADD | 0xAA | 0xAA | 0xAA | 0xAA |
