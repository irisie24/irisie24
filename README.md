<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img src="./assets/header-light.svg" width="100%" alt="Aditi Roy — Electronics & Telecommunications · IoT & Embedded Systems" />
  </picture>
</p>

<p align="center">
  <a href="mailto:aditi.roy.24.08@gmail.com">
    <img src="https://img.shields.io/badge/Email-907ad6?style=for-the-badge&logo=gmail&logoColor=f2e8cf" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/aditi-roy-596496225/">
    <img src="https://img.shields.io/badge/in-LinkedIn-6a994e?style=for-the-badge&labelColor=f2e8cf" alt="LinkedIn" />
  </a>
  <a href="https://irisie24.github.io">
    <img src="https://img.shields.io/badge/Portfolio-a7c957?style=for-the-badge&logo=githubpages&logoColor=1f2419" alt="Portfolio" />
  </a>
  <a href="https://kraftovity.com">
    <img src="https://img.shields.io/badge/Art-Kraftovity-dabfff?style=for-the-badge&labelColor=f2e8cf" alt="Kraftovity" />
  </a>
</p>

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

## About Me

I'm a 4th-year **Electronics & Telecommunication Engineering** undergraduate at **KIIT Deemed University, Bhubaneswar**, working at the intersection of **mission-critical systems, IoT, and embedded firmware**.

I'm passionate about leveraging electronics and low-level embedded software to advance **situational awareness, operational efficiency, and security** for critical applications — from GPS-denied sensor fusion and LoRaWAN transceivers to closed-loop device virtualisation frameworks. Always excited to collaborate on cutting-edge research and real-world hardware-software engineering.

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

## Experience

