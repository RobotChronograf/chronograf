# Chronograf (RGC)

Chronograf — the temporal synchronization and time-kernel subsystem for embodied AI and robotic cognition.

This repository contains:

- The **Chronograf Python CLI** (sync & manifest builder)
- The **Robot ChronoGraph Specification (RGC)** files
- The **Time Kernel**, **Time Channels**, and **Time Topology** definitions
- Tooling for **manifest hashing**, **integrity validation**, and **spec regeneration**

---

## 🛠️ Installation

```
pip install chronograf
```

---

## 🚀 Basic Usage

Synchronize and rebuild the Chronograf manifest:

```
chronograf sync --spec-dir spec/00_core/chronograf
```

This updates:

- `chronograf_manifest.rcg`
- Injects fresh SHA256 hashes  
- Refreshes timestamps  
- Performs structural validation

---

## 📂 Repository Structure

```
chronograf/
 ├── src/robotchronograf/        # Python CLI sources
 ├── spec/00_core/chronograf/    # Core RGC spec (kernel, channels, topology)
 ├── README.md
 ├── pyproject.toml
 └── LICENSE
```

---

## 📜 License

**Polyform Noncommercial License 1.0.0**

You may use this software for **noncommercial purposes**.  
Commercial usage requires a separate agreement.

(c) 2025 — Pasquale Ranieri (RobotChronograf)
