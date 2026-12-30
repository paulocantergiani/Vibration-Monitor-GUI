# Vibration Monitor GUI (STM32MP1 + SW-420)

PyQt5 desktop application that receives vibration samples over **UDP** from the [Vibration-Monitor-STM32](https://github.com/paulocantergiani/Vibration-Monitor-STM32) firmware and displays real-time charts, statistics, and alerts.

![System architecture](architecture_diagram.png)

## Project layout

```
Vibration-Monitor-GUI/
├── gui_server.py              # UDP server and data parsing
├── vibration_monitor_gui.py   # PyQt5 UI
├── report_exporter.py         # PDF / XLSX export
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.10+
- Dependencies in `requirements.txt` (PyQt5, matplotlib, openpyxl, reportlab, etc.)

```bash
pip install -r requirements.txt
```

## Run

```bash
python3 vibration_monitor_gui.py
```

The embedded UDP server binds to `192.168.42.10:5000` by default (see `gui_server.py`). Change `DEFAULT_UDP_IP` / `DEFAULT_UDP_PORT` if your network differs.

Expected message format:

```
SENSOR_ID,TIMESTAMP,VALUE,UNIT
```

## UI overview

### Real-time tab

![Main interface](demonstracao_kit_interface.png)

- Large numeric readout and vibration status
- Rolling chart (about 60 seconds) with alert threshold
- Export to CSV, PDF, or XLSX

![Statistics tab](demonstracao_kit_interface_estatisticas.png)

### Settings tab

![Settings](demonstracao_kit_interface_configuracoes.png)

- Configurable alert threshold
- Event log table

### Terminal / UDP test

![UDP demo](demonstracao_kit_terminal.png)

![XLSX export](demonstracao_kit_download_xlxs_interface.png)

## Input validation

The UDP parser silently ignores:

- Non-UTF-8 payloads
- Malformed CSV (wrong field count, empty fields)
- Non-numeric values and **negative** readings
- Unparseable timestamps

## Class structure

![Class diagram](class_diagram.png)

## Academic context

Developed as part of applied embedded-systems coursework at IME, paired with the STM32MP1 firmware repository above.