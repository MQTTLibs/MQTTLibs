# MQTTLibs

Practical MQTT libraries, development tools and reproducible examples.

Build a local experiment, inspect your topic design, then generate predictable
telemetry to exercise your application.

| Start here | What it provides |
| --- | --- |
| [MQTT Local Lab](https://github.com/MQTTLibs/mqtt-local-lab) | Loopback Mosquitto broker, Docker Compose and a publish/subscribe smoke test |
| [MQTT Topic Tools](https://github.com/MQTTLibs/mqtt-topic-tools) | Offline topic validation and wildcard matching with a dependency-free Python CLI |
| [MQTT Telemetry Simulator](https://github.com/MQTTLibs/mqtt-telemetry-simulator) | Seeded virtual sensors, JSONL dry runs and optional Paho publishing |
| [MQTT Resources](https://github.com/MQTTLibs/mqtt-resources) | Primary documentation, library choices and hands-on learning exercises |

## Library collection

This account also contains copies of Paho C, Paho C++ and JsonCpp. Their original
authors and license notices remain authoritative. Check each repository's history
and upstream release before choosing a version for an application. These copies
are not official Eclipse or JsonCpp releases.

- [Paho C](https://github.com/MQTTLibs/paho.mqtt.c) — upstream: [Eclipse Paho](https://github.com/eclipse-paho/paho.mqtt.c)
- [Paho C++](https://github.com/MQTTLibs/paho.mqtt.cpp) — upstream: [Eclipse Paho](https://github.com/eclipse-paho/paho.mqtt.cpp)
- [JsonCpp](https://github.com/MQTTLibs/jsoncpp) — upstream: [open-source-parsers](https://github.com/open-source-parsers/jsoncpp)

## Client forks

| Environment | MQTTLibs fork | Original project |
| --- | --- | --- |
| Python | [paho.mqtt.python](https://github.com/MQTTLibs/paho.mqtt.python) | [Eclipse Paho](https://github.com/eclipse-paho/paho.mqtt.python) |
| Node.js / browser | [MQTT.js](https://github.com/MQTTLibs/MQTT.js) | [mqttjs](https://github.com/mqttjs/MQTT.js) |
| Arduino | [pubsubclient](https://github.com/MQTTLibs/pubsubclient) | [knolleary](https://github.com/knolleary/pubsubclient) |

These are GitHub forks for exploring the client ecosystem. Follow the original
projects for official releases and upstream support.

## Contribute

Bug reports with reproducible commands, topic edge cases and small examples are
welcome. Open an issue in the repository that owns the behavior. For an upstream
library bug, prefer the original project's contribution process.

## Türkçe

MQTT geliştirmeyi kolaylaştıran kütüphaneler, küçük araçlar ve tekrar çalıştırılabilir
örnekler. Yerel broker laboratuvarıyla başlayabilir, topic filtrelerinizi
doğrulayabilir ve sanal sensörlerden örnek veri üretebilirsiniz.
