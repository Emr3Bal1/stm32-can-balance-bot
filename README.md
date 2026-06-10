# STM32 CAN Balance Bot

STM32 tabanlı, CANBus haberleşme destekli, modüler iki tekerlekli robot platformu.

Projenin ilk aşamasında amaç; mekanik olarak desteklenen, iki tekerlekli bir mobil platform geliştirmektir. İlerleyen aşamalarda IMU entegrasyonu, Kalman / tamamlayıcı filtreleme, denge kontrol algoritması, ESP32 tabanlı kablosuz arayüz ve CANBus üzerinden motor / sürücü haberleşmesi eklenecektir.

---

## Project Goals

- STM32 tabanlı ana kontrolcü mimarisi oluşturmak
- İki tekerlekli kompakt robot gövdesi tasarlamak
- Motor sürme ve temel hareket kontrolünü gerçekleştirmek
- CANBus haberleşme altyapısını kurmak
- IMU sensör verilerini okumak
- Kalman veya tamamlayıcı filtre ile açı kestirimi yapmak
- Denge kontrol algoritması geliştirmek
- ESP32 ile kablosuz izleme / kontrol arayüzü eklemek
- Projeyi modüler iş paketleri halinde dokümante etmek

---

## Initial Project Scope

İlk fazda robotun kendi kendine dengede durması zorunlu değildir. Öncelik; elektronik, mekanik ve yazılım mimarisinin kurulmasıdır.

İlk prototip aşağıdaki özelliklere sahip olacaktır:

- STM32 ana kontrolcü
- 2 adet DC / step motor veya sürücü kontrollü motor
- Temel güç dağıtımı
- Manuel hareket kontrolü
- CANBus haberleşme hazırlığı
- IMU için donanımsal arayüz
- Mekanik destekli iki tekerlekli gövde

---

## Planned Architecture

```text
[Battery / Power Input]
          |
          v
[Power Distribution]
          |
          +----> [Motor Drivers] ----> [Left Motor]
          |                            [Right Motor]
          |
          +----> [STM32 Main Controller]
                       |
                       +---- CANBus
                       +---- IMU
                       +---- Encoder Feedback
                       +---- Debug / ST-Link
                       +---- UART / SPI / I2C
                       |
                       +---- [ESP32 Interface - Optional]
```

---

## Main Components

| Component | Purpose | Status |
|----------|---------|--------|
| STM32 MCU | Main controller | Planned |
| ESP32 Mini | Wireless interface / telemetry | Optional |
| IMU | Angle estimation | Planned |
| Motor Driver | Motor control | To be selected |
| Motors | Locomotion | To be selected |
| Battery | Power source | To be selected |
| CAN Transceiver | CANBus physical layer | Planned |
| Chassis | Mechanical structure | Planned |

---

## Work Packages

| WP | Title | Status |
|----|-------|--------|
| WP00 | Project Setup | Not Started |
| WP01 | Mechanical Base Design | Not Started |
| WP02 | STM32 Bring-up | Not Started |
| WP03 | Motor Control | Not Started |
| WP04 | CANBus Communication | Not Started |
| WP05 | IMU Integration | Not Started |
| WP06 | Balance Control | Not Started |
| WP07 | ESP32 Interface | Optional |

---

## Development Roadmap

### Phase 1 - Base Platform

- Repository and documentation setup
- Component selection
- Initial mechanical layout
- STM32 project creation
- GPIO, timer, PWM and debug setup
- Basic motor test

### Phase 2 - Communication and Feedback

- Encoder reading
- CANBus message structure
- Motor driver communication
- Basic telemetry
- PC-side debug / logging

### Phase 3 - Sensor Fusion

- IMU data acquisition
- Sensor calibration
- Complementary filter
- Kalman filter implementation
- Angle estimation test

### Phase 4 - Balance Control

- PID balance controller
- Motor velocity loop
- Safety limits
- Fall detection
- Tuning and test procedure

### Phase 5 - Extended Features

- ESP32 wireless interface
- Web / mobile telemetry page
- Logging
- Draw.io architecture diagrams
- GitHub project board

---

## Documentation

Detailed documentation can be found under the `docs/` directory.

```text
docs/architecture/       System, electronic, mechanical and communication architecture
docs/requirements/       Functional, hardware and software requirements
docs/work_packages/      Work package documents
docs/diagrams/           Draw.io and exported diagrams
docs/notes/              Research notes and design decisions
hardware/                Electronics, mechanical notes and BOM
firmware/                STM32 and ESP32 firmware projects
software/                PC tools and test scripts
tests/                   Motor, communication and sensor tests
```

---

## Current Status

Project setup is in progress.

Next steps:

- Complete initial repository documentation
- Select STM32 development board
- Research motor and driver options
- Define first electronic architecture
- Create initial Draw.io system diagram

---

## License

This project is released under the MIT License unless otherwise specified.
