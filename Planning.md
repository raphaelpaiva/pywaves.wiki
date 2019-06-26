# Core components
## Input Module
This is the main user interface for sound generation and processing.

**Input**: Device Data

**Output**: Midi Messages if the input device is a Midi Device or digital samples otherwise

**Workflow**:
1. Reads Input Devices
2. Transforms the input
3. Process Midi messages

**Input Devices** may be:
* Midi Devices
  - Computer Keyboard
  - Computer Mouse
  - Midi Controllers
* Raw streaming input
  - Instruments
  - Any serial sound device connected to the OS

## Generator
Configures multiples **Oscilators** to generate signals based on their parameters.

**Input**: User configuration for the oscilators

**Output**: A template for sample generation

## Sampler
## Mixer
## Processor
## Master