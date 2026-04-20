# Troubleshooting

Common issues and solutions for CLoPy experiments.

## Installation Issues

### PyAudio Installation Fails

**Problem**: `pip install PyAudio` fails on Windows/Mac

**Solution**:
```bash
# Windows - install portaudio first
pip install pipwin
pipwin install pyaudio

# Mac - use homebrew
brew install portaudio
pip install PyAudio

# Linux
sudo apt-get install portaudio19-dev python3-pyaudio
pip install PyAudio
```

### Audiostream Installation Fails

**Problem**: Kivy/Audiostream compilation errors

**Solution**:
```bash
# Install dependencies first
sudo apt-get install libsdl1.2-dev libsdl-mixer1.2-dev

# Use specific cython version
pip install cython==0.29.21
pip install kivy

# Then install audiostream
cd audiostream
python setup.py install
```

### DeepLabCut-Live Import Error

**Problem**: `ImportError: No module named 'dlclive'`

**Solution**:
```bash
# Check tensorflow version compatibility
pip install tensorflow==2.x  # Match DLC requirements

# Install deeplabcut-live
pip install deeplabcut-live

# Verify installation
python -c "from dlclive import DLCLive; print('OK')"
```

## Camera Issues

### No Camera Found

**Problem**: `vid_source` not recognized or camera not initializing

**Solution**:
1. Check camera is connected:
   ```bash
   # Raspberry Pi
   vcgencmd get_camera
   
   # Linux USB
   ls /dev/video*
   ```

2. Verify `vid_source` in config.ini matches available camera:
   - `PiCameraStream` - Raspberry Pi CSI camera
   - `SentechCameraStream` - USB industrial camera

3. Check camera permissions:
   ```bash
   sudo chmod +666 /dev/video0
   ```

### Camera Resolution Not Supported

**Problem**: `V4L2 error: invalid format` or similar

**Solution**:
```bash
# List supported formats
v4l2-ctl -d /dev/video0 --list-formats

# Adjust resolution in config.ini to match supported modes
```

### Image is Too Dark/Bright

**Problem**: Poor image quality

**Solution**:
Adjust camera settings in config.ini:
```ini
iso = 800
shutter_speed = 60000  # microseconds - increase for brighter
awb_mode = off         # disable auto white balance
```

## DeepLabCut Issues

### Model Not Loading

**Problem**: `RuntimeError: Unable to create Tensorflow session`

**Solution**:
```bash
# Check TensorFlow installation
python -c "import tensorflow; print(tensorflow.__version__)"

# Reinstall with correct CUDA version
pip install tensorflow-gpu==2.x  # matching your CUDA
```

### Poor Pose Tracking

**Problem**: Keypoints jumping or missing

**Solutions**:
1. **Increase inference frequency**: Ensure `framerate` matches camera capability
2. **Check model quality**: Retrain with more labeled data
3. **Adjust `joint_history_sec`**: Increase for more stable tracking
4. **Use display=False**: Disable display in `DLCLive` for better performance

### Control Point Not Found

**Problem**: `ValueError: 'fl_l' not in all_joints_names`

**Solution**:
Check your DLC model configuration:
```python
# In Python
from dlclive import DLCLive
dlc = DLCLive(model_path)
print(dlc.cfg['all_joints_names'])  # List available body parts
```

Update `control_point` in config.ini to match an available body part.

## Experiment Runtime Issues

### Script Won't Start

**Problem**: Import errors or config parsing fails

**Solution**:
1. Run from correct directory:
   ```bash
   cd clopy
   python brain/cla_reward_punish_1roi.py
   ```

2. Check config.ini syntax:
   ```bash
   python -c "from configparser import ConfigParser; c = ConfigParser(); c.read('config.ini'); print('OK')"
   ```

3. Verify all required parameters exist

### Preview Window Doesn't Show ROI

**Problem**: ROIs not visible in preview

**Solution**:
1. Check `seeds_mm` contains valid coordinates
2. Verify `bregma` position is correct
3. Ensure `roi_size` is not too small (minimum ~5 pixels)

### Audio Not Playing

**Problem**: No sound feedback

**Solution**:
1. Check audio probability: `audio = 1` in config
2. Verify speaker connected and volume up
3. Test audiostream:
   ```python
   from audiostream import get_output
   from audiostream.sources.wave import SineSource
   stream = get_output(channels=1, rate=44100)
   source = SineSource(stream, 1000)
   source.start()
   ```

### Rewards Not Delivered

**Problem**: No rewards despite meeting threshold

**Solution**:
1. Check threshold values:
   - CLNF: `reward_threshold` (DFF value)
   - CLMF: `speed_threshold` (pixels/frame)

2. Verify reward delay: `reward_delay` may need adjustment

3. Check LED wiring (CLNF):
   ```python
   from gpiozero import LED
   led = LED(27)
   led.on()  # Should light up
   ```

4. Check Arduino connection (CLMF):
   ```bash
   ls /dev/ttyACM*
   ```

### Session Ends Immediately

**Problem**: Session stops after starting

**Solution**:
1. Check `total_trials` > 0
2. Verify `max_trial_dur` is reasonable
3. Ensure rest durations are not too long
4. Check for keyboard interrupt (Esc key)

## Data Analysis Issues

### HDF5 File Won't Open

**Problem**: `OSError: Unable to open file`

**Solution**:
```bash
# Check file exists
ls -la data/*/S1/image_stream.hdf5

# Verify with h5py
python -c "import h5py; f = h5py.File('path/to/file.hdf5', 'r'); print(list(f.keys()))"
```

### CSV Summary Empty

**Problem**: No data in summary file

**Solution**:
1. Check session completed successfully
2. Verify write permissions on data directory
3. Check `summary_header` matches actual data columns

## Performance Issues

### Low Frame Rate

**Problem**: FPS much lower than configured

**Solutions**:
1. **Reduce resolution** in config.ini
2. **Disable display** during recording (comment out cvui.imshow)
3. **Use SSD** for data storage (not network drives)
4. **Close other applications** consuming CPU/GPU

### Memory Issues

**Problem**: Script crashes with `MemoryError`

**Solutions**:
1. Reduce `dff_history` (CLNF)
2. Reduce `joint_history_sec` (CLMF)
3. Use smaller `resolution`
4. Process data in chunks instead of loading all at once

## Hardware Issues

### GPIO Pins Not Working (Raspberry Pi)

**Problem**: LEDs don't respond

**Solution**:
```bash
# Check GPIO permissions
sudo usermod -a -G gpio $USER
logout  # and login again

# Test manually
python -c "from gpiozero import LED; LED(17).on()"
```

### I2C Device Not Found

**Problem**: MPR121 touch sensor not detected

**Solution**:
```bash
# Check I2C devices
sudo i2cdetect -y 1

# Enable I2C interface
sudo raspi-config
# Interface Options → I2C → Enable
```

### Arduino Not Communicating

**Problem**: Serial port not found

**Solution**:
```bash
# List available serial ports
ls /dev/ttyACM*
ls /dev/ttyUSB*

# Check permissions
sudo usermod -a -G dialout $USER

# Verify Arduino firmware
# Upload StandardFirmata sketch via Arduino IDE
```

## Getting Help

If you continue to experience issues:

1. Check the [GitHub Issues](https://github.com/pankajkgupta/clopy/issues) for similar problems
2. Review your config.ini for typos
3. Enable verbose logging in the scripts
4. Open a new issue with:
   - Error message/traceback
   - Your config.ini (remove sensitive paths)
   - Hardware setup description
   - Steps to reproduce