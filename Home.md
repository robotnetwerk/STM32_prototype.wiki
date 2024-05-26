Welcome to the STM32_prototype wiki!

### STM32 Project Plan

#### 1. Lezen en Schrijven van de SD-kaart
- [x] **Hardware Voorbereiding**
  - [x] Verbind de SD-kaartmodule met de STM32.
  - [x] Controleer de pinconfiguratie in STM32CubeMX.
- [x] **Software Voorbereiding**
  - [x] Installeer en configureer de FATFS middleware in STM32CubeMX.
  - [x] Genereer het code-framework.
- [ ] **Implementatie**
  - [ ] Schrijf functies voor het initialiseren van de SD-kaart, lezen en schrijven van bestanden:
    ```c
    // Init SD
    if (f_mount(&SDFatFS, (TCHAR const*)SDPath, 1) != FR_OK) {
      // Mounting error
    } else {
      // SD card mounted
    }

    // Open a file
    if (f_open(&MyFile, "data.txt", FA_OPEN_ALWAYS | FA_READ | FA_WRITE) != FR_OK) {
      // File open error
    } else {
      // Write to file
      f_printf(&MyFile, "Hello World!");
      f_close(&MyFile);
    }
    ```
- [ ] **Testen**
  - [ ] Voer tests uit om te controleren of bestanden correct kunnen worden gelezen en geschreven naar de SD-kaart.
  - [x] kaart openen, bestand openen voor schrijven en schrijf actie + close werkt

#### 2. Controle en Interactie met Nextion Display via UART
- [x] **Hardware Voorbereiding**
  - [x] Verbind het Nextion display met de STM32 via UART.
- [x] **Software Voorbereiding**
  - [x] Configureer UART in STM32CubeMX.
  - [x] Genereer het code-framework.
- [x] **Implementatie**
  - [x] Schrijf functies om commando's naar het Nextion display te sturen:
    ```c
    void Nextion_SendCommand(char* cmd) {
      char buf[64];
      snprintf(buf, sizeof(buf), "%s\xFF\xFF\xFF", cmd);
      HAL_UART_Transmit(&huart2, (uint8_t*)buf, strlen(buf), HAL_MAX_DELAY);
    }

    // Voorbeeld om de kleur van een knop te veranderen
    Nextion_SendCommand("recorder.val=1");
    Nextion_SendCommand("recorder.bco=63488"); // Rood
    ```
- [ ] **Testen**
  - [ ] Controleer de communicatie met het Nextion display door verschillende commando's te sturen en feedback te verifiëren.

#### 3. Pin voor "Out of Range" Status van de Voorversterker
- [ ] **Hardware Voorbereiding**
  - [ ] Configureer een GPIO pin als input voor de "out of range" status.
- [ ] **Software Voorbereiding**
  - [ ] Configureer de GPIO in STM32CubeMX.
  - [ ] Genereer het code-framework.
- [ ] **Implementatie**
  - [ ] Schrijf een functie om de status van de pin te controleren en log deze naar de SD-kaart:
    ```c
    int status = HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_0);
    if (status) {
      // Log status naar SD-kaart
      f_open(&MyFile, "log.txt", FA_OPEN_APPEND | FA_WRITE);
      f_printf(&MyFile, "Out of Range detected\n");
      f_close(&MyFile);
    }
    ```
- [ ] **Testen**
  - [ ] Test de "out of range" detectie door de pin handmatig te activeren en te controleren of de status correct wordt gelogd.

#### 4. GPS NMEA Logging
- [x] **Hardware Voorbereiding**
  - [x] Verbind de GPS module via UART met de STM32.
- [x] **Software Voorbereiding**
  - [x] Configureer UART in STM32CubeMX.
  - [x] Genereer het code-framework.
- [ ] **Implementatie**
  - [ ] Schrijf een functie om GPS data te lezen en te loggen:
    ```c
    char gps_data[128];
    HAL_UART_Receive(&huart1, (uint8_t*)gps_data, sizeof(gps_data), HAL_MAX_DELAY);

    // Log data naar SD-kaart
    f_open(&MyFile, "gps_log.txt", FA_OPEN_APPEND | FA_WRITE);
    f_printf(&MyFile, "%s\n", gps_data);
    f_close(&MyFile);
    ```
- [ ] **Testen**
  - [ ] Test de GPS logging door de GPS module te activeren en de gelogde NMEA strings te verifiëren.

