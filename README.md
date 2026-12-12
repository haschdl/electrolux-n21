# Electrolux Assistent N21

Reverse-engineering the motor speed control PCB and investigating erratic motor speed. The project separates physical measurements, semiconductor behavioral models and simulation experiments.

## Start here

1. Install ngspice and BetterSPICE Desktop; connect Claude Code to its MCP server.
2. Read [CLAUDE.md](CLAUDE.md) and [validation plan](MODEL_VALIDATION.md).
3. Run `python3 scripts/simulate.py` from the repository root.
4. Validate the TDA1085C against its [manufacturer datasheet](https://www.onsemi.com/download/data-sheet/pdf/tda1085c-d.pdf) before reconstructing the N21 circuit.

The initial model is experimental, not a validated semiconductor or safety model. All simulation voltages are synthetic; never connect test instruments to an energized mains PCB based on these simulations. Disconnect power and verify capacitors are discharged before physical measurements.

## Layout

- `models/`: reusable IC models
- `tests/`: standalone simulation fixtures
- `circuits/`: N21 and reference schematics
- `measurements/`: physical evidence and connectivity
- `scripts/`: repeatable simulation runner
- `results/`: local simulation artifacts
- `datasheets/`: source references
