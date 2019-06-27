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

## Generator Module
Configures multiples **Oscilators** to generate signals based on their parameters, including LFO's assigned to parameters.

**Input**: User configuration for the oscilators

**Output**: A template for sample generation

## Sampler
Creates wave **samples** from the signals described by the **Generator** module.

**Input**: Midi Note events; Generator configuration

**Output** Digital **samples** for each **oscilator** in the generator

## Mixer
**Input**: Multiple samples

**Output**: The **master** sample, that is, a single sample that is the sum of the input samples

## Processor

**Input**: a single signal sample

**Output**: a signal sample, modified by the user-defined signal processing chain.
## Master