#### 5. LED Aansturing via I2C IO Expander (PCA965)
- [x] **Hardware Voorbereiding**
  - [x] Verbind de PCA965 I2C IO expander met de STM32. PD12==I2C4_SCL PD13=I2C4_SDA
- [x] **Software Voorbereiding**
  - [x] Configureer I2C in STM32CubeMX.
  - [x] Genereer het code-framework.
- [x] **Implementatie**
  - [x] Schrijf functies om de LEDs aan te sturen via de PCA965:
    ```c
    HAL_I2C_Master_Transmit(&hi2c1, PCA965_ADDR, data, data_length, HAL_MAX_DELAY);
    ```
- [ ] **Testen**
  - [ ] Test de LED aansturing door verschillende patronen te sturen naar de LEDs en de visuele output te verifiëren.

#### 6. Uitbreiding van ADC Ingangen van 3 naar 7
- [ ] **Hardware Voorbereiding**
  - [ ] Configureer de extra ADC ingangen op de STM32.
- [ ] **Software Voorbereiding**
  - [ ] Configureer de ADC in STM32CubeMX voor 7 ingangen.
  - [ ] Genereer het code-framework.
- [ ] **Implementatie**
  - [ ] Schrijf functies om de ADC waarden te lezen:
    ```c
    HAL_ADC_Start(&hadc1);
    HAL_ADC_PollForConversion(&hadc1, HAL_MAX_DELAY);
    uint32_t adc_value = HAL_ADC_GetValue(&hadc1);
    ```
- [ ] **Testen**
  - [ ] Test de ADC ingangen door verschillende analoge signalen aan te bieden en de gemeten waarden te verifiëren.

#### 7. Genereren van Tonen met PWM tussen 440 Hz en 2.2 kHz
- [ ] **Hardware Voorbereiding**
  - [ ] Configureer de PWM output pin op de STM32.
  - [ ] Verbind de pieper met de PWM output pin.
- [ ] **Software Voorbereiding**
  - [ ] Configureer TIM3 (of een andere beschikbare timer) in PWM modus in STM32CubeMX.
    - [ ] Stel de timer zo in dat de periode overeenkomt met de frequentie van het PWM signaal (bijv. 50% duty cycle).
  - [ ] Genereer het code-framework.
- [ ] **Implementatie**
  - [ ] Schrijf functies om de PWM frequentie aan te passen:
    ```c
    void Set_PWM_Frequency(TIM_HandleTypeDef *htim, uint32_t channel, uint32_t frequency) {
        uint32_t timer_clock = HAL_RCC_GetPCLK1Freq(); // Of HAL_RCC_GetPCLK2Freq() afhankelijk van de timer
        uint32_t prescaler = (timer_clock / 1000000) - 1; // Prescaler voor 1 MHz timer basis
        uint32_t period = (1000000 / frequency) - 1; // Periode voor de gewenste frequentie

        htim->Instance->PSC = prescaler;
        htim->Instance->ARR = period;
        htim->Instance->CCR1 = period / 2; // 50% duty cycle, afhankelijk van het kanaal
        HAL_TIM_PWM_Start(htim, channel);
    }

    // Voorbeeld: Stel de frequentie in op 440 Hz
    Set_PWM_Frequency(&htim3, TIM_CHANNEL_1, 440);
    ```
- [ ] **Testen**
  - [ ] Test de PWM output door verschillende frequenties in te stellen en te controleren of de pieper de juiste tonen produceert.

#### 8. Testen en Valideren van Alle Componenten en Interfaces
- [ ] **SD-kaart Testen**
  - [ ] Test lees- en schrijffuncties.
- [ ] **Nextion Display Testen**
  - [ ] Test de communicatie en feedback (kleur) voor de "recorder" knop.
- [ ] **Voorversterker Status Testen**
  - [ ] Test de "out of range" status en logging.
- [ ] **GPS Logging Testen**
  - [ ] Test de logging van NMEA strings.
- [ ] **LED Aansturing Testen**
  - [ ] Test de aansturing van de LEDs via de PCA965.
- [ ] **ADC Ingangen Testen**
  - [ ] Test de betrouwbaarheid en nauwkeurigheid van de 7 ADC ingangen.
- [ ] **PWM Output Testen**
  - [ ] Test de generering van tonen via de pieper voor verschillende frequenties tussen 440 Hz en 2.2 kHz.

Met deze checklist kun je stap voor stap de voortgang van je STM32 project bijhouden en ervoor zorgen dat je niets vergeet tijdens de implementatie en het testen van de verschillende onderdelen.