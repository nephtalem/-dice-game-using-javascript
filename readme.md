# Cross-Over Signal Issue - DriveRack 260 Troubleshooting

## Issue #2431: No Signal on dbx DriveRack 260

### Equipment
- **Crossover/Loudspeaker Management**: dbx DriveRack 260
- **Amplifier**: Crown CDi 2000
- **Symptom**: No signal visible on the DriveRack 260; monitors connected through it are not receiving audio.

---

## Troubleshooting Steps

### Step 1: Verify Input Signal
- Confirm the source device (mixer/console) is outputting signal by checking its meters.
- Ensure a known-good XLR cable connects the mixer's main output to the DriveRack 260's **INPUT A** (or **INPUT B**, depending on your routing).
- Swap the XLR cable to rule out a bad cable.

### Step 2: Check Input Meters on the DriveRack
- Look at the **INPUT** LED meters on the right side of the front panel.
- If the input LEDs do not illuminate at all, the issue is upstream (cable, mixer output, or wrong input jack).
- Use the **DATA** wheel to navigate to the input metering page for detailed level info.

### Step 3: Check All Mutes
- Each of the 6 output channels has a **MUTE** button/indicator.
- Navigate through the mute settings and ensure all channels feeding your monitors are **unmuted**.
- Also check that the **input mute** is not engaged.

### Step 4: Verify Crossover Configuration and Routing
- Press the **CROSSOVER** or **ROUTER** button to inspect routing.
- Confirm inputs are routed to the correct outputs. For example, in a 2-way stereo configuration (2x2), Input A should route to outputs 1-2 and Input B to outputs 3-4.
- Ensure the crossover mode matches your speaker setup.

### Step 5: Check Output Levels
- The 6 output faders on the right side of the front panel control output levels for each channel.
- Ensure the faders for your active output channels are set to an appropriate level (not at -30 or minimum).

### Step 6: Verify Loaded Preset
- Press **RECALL** to see which preset is currently loaded.
- If the wrong preset is loaded, recall the correct one that matches your speaker configuration.
- Note: The Crown CDi 2000 shows "PRESET 2" — make sure this is consistent with the DriveRack configuration.

### Step 7: Inspect Physical Connections
- Verify XLR cables from the DriveRack 260 **outputs** connect to the Crown CDi 2000 **inputs**.
- Confirm the Crown amplifier is powered on, not in standby, and not muted.
- Check that the Crown's input source selector matches the physical connection (analog vs. network).

### Step 8: Factory Reset (Last Resort)
- Hold the **RECALL** button while powering on the DriveRack 260 to initiate a factory reset.
- After reset, reconfigure all crossover points, EQ, delay, and limiter settings for your speaker system.
- Re-run the **Auto-EQ** wizard if applicable.

---

## Common Causes

| Cause | Solution |
|-------|----------|
| Muted output channel | Unmute the channel on the DriveRack |
| Wrong preset loaded | Recall the correct preset |
| Bad XLR cable | Replace the cable |
| Incorrect routing/crossover config | Reconfigure the router section |
| Input not connected to the correct jack | Move cable to the correct INPUT (A or B) |
| Amplifier in standby | Wake the Crown CDi 2000 from standby |

---

## Additional Notes
- The DriveRack 260 features: Crossover, Graphic EQ, Parametric EQ, Auto-EQ, Limiter, Delay, Feedback Suppression, Compressor, and RTA/AGC.
- Always ensure firmware is up to date via the dbx DriveRack software (Windows).
- For persistent issues, connect to the unit via the RS-232 or USB port using the DriveRack GUI software for deeper diagnostics.