### Firmware Development Intern · **TreOnz (OPC) Pvt. Ltd.**
![May '26 – Jun '26](https://img.shields.io/badge/May%20%2726%20--%20Jun%20%2726-Kolkata-6a994e?style=flat-square&labelColor=f2e8cf)
![C · Linux · FreeRTOS](https://img.shields.io/badge/Stack-C%20%7C%20Linux%20%7C%20FreeRTOS%20%7C%20EKF-907ad6?style=flat-square&labelColor=f2e8cf)

- Contributed to the design and development of a unified peripheral management framework in **C** for **Linux** and **FreeRTOS**, handling physical and virtual sensors, actuators, and sensor fusion architecture.
- Built and integrated **compass, gyroscope, and pulse** sensor drivers into an **Extended Kalman Filter (EKF)** service for satellite-independent location estimation.

### AI-Powered Analytics, Global Immersion Program · **National University of Singapore (NUS)**
![June '25](https://img.shields.io/badge/Jun%20%2725-Singapore-907ad6?style=flat-square&labelColor=f2e8cf)
![Power BI · Orange · ML](https://img.shields.io/badge/Focus-Power%20BI%20%7C%20EDA%20%7C%20ML%20Modeling-a7c957?style=flat-square&labelColor=f2e8cf)

- Completed an intermediate **AI-Powered Business Analytics** program certified by the **NUS School of Computing Dean** through KIIT's Global Immersion Program.
- Built a predictive insurance cross-selling model (health-to-vehicle insurance): led dataset cleaning, researched French vehicle regulations to contextualize accident and vehicle-age data, and created **Power BI** dashboards and EDA visualizations.
- Drove ML model evaluation in **Orange**, benchmarking Logistic Regression, Random Forest, and Naïve Bayes across **AUC, F1, and MCC** (with Naïve Bayes proving most consistent).

### Firmware Development Intern · **Mindteck Ltd.**
![May '25 – Jun '25](https://img.shields.io/badge/May%20%2725%20--%20Jun%20%2725-Bengaluru-6a994e?style=flat-square&labelColor=f2e8cf)
![STM32 · LoRaWAN · TTN](https://img.shields.io/badge/Stack-STM32%20WL55JC1%20%7C%20LoRaWAN%20%7C%20TTN-dabfff?style=flat-square&labelColor=f2e8cf)

- Worked with the Electronic Design Services team under a Senior Architect on the **LoRaWAN** protocol stack (PHY/MAC layers, device classes, regional parameters) and industrial testing workflows for **Enless Wireless** transceivers.
- Wrote communication code in **C**, resolved build and hardware connectivity issues, and flashed and validated **6 firmware projects from scratch** on the **STM32 Nucleo WL55JC1** board.
- Validated end-to-end cloud IoT telemetry via **The Things Network (TTN)**, including device registration and payload monitoring.

### Embedded Systems Development Intern · **EduSkills Foundation** *(AICTE NEAT Cell · Microchip Technology)*
![Oct '24 – Dec '24](https://img.shields.io/badge/Oct%20%2724%20--%20Dec%20%2724-Virtual-907ad6?style=flat-square&labelColor=f2e8cf)
![Embedded C · BLE · Azure IoT](https://img.shields.io/badge/Stack-Embedded%20C%20%7C%20Azure%20IoT%20%7C%20BLE-a7c957?style=flat-square&labelColor=f2e8cf)

- Completed a 10-week virtual internship covering the full embedded stack — from C fundamentals and callbacks to advanced embedded C on small microcontrollers.
- Explored **Azure IoT** sensor nodes, **BLE** from scratch to deployment, and microcontroller motor control.

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Sensor Simulation &amp; Digital Virtualisation Framework</h3>
      <p>
        <img src="https://img.shields.io/badge/Jul%20%2726%20--%20Nov%20%2726-6a994e?style=flat-square" alt="Jul 26 - Nov 26" />
        <img src="https://img.shields.io/badge/C%2B%2B%20%7C%20Qt6%20QML%20%7C%20MQTT-907ad6?style=flat-square" alt="C++, Qt6 QML, MQTT" />
      </p>
      <ul>
        <li>Engineered a Linux/WSL-based <strong>C++</strong> edge runtime communicating through a custom-built <strong>MQTT</strong> client class.</li>
        <li>Built an interactive <strong>Qt6 QML</strong> UI for defining virtual device parameters, physical behaviors, and simulated sensor signals.</li>
        <li>Implemented dual-mode telemetry: real-time <strong>QtGraph</strong> waveform rendering alongside CSV dataset generation for Deep Learning pipelines.</li>
        <li>Integrated a closed-loop rule engine intercepting live MQTT streams to dispatch tagged hardware actuation commands (e.g., <code>"75 OUT to PWM pin 10"</code>).</li>
      </ul>
      <p>
        <a href="https://github.com/irisie24/DeviceVirtual">
          <img src="https://img.shields.io/badge/Repo-DeviceVirtual-6a994e?style=flat-square&labelColor=f2e8cf" alt="DeviceVirtual Repo" />
        </a>
        <a href="https://github.com/irisie24/DeviceVirtualUI">
          <img src="https://img.shields.io/badge/UI-DeviceVirtualUI-907ad6?style=flat-square&labelColor=f2e8cf" alt="DeviceVirtualUI Repo" />
        </a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>Autonomous Industrial Rover with Intelligent Predictive Routing</h3>
      <p>
        <img src="https://img.shields.io/badge/Nov%20%2725%20--%20Mar%20%2726-907ad6?style=flat-square" alt="Nov 25 - Mar 26" />
        <img src="https://img.shields.io/badge/ATMEGA328P%20%7C%20Qt%20C%2B%2B%20%7C%20PWM-a7c957?style=flat-square" alt="ATMEGA328P, Qt C++, PWM" />
      </p>
      <ul>
        <li>Led schematic and circuit design (<strong>ATMEGA328P</strong>) with independent power rails, level-shifted logic protection, and a calculated <strong>12V</strong> power budget.</li>
        <li>Wrote firmware from scratch for <strong>MQ-2</strong> gas and <strong>HC-SR04</strong> ultrasonic sensing with real-time obstacle-responsive <strong>PWM</strong> motor control.</li>
        <li>Solely engineered the IoT gateway: level-shifted <strong>HC-05 Bluetooth</strong> relayed via a custom <strong>Qt C++ Android app</strong> to <strong>ThingSpeak</strong>.</li>
        <li>Owned final integration — motor/PWM verification, power wiring, and mechanical assembly.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Wearable AQI Tracker</h3>
      <p>
        <img src="https://img.shields.io/badge/Nov%20%2725%20--%20Feb%20%2726-a7c957?style=flat-square" alt="Nov 25 - Feb 26" />
        <img src="https://img.shields.io/badge/STM32%20F303RE%20%7C%20ADC%20%7C%20PPG-6a994e?style=flat-square" alt="STM32 F303RE, ADC, PPG" />
      </p>
      <ul>
        <li>Solo-designed and coded a wearable health monitoring band on <strong>STM32 Nucleo F303RE</strong> interfacing <strong>MQ-02</strong> gas and <strong>REES52</strong> pulse sensors via <strong>ADC</strong>.</li>
        <li>Implemented <strong>16x oversampling</strong> noise reduction and <strong>EPA-standard PPM-to-AQI</strong> conversion.</li>
        <li>Built a dynamic-threshold PPG beat-detection algorithm for BPM extraction, running the full pipeline at <strong>20 Hz</strong> with real-time LED alerts.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Automated Indoor Plant Monitoring &amp; Watering System</h3>
      <p>
        <img src="https://img.shields.io/badge/Oct%20%2724%20--%20Nov%20%2724-dabfff?style=flat-square" alt="Oct 24 - Nov 24" />
        <img src="https://img.shields.io/badge/ESP%20%7C%20Tasmota%20%7C%20ThingSpeak-907ad6?style=flat-square" alt="ESP, Tasmota, ThingSpeak" />
      </p>
      <ul>
        <li>Built a smart home-farming prototype integrating soil moisture and <strong>DHT11</strong> (temperature, humidity, dew point) sensors via <strong>ESP / Tasmota</strong>.</li>
        <li>Created a custom reverse-scale moisture calibration for intuitive readings and explored <strong>NodeMCU</strong> and <strong>LilyGo-T</strong> for on-device display.</li>
        <li>Routed sensor telemetry to <strong>ThingSpeak</strong> for remote monitoring, designed to stay extensible for <strong>ThingsBoard</strong>.</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

## Technical Skills

| Category | Stack & Technologies |
| :--- | :--- |
| **Languages** | ![C](https://img.shields.io/badge/C-6a994e?style=for-the-badge&logo=c&logoColor=f2e8cf) ![C++](https://img.shields.io/badge/C%2B%2B-6a994e?style=for-the-badge&logo=cplusplus&logoColor=f2e8cf) ![Python](https://img.shields.io/badge/Python-6a994e?style=for-the-badge&logo=python&logoColor=f2e8cf) |
| **Hardware & MCUs** | ![STM32](https://img.shields.io/badge/STM32-907ad6?style=for-the-badge&logo=stmicroelectronics&logoColor=f2e8cf) ![ESP32](https://img.shields.io/badge/ESP32-907ad6?style=for-the-badge&logo=espressif&logoColor=f2e8cf) ![ATMega328](https://img.shields.io/badge/ATMega328%20(Arduino%20UNO)-907ad6?style=for-the-badge&logo=arduino&logoColor=f2e8cf) ![PIC16](https://img.shields.io/badge/PIC16-907ad6?style=for-the-badge) ![8051 MCU](https://img.shields.io/badge/8051%20Microcontroller-907ad6?style=for-the-badge) |
| **Embedded & Protocols** | ![FreeRTOS](https://img.shields.io/badge/FreeRTOS-a7c957?style=for-the-badge) ![MQTT](https://img.shields.io/badge/MQTT-a7c957?style=for-the-badge) ![LoRaWAN](https://img.shields.io/badge/LoRaWAN-a7c957?style=for-the-badge) ![BLE](https://img.shields.io/badge/BLE-a7c957?style=for-the-badge&logo=bluetooth&logoColor=1f2419) ![Qt6/QML](https://img.shields.io/badge/Qt6%20%2F%20QML-a7c957?style=for-the-badge&logo=qt&logoColor=1f2419) ![EKF / Sensor Fusion](https://img.shields.io/badge/EKF%20%2F%20Sensor%20Fusion-a7c957?style=for-the-badge) ![PWM](https://img.shields.io/badge/PWM-a7c957?style=for-the-badge) ![ADC](https://img.shields.io/badge/ADC-a7c957?style=for-the-badge) |
| **Tools & IDEs** | ![Linux](https://img.shields.io/badge/Linux-dabfff?style=for-the-badge&logo=linux&logoColor=2e2445) ![Git](https://img.shields.io/badge/Git-dabfff?style=for-the-badge&logo=git&logoColor=2e2445) ![VS Code](https://img.shields.io/badge/Visual%20Studio%20Code-dabfff?style=for-the-badge) ![STM32Cube](https://img.shields.io/badge/STM32Cube-dabfff?style=for-the-badge) ![MPLAB X IDE](https://img.shields.io/badge/MPLAB%20X%20IDE-dabfff?style=for-the-badge) ![Platform.io](https://img.shields.io/badge/Platform.io-dabfff?style=for-the-badge&logo=platformio&logoColor=2e2445) ![Power BI](https://img.shields.io/badge/Power%20BI-dabfff?style=for-the-badge) |

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

## Education

| Qualification | Institution | Timeline & Score |
| :--- | :--- | :--- |
| **B.Tech — Electronics & Telecommunication** | School of Electronics Engineering, KIIT Deemed University, Bhubaneswar | `2023 – 2027` · 8th Sem · **6.8 CGPA** |
| **Senior Secondary (Class XII, CBSE)** | Kendriya Vidyalaya, Salt Lake No.1, Kolkata | `2023` · **75%** |
| **Secondary (Class X, CBSE)** | Kendriya Vidyalaya, Salt Lake No.1, Kolkata | `2021` · **93%** |

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

## Beyond Engineering

| | |
| :--- | :--- |
| **Digital Illustrator** | Creating visual art & illustrations at [Kraftovity](https://kraftovity.com) |
| **MUN Delegate** | Participated as a delegate in **KIITMUN** (2023–2025) |
| **Languages** | English · Hindi · Bengali |
| **Location** | Kolkata, India |

<p align="center">
  <img src="./assets/divider.svg" width="100%" alt="" />
</p>

## GitHub Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=irisie24&show_icons=true&bg_color=191822&title_color=a7c957&icon_color=dabfff&text_color=f2e8cf&border_color=6a994e&ring_color=dabfff&border_radius=12" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=irisie24&show_icons=true&bg_color=f2e8cf&title_color=6a994e&icon_color=907ad6&text_color=2b2d26&border_color=a7c957&ring_color=907ad6&border_radius=12" />
    <img src="https://github-readme-stats.vercel.app/api?username=irisie24&show_icons=true&bg_color=f2e8cf&title_color=6a994e&icon_color=907ad6&text_color=2b2d26&border_color=a7c957&ring_color=907ad6&border_radius=12" height="165" alt="irisie24 GitHub Stats" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=irisie24&layout=compact&bg_color=191822&title_color=a7c957&text_color=f2e8cf&border_color=907ad6&border_radius=12" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=irisie24&layout=compact&bg_color=f2e8cf&title_color=6a994e&text_color=2b2d26&border_color=907ad6&border_radius=12" />
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=irisie24&layout=compact&bg_color=f2e8cf&title_color=6a994e&text_color=2b2d26&border_color=907ad6&border_radius=12" height="165" alt="irisie24 Top Languages" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
    <img src="./assets/footer-light.svg" width="100%" alt="Building at the intersection of electronics, embedded firmware and mission-critical IoT" />
  </picture>
</p>
