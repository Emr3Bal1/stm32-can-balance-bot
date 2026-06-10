# STM32 CAN Balance Bot

STM32 tabanlı, CANBus haberleşme destekli, modüler iki tekerlekli robot platformu.

Projenin ilk aşamasında amaç; mekanik olarak desteklenen, tank benzeri iki tekerlekli bir mobil platform geliştirmektir. İlerleyen aşamalarda IMU entegrasyonu, Kalman filtreleme, denge kontrol algoritması, ESP32 tabanlı kablosuz arayüz ve CANBus üzerinden motor/sürücü haberleşmesi eklenecektir.

## Project Goals

- STM32 tabanlı ana kontrolcü mimarisi oluşturmak
- İki tekerlekli kompakt robot gövdesi tasarlamak
- Motor sürme ve temel hareket kontrolünü gerçekleştirmek
- CANBus haberleşme altyapısını kurmak
- IMU sensör verilerini okumak
- Kalman veya tamamlayıcı filtre ile açı kestirimi yapmak
- Denge kontrol algoritması geliştirmek
- ESP32 ile kablosuz izleme/kontrol arayüzü eklemek
- Projeyi modüler iş paketleri halinde dokümante etmek

## Initial Project Scope

İlk fazda robotun kendi kendine dengede durması zorunlu değildir. Öncelik; elektronik, mekanik ve yazılım mimarisinin kurulmasıdır.

İlk prototip aşağıdaki özelliklere sahip olacaktır:

- STM32 ana kontrolcü
- 2 adet DC/step motor veya sürücü kontrollü motor
- Temel güç dağıtımı
- Manuel hareket kontrolü
- CANBus haberleşme hazırlığı
- IMU için donanımsal arayüz
- Mekanik destekli iki tekerlekli gövde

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
                       +---- UART/SPI/I2C
                       |
                       +---- [ESP32 Interface - Optional]
