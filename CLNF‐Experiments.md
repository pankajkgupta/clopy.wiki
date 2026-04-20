# CLNF Experiments

Closed-loop neural feedback (CLNF) experiments use widefield cortical calcium imaging signals to provide real-time feedback and rewards to mice.

## Overview

CLNF monitors fluorescence signals from defined Regions of Interest (ROIs) in the brain and delivers rewards when signal levels exceed a threshold. Audio feedback (tonal frequency) provides continuous information about signal intensity.

## Two separate ROI Configurations

### Single ROI (`cla_reward_punish_1roi.py`)

- Monitors one brain region
- Reward triggered when ROI's DFF (ΔF/F) exceeds threshold
- Simple setup for targeted neural feedback

### Dual ROI (`cla_reward_punish_2roi.py`)

- Monitors two brain regions simultaneously
- Supports arithmetic operations: `ROI1+ROI2`, `ROI1-ROI2`, or `ROI1/ROI2` etc.
- Enables comparison between brain regions (e.g., left vs right hemisphere)

## Running CLNF Experiments

### Basic Command

```bash
# Single ROI
python brain/cla_reward_punish_1roi.py

# Dual ROI
python brain/cla_reward_punish_2roi.py
```

### Startup Process

1. **Enter Mouse ID**: Prompted at startup
2. **Preview Window**: Verify camera feed, ROI placement, and settings
3. **Press Esc**: Start the experimental session
4. **Press Esc during session**: Stop and save data or let the experiment run its course before it stops.

## Key Parameters (config.ini)

### Camera Settings
| Parameter | Description | Example |
|-----------|-------------|---------|
| `vid_source` | Source of video stream | `PiCameraStream` |
| `resolution` | Image resolution | `256, 256` |
| `framerate` | Frames per second | `15` |
| `iso` | Camera ISO | `800` |
| `sensor_mode` | PiCamera sensor mode | `7` |

### ROI Configuration
| Parameter | Description | Example |
|-----------|-------------|---------|
| `ppmm` | Pixels per millimeter | `25.6` |
| `bregma` | Bregma landmark position (in pixels) | `135, 128` |
| `seeds_mm` | Seed locations (ML, AP) in mm, relative to bregma | `{"ALM": {"ML": 1.5, "AP": 2.5}, ...}` |
| `roi` | ROI name (single ROI) | `ALM_L` |
| `roi_operation` | ROI math (dual ROI) | `BC_L-BC_R` |
| `roi_size` | ROI size in mm | `0.3, 0.3` |

### Timing Parameters
| Parameter | Description | Default |
|-----------|-------------|---------|
| `total_trials` | Number of trials per session | `60` |
| `max_trial_dur` | Maximum trial duration (sec) | `30` |
| `initial_rest_dur` | Initial rest period (sec) | `30` |
| `success_rest_dur` | Rest after success (sec) | `5` |
| `fail_rest_dur` | Rest after failure (sec) | `10` |

### Reward & Feedback
| Parameter | Description | Default |
|-----------|-------------|---------|
| `reward_threshold` | DFF threshold for reward | `0.1` |
| `adaptive_threshold` | Auto-adjust threshold (0/1) | `0` |
| `audio` | Enable audio feedback (0-1) | `1` |
| `n_tones` | Number of tone frequencies | `18` |
| `audio_delay` | Delay before audio (frames) | `0` |
| `reward_delay` | Delay before reward (frames) | `1` |

## Session Types

In `cla_reward_punish_2roi.py`, you can configure different session types:

```python
# In the script
sessionType = clh.SessionType.normal_audio_normal_reward  # Standard
sessionType = clh.SessionType.no_audio_random_reward      # No audio, random rewards
```

### Available Session Types

| Type | Audio | Reward Condition |
|------|-------|------------------|
| `normal_audio_normal_reward` | Yes | DFF > threshold |
| `no_audio_random_reward` | No | Random (0.2% chance) |

## Adaptive Threshold

When `adaptive_threshold = 1`, the system automatically adjusts the reward threshold every 30 seconds:

- **More than 1 reward/epoch**: Increase threshold by 0.002
- **No rewards in epoch**: Decrease threshold by 0.002

This helps maintain motivation by balancing task difficulty.

## Data Output

### Files Generated

```
data_root/mouse_id/YYYYMMDDHHMMSS/
├── S1/
│   ├── config.ini          # Session configuration
│   ├── image_stream.hdf5   # Raw image data
│   └── VideoTimestamp.txt  # Trial log
└── ...
```

### Log File Format (VideoTimestamp.txt)

```
frame	time	ROIname_dff	freq	rew_threshold	reward	trial	audio	lick
```

## Hardware Setup

### Required Components

1. **Raspberry Pi 4B+** or newer with Raspberry Pi Camera
2. **MPR121 Touch Sensor** - lick detection
3. **LEDs**:
   - GPIO 17: Behavior indicator
   - GPIO 27: Reward indicator
   - GPIO 12: Fail trial indicator
   - GPIO 21: Light TTL
4. **Speaker** - audio feedback via audiostream

### Wiring Diagram

```
MPR121     → I2C (SCL, SDA)
LEDs       → GPIO pins (17, 27, 12, 21)
Camera     → CSI port
Speaker    → Audio jack
```

## Tips for Success

1. **Calibrate ROI size** - Ensure ROI covers the fiber photometry field
2. **Set appropriate threshold** - Start with lower threshold, increase as learning occurs
3. **Monitor rest periods** - Adjust `success_rest_dur` and `fail_rest_dur` based on behavior
4. **Use adaptive threshold** - Helps maintain ~50% success rate

## See Also

- [Configuration Guide](Configuration) - Full parameter reference
- [Troubleshooting](Troubleshooting) - Common issues
- [Data Analysis](Data-Analysis) - Analyzing results