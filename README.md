![Redbox banner](https://raw.githubusercontent.com/ThatRedBox/.github/refs/heads/main/brand/Redbox_banner.png)

Redbox demo project lorem ipsum dolores si amet ...

## Wiring the sensors and actuators

### Red[Box] two: Dusk&Motion Switch
| Port | Module | Comment |
|------|--------|---------|
| I2C 1 | Light sensor | |
| I2C 2 | Display ||
| A2    | Potentiometer ||
| D1    | Relay         ||
| D2    | LED           | Motion indicator |
| D3    | Motion Sensor (PIR)|
| D4    | Buzzer | Alarm |
| D5    | Switch ||

## Installing the flows
For each Redbox Device, install its respective flows

1. Open [Redbox_flows.json](Redbox-one/Redbox_flows.json.json) file here on GitHub, and click the `Copy raw file` button.
2. Open the web editor on the box (usually http://[ip address]?view=editor).
3. In the top-right menu, select `≡ → Import → Clipboard`.
4. Paste the copied content into the dialog and click `Import`.
5. Click `Deploy` to activate the flow. Check the Debug sidebar or your configured outputs to verify everything is running.
6. Open the `Dashboard` at http://[ip address]?view=dashboard

## License & Collaboration

**Copyright© 2026 Sanne 'SpuQ' Santens**. Redbox is licensed under the
**[MIT License](LICENSE.txt)**. Trademark rules and guidlines apply.