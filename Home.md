# CLoPy Wiki

Welcome to the CLoPy (Closed-loop feedback training system) wiki! This documentation covers setup, configuration, and usage for neurofeedback and specified movement feedback experiments in mice.

For more documentation please see the Docs: https://clopy-docs.readthedocs.io/

## Quick Links

- [CLNF Experiments](CLNF-Experiments) - Closed-loop neural feedback using widefield cortical imaging
- [CLMF Experiments](CLMF-Experiments) - Closed-loop movement feedback using DeepLabCut tracking in real time
- [Configuration Guide](Configuration) - All config.ini options explained
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Data Analysis](Data-Analysis) - Analyzing experimental results

## Overview

CLoPy implements two main paradigms:

| Paradigm | Description | Hardware |
|----------|-------------|----------|
| **CLNF** | Closed-loop neural feedback - rewards based on fluorescence signals | Raspberry Pi 4B+ (and newer) |
| **CLMF** | Closed-loop movement feedback - rewards based on pose estimation | Nvidia Jetson Orin |

### CLNF Process Flow

```
Camera → DFF Calculation → ROI Analysis → Threshold Comparison → Reward/Punish
                                                ↓
                                          Audio Feedback (tone frequency maps to signal intensity)
```

### CLMF Process Flow

```
Camera → DeepLabCut Pose → Speed/Distance Calculation → Threshold Comparison → Reward/Punish
                                                            ↓
                                                      Audio Feedback (tone frequency maps to movement speed)
```

## Getting Started

### 1. Choose Your Experiment Type

**For neural feedback (widefield calcium imaging):**
- Single ROI: Use [brain/cla_reward_punish_1roi.py](https://github.com/pankajkgupta/clopy/blob/main/brain/cla_reward_punish_1roi.py)
- Dual ROI: Use [brain/cla_reward_punish_2roi.py](https://github.com/pankajkgupta/clopy/blob/main/brain/cla_reward_punish_2roi.py)

**For movement feedback (DeepLabCut):**
- Use [behavior/cla_dlc_trials_speed.py](https://github.com/pankajkgupta/clopy/blob/main/behavior/cla_dlc_trials_speed.py)

### 2. Install Dependencies

See the [README.md](https://github.com/pankajkgupta/clopy/blob/main/README.md) for detailed installation instructions.

### 3. Configure Your Experiment

Edit `config.ini` with your experimental parameters. See the [Configuration Guide](Configuration) for details.

### 4. Run the Experiment

```bash
# For CLNF (single ROI)
python brain/cla_reward_punish_1roi.py

# For CLNF (dual ROI)
python brain/cla_reward_punish_2roi.py

# For CLMF
python behavior/cla_dlc_trials_speed.py
```

You'll be prompted to enter a `mouse_id`. After this, a preview window will appear where you can verify your setup before pressing <kbd>Esc</kbd> to start the session.

## Hardware Requirements

### CLNF (Raspberry Pi 4B+ or recent)
- Raspberry Pi 4B+
- Raspberry Pi Camera (v1 or v2)
- MPR121 touch sensor (for lick detection)
- LEDs for reward/fail indication
- Audio output (speaker)

### CLMF (Nvidia Jetson Orin, or similar GPU-enabled device)
- Nvidia Jetson Orin (or similar GPU-enabled device)
- Sentech camera
- DeepLabCut-trained model
- Arduino (for TTL signals)
- LEDs for reward/fail indication
- Audio output (speaker)

## Support

For issues and questions, please refer to the [Troubleshooting](Troubleshooting) page or open an issue on GitHub.