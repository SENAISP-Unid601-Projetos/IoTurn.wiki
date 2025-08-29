
Esta página centraliza os links para tutoriais de hardware, guias de comunicação e a documentação interna da arquitetura do nosso projeto.

---

### Hardware e Sensores

* **[Sensor de Velocidade/RPM (LM393)](https://www.arduinoecia.com.br/sensor-de-velocidade-lm393-arduino/?srsltid=AfmBOooYO3g4yPUaBUeAHc0XZxfAJAvJ_0aAkRa6o2Ddn49m4jkfZeUC)**
    * Tutorial e especificação do sensor de velocidade com comparador LM393, utilizado para a medição de RPM do motor.

* **[Sensor de Temperatura (DS18B20) com ESP32](https://randomnerdtutorials.com/esp32-ds18b20-temperature-arduino-ide/)**
    * Guia completo do Random Nerd Tutorials para integração do sensor de temperatura digital DS18B20 com o ESP32.

### Comunicação

* **[Comunicação LoRa (RFM95) com ESP32](https://randomnerdtutorials.com/esp32-lora-rfm95-transceiver-arduino-ide/)**
    * Guia para configurar a comunicação ponto a ponto entre dois ESP32 usando módulos LoRa RFM95, fundamental para o nosso modo de "Telemetria Longo Alcance".

### Arquitetura e Documentação Interna

* **[Documentação: MQTT Service e Converter](https.chatgpt.com/canvas/shared/67f580f7abb881918e5114cf8dfa238f)**
    * Documento interno que detalha a arquitetura do nosso serviço de backend responsável por receber os dados via MQTT e decodificar os payloads dos sensores.

* **[Documentação: Estrutura de Pastas do Projeto](https.chatgpt.com/canvas/shared/67f6ad5b97f08191bf0ea0eae47409ec)**
    * Definição da organização de pastas e arquivos para o firmware, backend e frontend, garantindo a consistência e organização do código.

### Gerenciadores de Placas para Arduino IDE

* **https://www.espressif.com/en/products/socs/esp32(https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json)**
    * URL oficial da Espressif para adicionar o suporte às placas ESP32 na Arduino IDE.

* **https://heltec.org/wifi_kit_install/(https://resource.heltec.cn/download/package_heltec_esp32_index.json)**
    * URL da Heltec para adicionar o suporte às suas placas ESP32, incluindo as que possuem LoRa e display OLED integrados.