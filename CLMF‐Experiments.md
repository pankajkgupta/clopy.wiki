# CLMF Experiments

Closed-loop movement feedback (CLMF) experiments use DeepLabCut pose estimation to provide real-time feedback and rewards based on tracked limb movements.

## Overview

CLMF tracks specific body parts (e.g., paw, forelimb) using DeepLabCut and delivers rewards when:
- The tracked limb moves at sufficient speed, OR
- The tracked limb reaches a target region

Audio feedback (tonal frequency) provides continuous information about movement speed.

## Running CLMF Experiments

### Basic Command

```bash
python behavior/cla_dlc_trials_speed.py
```

### Startup Process

1. **Enter Mouse ID**: When prompted
2. **Preview Window**: Verify camera feed, pose tracking, and ROI placement
3. **Press Esc**: Start the experimental session
4. **Press Esc during session**: Stop and save data or wait for experiment to finish.

## Key Parameters (config.ini)

### DeepLabCut Configuration
| Parameter | Description | Example |
|-----------|-------------|---------|
| `dlc_model_path` | Path to trained DLC model | `/path/to/model/` |
| `control_point` | Body part to track | `fl_l` (forearm left) |
| `joint_history_sec` | History for stability check (sec) | `5` |

### ROI Configuration
| Parameter | Description | Example |
|-----------|-------------|---------|
| `ppmm` | Pixels per millimeter | `3.5` |
| `start_center` | Start ROI center (x,y) | `590, 110` |
| `start_radius_mm` | Start ROI radius (mm) | `4` |
| `target_center` | Target ROI center (x,y) | `590, 80` |
| `target_radius_mm` | Target ROI radius (mm) | `6` |

### Movement Parameters
| Parameter | Description | Default |
|-----------|-------------|---------|
| `speed_threshold` | Speed required for reward (pixels/frame) | `20` |
| `reward_threshold_mm` | Distance threshold (mm) | `5` |
| `adaptive_threshold` | Auto-adjust threshold (0/1) | `0` |

### Timing Parameters
| Parameter | Description | Default |
|-----------|-------------|---------|
| `total_trials` | Number of trials per session | `60` |
| `max_trial_dur` | Maximum trial duration (sec) | `30` |
| `initial_rest_dur` | Initial rest period (sec) | `30` |
| `success_rest_dur` | Rest after success (sec) | `5` |
| `fail_rest_dur` | Rest after failure (sec) | `10` |

### Audio & Reward
| Parameter | Description | Default |
|-----------|-------------|---------|
| `audio` | Enable audio feedback (0-1) | `1` |
| `n_tones` | Number of tone frequencies | `18` |
| `audio_delay` | Delay before audio (frames) | `0` |
| `reward_delay` | Delay before reward (frames) | `1` |

## Trial Structure

### Standard Trial Flow

```
1. Rest Period → Paw must be stable (speed < 1 pixel/frame for joint_history_sec)
2. Trial Start → Audio begins if enabled
3. Movement Tracking → Speed calculated from pose changes
4. Success → Speed > threshold → Reward delivered
5. Failure → Time exceeds max_trial_dur → Buzzer/LED indication
6. Rest Period → Before next trial
```

### Available Trial Start Conditions

The code supports three modes (see lines ~380-420 in `cla_dlc_trials_speed.py`):

1. **Default (Paw Stable)**: Trial starts when tracked paw is stable
2. **Immediate**: Trial starts as soon as rest timer expires (uncomment block)
3. **Start ROI**: Trial starts when paw enters start ROI (uncomment block)

## Session Types

Configure in the script:

```python
# Standard - audio + reward on speed
sessionType = clh.SessionType.normal_audio_normal_reward

# Single audio - constant tone
sessionType = clh.SessionType.single_audio_normal_reward

# Random rewards - no audio
sessionType = clh.SessionType.no_audio_random_reward

# No reward - audio only
sessionType = clh.SessionType.normal_audio_no_reward

# Neither - just tracking
sessionType = clh.SessionType.no_audio_no_reward
```

## Adaptive Threshold

When `adaptive_threshold = 1`, the system adjusts the speed threshold every 30 seconds:

- **More than 1 reward/epoch**: Increase threshold by 2
- **No rewards in epoch**: Decrease threshold by 2 (minimum 2)

## Data Output

### Files Generated

```
data_root/mouse_id/YYYYMMDDHHMMSS/
├── mouse_id_YYYYMMDDHHMMSS.mp4     # Video recording
├── mouse_id_YYYYMMDDHHMMSS.txt     # Trial log with pose data
├── mouse_id_YYYYMMDDHHMMSS_config.ini  # Session config
└── expt_dlclive_summary.csv        # Session summary
```

### Log File Format

```
frame	time	cj_speed	freq	reward	trial	audio	lick	pose_x1	pose_y1	likelihood1	...
```

## Hardware Setup

### Required Components

1. **Nvidia Jetson Orin** (or similar GPU-enabled device)
2. **Sentech Camera** - high-speed imaging
3. **Arduino** - TTL signal control
4. **LEDs**:
   - Pin 13: Brain TTL
   - Pin 7: Reward
   - Pin 12: Fail trial
   - Pin 40: Light TTL
5. **Speaker** - audio feedback

### Arduino Connection

```python
board = Arduino("115200", port="/dev/ttyACM0")
board.pinMode(pinBrainTTL, "OUTPUT")
board.pinMode(ledReward, "OUTPUT")
board.pinMode(ledFailTrial, "OUTPUT")
board.pinMode(ledLightTTL, "OUTPUT")
```

## DeepLabCut Model Requirements

### Model Training

1. Use DeepLabCut to train a model on your specific task
2. Export for DeepLabCut-Live (DLC-Live format)
3. Ensure model includes the `control_point` body part

### Supported Body Parts

Any body part in your trained model. Common choices:
- `fl_l` / `fl_r` - Forearm left/right
- `hl_l` / `hl_r` - Hindlimb left/right

## Tips for Success

1. **Calibrate ppmm** - Accurate pixel-to-mm conversion is critical
2. **Choose appropriate control point** - Select a body part with reliable tracking
3. **Set realistic speed threshold** - Start lower, increase as skill improves
4. **Use adaptive threshold** - Maintains motivation by balancing difficulty

## Example Workflow

1. Train DeepLabCut model on paw movement videos
2. Configure `dlc_model_path` in config.ini
3. Set `control_point` to your tracked body part
4. Calibrate `ppmm` using known distances
5. Run habituation sessions with low threshold
6. Gradually increase `speed_threshold` as learning occurs

## See Also

- [CLNF Experiments](CLNF-Experiments) - Neural feedback experiments
- [Configuration Guide](Configuration) - Full parameter reference
- [Troubleshooting](Troubleshooting) - Common issues