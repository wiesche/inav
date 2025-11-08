# INAV 8.0.1 - Custom Fork with Channel Attenuation Feature

This is a custom fork of [INAV](https://github.com/iNavFlight/inav) version 8.0.1 with an additional **Channel Attenuation** feature for dynamic PID tuning.

## What's New: Channel Attenuation

This fork introduces a parallel attenuation mechanism that works alongside the existing TPA (Throttle PID Attenuation) system. It allows you to dynamically scale P and D gains on the **ROLL and PITCH axes** using any RC channel.

### Key Features

- **Manual or Automated Control**: Map any RC channel (e.g., a knob, switch, or automated flight controller output) to control PID attenuation
- **Parallel to TPA**: Works multiplicatively with existing throttle-based attenuation
- **Roll & Pitch Only**: YAW axis remains unaffected
- **Configurable Range**: Set minimum and maximum attenuation factors (0.0 to 2.0)
- **Inverse Mapping**: Higher channel value = lower gains (intuitive for knob control)
- **Debug Support**: Real-time monitoring via DEBUG_ALWAYS channels 4, 5, and 6

### CLI Configuration

```bash
# Enable channel attenuation
set channel_attenuation = ON

# Select RC channel (e.g., AUX1 = channel 4, -1 to disable)
set chan_att_source = 4

# Configure attenuation range
set chan_att_min = 0.5    # Factor when channel at 2000us (reduces gains by 50%)
set chan_att_max = 1.5    # Factor when channel at 1000us (increases gains by 50%)

save
```

### Use Cases

- **In-flight PID tuning**: Adjust P and D gains during flight testing
- **Adaptive control**: Link to airspeed, altitude, or other flight parameters via programming framework
- **Safety margins**: Reduce gains automatically in high-risk flight phases
- **Performance optimization**: Fine-tune responsiveness for different flight conditions

### Debug Channels (DEBUG_ALWAYS)

- **Channel 4**: Current kP value for PITCH axis
- **Channel 5**: Raw RC channel value (1000-2000)
- **Channel 6**: Calculated attenuation factor (scaled by 1000)

## Modified Files

- `src/main/flight/pid.h` - Added configuration fields to `pidProfile_t`
- `src/main/flight/pid.c` - Implemented channel attenuation logic and debug output
- `src/main/fc/settings.yaml` - Added CLI settings for channel attenuation

## Building

Follow the standard INAV build process. This fork is based on INAV 8.0.1 and uses the same build system.

```bash
mkdir build
cd build
cmake ..
make DAKEFPVF405  # or your target
```

## Original INAV Project

This is a fork of the official INAV project. For the original documentation, features, and community support, please visit:

- **Official Repository**: https://github.com/iNavFlight/inav
- **Documentation**: https://github.com/iNavFlight/inav/wiki
- **Community**: https://github.com/iNavFlight/inav/discussions

**Base Version**: INAV 8.0.1  
**Original README**: See [readme.old.md](readme.old.md)

## License

This fork maintains the same GPL-3.0 license as the original INAV project. See [LICENSE](LICENSE) for details.

## Contributing

If you'd like to contribute this feature back to the main INAV project, please follow the [INAV contribution guidelines](https://github.com/iNavFlight/inav/blob/master/docs/development/Contributing.md).

---

**Note**: This is an experimental feature. Test thoroughly in a safe environment before using in actual flight conditions.
