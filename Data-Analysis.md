# Data Analysis

CLoPy includes analysis scripts for processing experimental data and generating figures.

## Overview

The `analysis/` folder contains:

| Script | Purpose |
|--------|---------|
| `get_clmf_data.py` | Load and preprocess CLMF experimental data |
| `plot_clmf.py` | Generate figures from CLMF sessions |
| `plot_clnf.py` | Generate figures from CLNF sessions |

## Data Structure

### CLNF Data Files

```
processed_data/
├── clmf_sessions_df.csv    # Session-level summary
├── clmf_trials_df.csv      # Trial-level data
└── clnf_sessions_df.csv    # CLNF session summary
```

### Raw Session Data

```
data_root/mouse_id/YYYYMMDDHHMMSS/S1/
├── config.ini              # Session configuration
├── image_stream.hdf5       # Raw images (CLNF)
├── VideoTimestamp.txt      # Trial log
└── ...
```

## Using Analysis Scripts

### Loading CLMF Data

```python
# filepath: analysis/get_clmf_data.py
from get_clmf_data import get_data

# Load all sessions
df = get_data()

# Filter by mouse
mouse_df = df[df['mouse_id'] == 'GT33']

# Filter by date range
date_df = df[(df['date'] > '2023-07-01') & (df['date'] < '2023-08-01')]
```

### Plotting CLMF Results

```python
# filepath: analysis/plot_clmf.py
from plot_clmf import plot_trials, plot_sessions

# Plot individual trials
plot_trials(session_data, output_dir='figures/')

# Plot session summary
plot_sessions(sessions_df, output_dir='figures/')
```

### Plotting CLNF Results

```python
# filepath: analysis/plot_clnf.py
from plot_clnf import plot_dff_heatmap, plot_trials

# Plot DFF heatmap over trials
plot_dff_heatmap(trials_df, output_dir='figures/')

# Plot trial-by-trial performance
plot_trials(sessions_df, output_dir='figures/')
```

## Generated Figures

### CLMF Figures

| Figure | Description |
|--------|-------------|
| **Trial Animation** | GIF showing paw movement during trials |
| **Speed Distribution** | Histogram of movement speeds |
| **Learning Curve** | Success rate over sessions |
| **Session Summary** | Performance metrics per session |

### CLNF Figures

| Figure | Description |
|--------|-------------|
| **DFF Heatmap** | Spatial map of fluorescence changes |
| **Reward-Centered Maps** | Average DFF aligned to reward delivery |
| **Trial Timing** | Time to reach threshold per trial |
| **Session Performance** | Success rate, rewards per session |

## Data Processing Pipeline

### Step 1: Extract Data

```bash
# Process raw data into CSV
python analysis/get_clmf_data.py
```

This script:
- Reads all session directories
- Parses VideoTimestamp.txt files
- Extracts trial information
- Saves to processed_data/*.csv

### Step 2: Generate Figures

```bash
# Create figures from processed data
python analysis/plot_clmf.py
python analysis/plot_clnf.py
```

### Step 3: Statistical Analysis

```python
import pandas as pd
from scipy import stats

# Load processed data
df = pd.read_csv('processed_data/clmf_sessions_df.csv')

# Compare success rates
group1 = df[df['session'] < 5]['success_rate']
group2 = df[df['session'] >= 5]['success_rate']
stat, p = stats.mannwhitneyu(group1, group2)
print(f"p-value: {p}")
```

## Example Analysis Workflow

### Analyzing Learning Progress

```python
import pandas as pd
import matplotlib.pyplot as plt

# Load data
df = pd.read_csv('processed_data/clmf_sessions_df.csv')

# Calculate success rate per session
df['success_rate'] = df['rewards'] / df['total_trials']

# Plot learning curve
plt.figure(figsize=(10, 6))
for mouse in df['mouse_id'].unique():
    mouse_data = df[df['mouse_id'] == mouse]
    plt.plot(mouse_data['session'], mouse_data['success_rate'], 
             label=mouse, marker='o')

plt.xlabel('Session')
plt.ylabel('Success Rate')
plt.title('Learning Progress')
plt.legend()
plt.savefig('figures/learning_curve.png', dpi=150)
plt.show()
```

### Analyzing DFF Signals (CLNF)

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Load trial data
df = pd.read_csv('processed_data/clnf_trials_df.csv')

# Align to reward time
reward_aligned = []
for trial in df['trial_id'].unique():
    trial_data = df[df['trial_id'] == trial]
    # Align to reward delivery (time = 0)
    aligned = trial_data['time'] - trial_data['reward_time']
    reward_aligned.append(aligned)

# Plot average DFF around reward
avg_dff = np.mean(reward_aligned, axis=0)
plt.figure(figsize=(10, 6))
plt.plot(avg_dff)
plt.axvline(x=0, color='r', linestyle='--', label='Reward')
plt.xlabel('Time relative to reward (frames)')
plt.ylabel('Average DFF')
plt.title('Reward-Centered DFF')
plt.legend()
plt.savefig('figures/reward_aligned_dff.png', dpi=150)
```

## Data Column Reference

### sessions_df Columns

| Column | Description |
|--------|-------------|
| `mouse_id` | Unique mouse identifier |
| `session` | Session number |
| `date` | Session date |
| `data_path` | Path to raw data |
| `duration` | Session duration (seconds) |
| `fps` | Average frames per second |
| `total_trials` | Number of trials |
| `rewards` | Number of rewards delivered |
| `success_rate` | Rewards / total_trials |
| `reward_threshold` | Threshold used |
| `audio` | Audio enabled (0/1) |

### trials_df Columns

| Column | Description |
|--------|-------------|
| `trial_id` | Unique trial identifier |
| `session_id` | Parent session |
| `start_time` | Trial start timestamp |
| `duration` | Trial duration |
| `outcome` | success/fail/no_reward |
| `reward_time` | Time from trial start to reward |
| `dff_values` | DFF time series (CLNF) |
| `pose_data` | Pose estimates (CLMF) |

## Reproducing Paper Figures

Place preprocessed data in `processed_data/` folder, then run:

```bash
# Generate all figures
python analysis/plot_clmf.py
python analysis/plot_clnf.py
```

Output figures will be saved to respective directories.

## Custom Analysis

### Adding New Metrics

```python
def calculate_custom_metric(trial_data):
    """Calculate a custom metric from trial data."""
    # Example: reaction time
    reaction_time = trial_data['reward_time'] - trial_data['start_time']
    return reaction_time

# Apply to all trials
df['reaction_time'] = df.apply(calculate_custom_metric, axis=1)
```

### Exporting Data

```python
# Export to Excel for further analysis
df.to_excel('analysis_results.xlsx', sheet_name='Sessions')

# Export to JSON for web visualization
df.to_json('analysis_results.json', orient='records')
```

## See Also

- [CLNF Experiments](CLNF-Experiments) - Experiment details
- [CLMF Experiments](CLMF-Experiments) - Experiment details
- [Configuration](Configuration) - Parameter reference