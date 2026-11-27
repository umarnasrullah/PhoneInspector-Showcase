<h1 align="center">📱 PhoneInspector</h1>
<p align="center"><b>A Windows desktop tool that inspects Android phones over ADB and grades their condition for resale</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"/>
  <img src="https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 8"/>
  <img src="https://img.shields.io/badge/WPF-0078D4?style=flat-square&logo=windows&logoColor=white" alt="WPF"/>
  <img src="https://img.shields.io/badge/MVVM-CommunityToolkit-6E40C9?style=flat-square" alt="MVVM"/>
  <img src="https://img.shields.io/badge/EF_Core-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="EF Core"/>
  <img src="https://img.shields.io/badge/Android-ADB-3DDC84?style=flat-square&logo=android&logoColor=white" alt="ADB"/>
</p>

> 🔒 **Source code is private.** This repository is a public overview of the project.
> 🚧 **Status: in active development.**

---

## 💡 The idea

Buying a used phone is risky: battery health, hidden faults and a fair price are hard to judge.
PhoneInspector connects to an Android phone over USB, reads its hardware and health data through **ADB**,
runs a set of diagnostic tests, saves an inspection record, and (planned) suggests a fair price and prints a report.
It's built to pair with [Dastiphone](https://github.com/umarnasrullah/DastiPhone-Showcase), my phone marketplace.

## 🏗️ Architecture: clean, layered .NET solution

```text
PhoneInspector.slnx
├── src/
│   ├── PhoneInspector.Desktop       WPF UI (MVVM with CommunityToolkit.Mvvm)
│   ├── PhoneInspector.Core          Domain models: ConnectedDevice, DiagnosticResult
│   ├── PhoneInspector.Adb           AdbService: device discovery & shell commands
│   ├── PhoneInspector.Diagnostics   DiagnosticEngine + pluggable IDiagnosticTest (e.g. BatteryHealthTest)
│   ├── PhoneInspector.Data          EF Core + SQLite: AppDbContext, InspectionRecord
│   ├── PhoneInspector.Pricing       Resale price estimation (planned)
│   └── PhoneInspector.Reporting     Inspection reports (planned)
└── tests/
    └── PhoneInspector.Tests         Unit tests
```

**Design highlights**
- **Separation of concerns:** UI, device access, diagnostics, data and pricing are separate projects
- **Extensible diagnostics:** each check implements `IDiagnosticTest`, and the `DiagnosticEngine` runs them all and collects `DiagnosticResult`s
- **MVVM:** view models with observable properties and relay commands, with no logic in code-behind
- **Local persistence:** every inspection is saved to SQLite through Entity Framework Core

## 🗺️ Roadmap

- [x] Solution structure & domain models
- [x] ADB device detection
- [x] Diagnostic engine + battery health test
- [x] Inspection history with EF Core / SQLite
- [ ] More tests (screen, sensors, storage, IMEI / PTA check)
- [ ] Price estimation engine
- [ ] PDF inspection report

## 👤 Author

**M. Umar Nasrullah**, Full-Stack & AI Engineer
[GitHub](https://github.com/umarnasrullah) · [LinkedIn](https://www.linkedin.com/in/muhammad-umar-nasrullah-657418264) · umarnasrullah870@gmail.com

---

© 2026 M. Umar Nasrullah. All rights reserved. See [LICENSE](LICENSE).
