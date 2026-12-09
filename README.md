# t2xart.github.io — Interactive 3D Engineering Portfolio

Interactive WebGL2 3D showcase and systems architecture portal for **Arya Chova Pratama** (`t2xart`), Informatics Engineering at Universitas Dinamika Bangsa (UNAMA), Kota Jambi, Indonesia.

- **Live Portfolio**: [https://t2xart.github.io](https://t2xart.github.io)
- **Interactive Archify Systems Map**: [diagrams/systems-architecture.html](./diagrams/systems-architecture.html)
- **Architecture & Security Notes**: [docs/ARCHITECTURE_AND_SECURITY.md](./docs/ARCHITECTURE_AND_SECURITY.md)

## Featured Systems

1. **GambutGuard (ESP32 + MQTT)**: Peatland fire and flood early-warning IoT telemetry with an interactive WebGL2 3D node model in the hero viewport and live [Wokwi simulation](https://wokwi.com/projects/478497192506008577).
2. **Chronic-Disease Clinical ML (NHANES + SHAP)**: Five chronic-disease prediction models across 11,933 NHANES 2021–2023 records using cost-sensitive forests and SHAP attributions (*Sistemasi*, Vol. 15 No. 9, 2026).
3. **MoriCut Photobooth**: Dual-city WebGL2 photobooth with 7 visual themes, 384 px Floyd-Steinberg thermal dithering, Web Audio LRC lyrics, Socket.IO rooms, and SQLite WAL storage ([t2xart/moricut-photobooth](https://github.com/t2xart/moricut-photobooth)).
4. **Tanya Arya**: Stickman AI and machine learning explainer lessons ([YouTube @TanyaAryaAI](https://www.youtube.com/@TanyaAryaAI)).

## Repository Structure

```text
├── index.html                           # Main WebGL2 3D portfolio landing page
├── diagrams/systems-architecture.html   # Finalized Archify dark/light interactive systems map
├── docs/ARCHITECTURE_AND_SECURITY.md    # Three-perspective engineering & CSP notes
├── privacy.html / terms.html / credits.html
└── assets/                              # Layout system, icons, shaders, and 3D hardware spec
```

## License

Released under the [MIT License](./LICENSE).
