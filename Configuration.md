# Configuration Guide

This guide explains all configuration options in `config.ini` for CLoPy experiments.

## File Structure

The `config.ini` file contains multiple sections for different experiment types. The first section [configsection] is a mandatory section and the field `config` specifies the name of section to use for current experiment:

```ini
[configsection]
config = raspicambraintrials_1roi_delay

[sentech_dlclive]
# CLMF configuration

[raspicambrain_reward_punish_1roi]
# CLNF single ROI configuration

[raspicambrain_reward_punish_2roi]
# CLNF dual ROI configuration
```

## Common Parameters

### Camera Settings

| Parameter | Type | Description |
|-----------|------|-------------|
| `vid_source` | string | Source of video stream: `PiCameraStream` or `SentechCameraStream` or path to a video file |
| `resolution` | string | Image size as `width, height` |
| `framerate` | int | Frames per second |
| `iso` | int | Camera ISO sensitivity |
| `awb_mode` | string | Auto white balance mode (e.g., `off`) |
| `shutter_speed` | int | Shutter speed in microseconds |

### Data Settings

| Parameter | Type | Description |
|-----------|------|-------------|
| `data_root` | string | Base directory for data storage |
| `raw_image_file` | string | HDF5 file name for raw images (CLNF) |
| `video_file` | string | Video file name (CLMF) |
| `summary_file` | string | CSV file for session summaries |
| `summary_header` | string | Comma-separated column names |

### Spatial Calibration

| Parameter | Type | Description |
|-----------|------|-------------|
| `ppmm` | float | Pixels per millimeter (critical for accurate ROI sizing) |
| `bregma` | string | Bregma landmark (in pixels) as `row, col` |

## CLNF-Specific Parameters

### ROI Configuration

```ini
# Single ROI
roi = ALM_L
roi_size = 0.3, 0.3

# Dual ROI
roi_operation = BC_L-BC_R
roi_size = 0.3, 0.3
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `roi` | string | Single ROI name (from seeds_mm) |
| `roi_operation` | string | Two ROIs with operator: `ROI1+ROI2`, `ROI1-ROI2`, or `ROI1/ROI2` |
| `roi_size` | string | ROI dimensions in mm as `width, height` |

### Seed Locations

```ini
seeds_mm = {"ALM": {"ML": 1.5, "AP": 2.5}, "M1": {"ML": 1.86, "AP": 0.64}, ...}
```

Dictionary of brain regions with medial-lateral (ML) and anterior-posterior (AP) coordinates in mm relative to bregma.

**Common seed names:**
- `ALM` - Anterolateral motor cortex
- `M1` - Primary motor cortex
- `M2` - Secondary motor cortex
- `FL` - Forelimb region
- `BC` - Barrel cortex
- `HL` - Hindlimb region

### Signal Processing

| Parameter | Type | Description |
|-----------|------|-------------|
| `dff_history` | int | Seconds of frames for running average (multiply by framerate for queue length) |
| `dff_range` | string | Expected DFF range as `min, max` |

### Reward Settings

| Parameter | Type | Description |
|-----------|------|-------------|
| `reward_threshold` | float | DFF value required for reward |
| `adaptive_threshold` | int | Enable automatic threshold adjustment (0/1) |

## CLMF-Specific Parameters

### DeepLabCut Settings

```ini
dlc_model_path = /path/to/dlc/model/
control_point = fl_l
joint_history_sec = 5
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `dlc_model_path` | string | Path to trained DeepLabCut-Live model |
| `control_point` | string | Body part name to track (from DLC config) |
| `joint_history_sec` | int | Seconds of history for stability check |

### ROI Definition

```ini
start_center = 590, 110
start_radius_mm = 4
target_center = 590, 80
target_radius_mm = 6
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `start_center` | string | Start region center as `x, y` |
| `start_radius_mm` | string | Start region radius in mm |
| `target_center` | string | Target region center as `x, y` |
| `target_radius_mm` | string | Target region radius in mm |

### Movement Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `speed_threshold` | int | Pixels/frame required for reward |
| `reward_threshold_mm` | float | Distance in mm for target reach |
| `adaptive_threshold` | int | Enable automatic threshold adjustment (0/1) |

## Timing Parameters

All timing values are in seconds:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `total_trials` | 60 | Number of trials per session |
| `max_trial_dur` | 30 | Maximum trial duration |
| `initial_rest_dur` | 30 | Initial rest before first trial |
| `success_rest_dur` | 5 | Rest after successful trial |
| `fail_rest_dur` | 10 | Rest after failed trial |

## Audio & Feedback

| Parameter | Type | Description |
|-----------|------|-------------|
| `audio` | float | Probability of audio feedback (0-1) |
| `n_tones` | int | Number of distinct tone frequencies |
| `start_freq` | int | Starting frequency in Hz |
| `audio_delay` | int | Frames to delay audio feedback |
| `reward_delay` | int | Frames to delay reward delivery |

### Frequency Mapping

Tone frequencies are calculated using quarter-octave increments:

```python
freqs = [1000 * (2**(1/4))**i for i in range(n_tones)]
# For n_tones=18: ~1000Hz to ~24kHz
```

The frequency maps to signal intensity (DFF for CLNF, speed for CLMF).

## Example Configurations

### CLNF Single ROI

```ini
[raspicambrain_reward_punish_1roi]
vid_source = PiCameraStream
data_root = /home/pi/data/
resolution = 256, 256
framerate = 15
ppmm = 25.6
bregma = 135, 128
seeds_mm = {"ALM": {"ML": 1.5, "AP": 2.5}, "M1": {"ML": 1.86, "AP": 0.64}}
roi = ALM_L
roi_size = 0.3, 0.3
reward_threshold = 0.1
total_trials = 60
max_trial_dur = 30
audio = 1
n_tones = 18
```

### CLMF

```ini
[sentech_dlclive]
vid_source = SentechCameraStream
dlc_model_path = /path/to/model/
control_point = fl_l
resolution = 640, 320
framerate = 30
ppmm = 3.5
start_center = 590, 110
start_radius_mm = 4
target_center = 590, 80
target_radius_mm = 6
speed_threshold = 20
total_trials = 10
max_trial_dur = 30
audio = 1
n_tones = 18
```

## Calibration Tips

### Calculating ppmm

1. Image a object of known size (e.g., calibration grid)
2. Measure the pixel width
3. Calculate: `ppmm = pixels / millimeters`

### Setting Reward Threshold

**CLNF (DFF):**
- Start with `0.05-0.1` for initial sessions
- Adjust based on signal amplitude
- Use adaptive threshold for automatic adjustment

**CLMF (Speed):**
- Start with `10-20` pixels/frame
- Increase as animal learns the task
- Use adaptive threshold to maintain ~50% success rate

## See Also

- [CLNF Experiments](CLNF-Experiments) - Running neural feedback
- [CLMF Experiments](CLMF-Experiments) - Running movement feedback
- [Troubleshooting](Troubleshooting) - Common configuration issues