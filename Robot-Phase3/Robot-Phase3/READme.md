# Elegoo V4 Robot — Phase 3

CSCI 4490U | Alex Kurmiah and Richard Wu

This project extends the Phase 2 Arduino generator with model-driven controller behaviour. The IML model defines the robot structure, protocols, ports, controller state machines and two instance models. Arduino sketches are generated from this model, not maintained by hand.

## Requirements

- Python 3.9 or newer (standard library only)
- Arduino IDE with Arduino AVR Boards and the FastLED library
- Elegoo V4 robot / Arduino Uno for hardware testing
- [IML Modeling Tool](https://prof-rapos.github.io/iml/) for inspecting or editing the model

## Generate both sketches

Open a terminal in the folder containing `generate.py` and run:

```bash
python generate.py Robot-Phase3-Parts-A-B.iml.json sketches
```

The command regenerates both files:

- `sketches/ScenarioE_ObstacleTurn/ScenarioE_ObstacleTurn.ino`
- `sketches/ScenarioF_BlackFloorTurn/ScenarioF_BlackFloorTurn.ino`

Change the model or generator, not the generated sketches, when making corrections.

## Project files

| File | Purpose |
|---|---|
| `Robot-Phase3-Parts-A-B.iml.json` | Meta-model, protocols, ports, behaviours and both instance models |
| `model_reader.py` | Resolves model IDs, inherited attributes and ports, links and hardware bindings |
| `generate.py` | Generates hardware templates, setup and loop, and writes Arduino sketches |
| `behaviour.py` | Translates state machines, guards, actions, events, timing and logging into C++ |
| `sketches/` | Generated Arduino sketches |
| `Phase3_ModelingReport.pdf` | Full report exported from IML |
| `Phase3_DesignChoices.pdf` | Language and generator design decisions and well-formedness rules |

## Scenarios

| Setting | E: ObstacleTurn | F: BlackFloorTurn |
|---|---|---|
| Robot | TurnBot | TapeBot |
| Cruise / turn speed | 130 / 100 | 110 / 90 |
| Sensor | Distance, 50 ms | Line tracker, 20 ms |
| Turn trigger | 0 < distance <= 15 cm | Raw centre reading > 750 |
| Turn direction | Right | Left |
| Turn duration | 90 × 8 = 720 ms | 90 × 8 = 720 ms |

Both start Idle with stopped motors and red LEDs. A button press starts Driving (green LEDs); another press while Driving returns to Idle. Turning uses yellow LEDs and returns to Driving after the turn timer. Scenario E also returns to Idle after five seconds of uninterrupted Driving, logging `time up`. Scenario F turns again if the centre reading remains above the threshold. The button is on pin 2 and polled every 20 ms.

## Compile and run

1. Install FastLED through Arduino IDE Library Manager.
2. Open either generated `.ino` file and select **Arduino Uno**.
3. Click Verify to compile. Repeat for the other sketch.
4. Connect the robot, select its serial port and upload the chosen sketch.
5. Test with wheels lifted first, then use a clear floor area for the demonstration. Ensure motor battery power is available.
6. Open Serial Monitor at **9600 baud**. Press the button and present an obstacle within 15 cm (E), or black tape under the centre sensor (F). Confirm black tape reads above the threshold and the normal floor below it before recording; change the model and regenerate if necessary.

Example expected Scenario E output (not a hardware test record):

```text
STATE Controller1 init -> Idle
STATE Controller1 Idle -> Driving
STATE Controller1 Driving -> Turning
LOG Controller1: turning right
STATE Controller1 Turning -> Driving
LOG Controller1: time up
STATE Controller1 Driving -> Idle
```

## Validation

Both instance models and the meta-model show Valid Conformance in IML. Both generated sketches compiled successfully on Arduino Uno without manual edits:

| Sketch | Program storage | Global memory |
|---|---:|---:|
| Scenario E | 8,124 bytes | 324 bytes |
| Scenario F | 7,072 bytes | 324 bytes |

To check model-driven generation, use a temporary copy of the IML file, change a controller attribute, transition target or entry action, then regenerate and inspect the resulting C++. Insert an unsupported action such as `unsupportedFunction();` to check that the generator rejects it. Restore the original model before submission. Hardware operation and video must be verified separately.

## Design constraints

Every state must be reachable from the initial state. Guards on transitions from the same state with the same trigger must be mutually exclusive. These are manual model well-formedness rules. The generated controller checks guards in file order, uses a single replaceable timer and direct sensor event calls, and does not use `delay()` in its loop. The ultrasonic read uses a bounded `pulseIn()` call and microsecond trigger pulses.
