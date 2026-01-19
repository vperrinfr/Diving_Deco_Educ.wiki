# 📖 User Guide

Complete guide to using the Decompression Calculator for dive planning and analysis.

## Table of Contents

1. [Your First Calculation](#your-first-calculation)
2. [Understanding the Interface](#understanding-the-interface)
3. [Simple Dive Calculations](#simple-dive-calculations)
4. [Multi-Level Dives](#multi-level-dives)
5. [Gas Management](#gas-management)
6. [Gradient Factors](#gradient-factors)
7. [Repetitive Dives](#repetitive-dives)
8. [Dive Sites](#dive-sites)
9. [Reading Results](#reading-results)
10. [Safety Warnings](#safety-warnings)
11. [Export and Sharing](#export-and-sharing)

---

## Your First Calculation

Let's calculate a simple recreational dive profile.

### Step 1: Navigate to Calculator

Click **"Calculator"** in the navigation menu.

### Step 2: Enter Dive Parameters

**Basic Parameters:**
- **Depth**: 30 meters
- **Bottom Time**: 25 minutes
- **Gas Mix**: Air (21% O₂)

**Gradient Factors:**
- **GF Low**: 30%
- **GF High**: 70%

### Step 3: Calculate

Click the **"Calculate"** button.

### Step 4: Review Results

You'll see:
- ✅ Dive profile chart
- ✅ Decompression schedule (if required)
- ✅ Total dive time
- ✅ No-decompression limit (NDL)
- ✅ Safety warnings (if any)

---

## Understanding the Interface

### Navigation Header

- **Home**: Welcome page and overview
- **Calculator**: Main dive calculator
- **Decompression Models**: Compare different algorithms
- **Repetitive Dives**: Plan multiple dives
- **Dive Sites**: Manage dive locations
- **User Guide**: This guide
- **Language Switcher**: Toggle between English/French

### Calculator Layout

```
┌─────────────────────────────────────┐
│  Navigation Header                  │
├─────────────────────────────────────┤
│                                     │
│  Input Panel (Left)                 │
│  - Dive parameters                  │
│  - Gas configuration                │
│  - Gradient factors                 │
│  - Calculate button                 │
│                                     │
├─────────────────────────────────────┤
│                                     │
│  Results Panel (Right)              │
│  - Dive profile chart               │
│  - Decompression schedule           │
│  - Warnings                         │
│  - Statistics                       │
│                                     │
└─────────────────────────────────────┘
```

---

## Simple Dive Calculations

### Recreational Air Dive

**Example: 30m for 25 minutes**

1. Set depth: **30 meters**
2. Set time: **25 minutes**
3. Select gas: **Air (21% O₂)**
4. Set GF: **30/70** (conservative)
5. Click **Calculate**

**Expected Results:**
- Decompression required: Yes
- First stop: ~9 meters
- Total deco time: ~5-10 minutes
- Safety stop: 3 minutes at 5 meters

### Nitrox Dive

**Example: 25m for 40 minutes on EAN32**

1. Set depth: **25 meters**
2. Set time: **40 minutes**
3. Select gas: **Nitrox 32 (32% O₂)**
4. Set GF: **40/80** (moderate)
5. Click **Calculate**

**Benefits of Nitrox:**
- ✅ Reduced nitrogen loading
- ✅ Shorter decompression time
- ✅ Longer no-decompression limits

### Understanding NDL

The **No-Decompression Limit (NDL)** is the maximum time you can spend at a depth without requiring decompression stops.

**NDL Examples:**
- 18m: ~56 minutes (Air)
- 25m: ~20 minutes (Air)
- 30m: ~16 minutes (Air)
- 40m: ~8 minutes (Air)

---

## Multi-Level Dives

Multi-level dives involve multiple depth segments, allowing for more realistic dive profiles.

### Enabling Multi-Level Mode

1. In the calculator, click **"Advanced Mode"**
2. Select **"Multi-Level Dive"**

### Adding Segments

**Example: Three-level dive**

**Segment 1:**
- Depth: 40 meters
- Duration: 15 minutes
- Gas: Trimix 18/45

**Segment 2:**
- Depth: 30 meters
- Duration: 20 minutes
- Gas: Trimix 18/45

**Segment 3:**
- Depth: 20 meters
- Duration: 15 minutes
- Gas: Nitrox 50

### Segment Rules

- ✅ Maximum 5 segments
- ✅ Each segment must have depth > 0
- ✅ Each segment must have duration > 0
- ⚠️ Segments should generally decrease in depth
- ⚠️ Total bottom time should be reasonable

### Managing Segments

**Add Segment:**
- Click **"+ Add Segment"**
- Enter depth and duration
- Select gas mix

**Remove Segment:**
- Click the **trash icon** next to the segment

**Reorder Segments:**
- Use drag handles to reorder (if enabled)

---

## Gas Management

### Available Gas Types

#### Air
- **Composition**: 21% O₂, 79% N₂
- **Best for**: Recreational dives < 40m
- **MOD**: ~57m (at 1.4 bar PPO₂)

#### Nitrox (EAN)
- **EAN32**: 32% O₂, 68% N₂
- **EAN36**: 36% O₂, 64% N₂
- **Best for**: Recreational dives, reduced nitrogen loading
- **MOD**: Varies by O₂ percentage

#### Trimix
- **Example**: 18/45 (18% O₂, 45% He, 37% N₂)
- **Best for**: Deep technical dives
- **Benefits**: Reduced narcosis, suitable for deep depths

#### Oxygen (O₂)
- **Composition**: 100% O₂
- **Best for**: Decompression stops ≤ 6m
- **MOD**: 6m (at 1.6 bar PPO₂)

### Custom Gas Mixes

1. Select **"Custom Mix"**
2. Enter percentages:
   - Oxygen: 10-100%
   - Helium: 0-90%
   - Nitrogen: Auto-calculated
3. View calculated MOD
4. Confirm selection

### Maximum Operating Depth (MOD)

MOD is the maximum safe depth for a gas mix based on oxygen partial pressure.

**Formula:**
```
MOD = ((PPO₂_max / fO₂) - 1) × 10
```

**Safe PPO₂ Limits:**
- Working: 1.4 bar
- Decompression: 1.6 bar

**Example MODs:**
- Air (21% O₂): 57m at 1.4 bar
- EAN32 (32% O₂): 34m at 1.4 bar
- EAN50 (50% O₂): 21m at 1.4 bar
- O₂ (100% O₂): 6m at 1.6 bar

### Gas Switching

For multi-gas dives, the calculator automatically suggests optimal gas switches during ascent.

**Switch Criteria:**
1. Target gas MOD ≥ current depth
2. Higher O₂ content than current gas
3. Switch provides meaningful benefit
4. Minimum 1-minute switch time

**Example Gas Switch Plan:**
```
Bottom: Trimix 18/45 (0-40m)
  ↓ Switch at 21m
Deco 1: Nitrox 50 (21-9m)
  ↓ Switch at 6m
Deco 2: Oxygen 100% (6-0m)
```

---

## Gradient Factors

Gradient Factors (GF) control the conservatism of your decompression profile.

### What are Gradient Factors?

GF modify the Bühlmann M-values to create more conservative profiles.

**Two Values:**
- **GF Low**: Applied at first decompression stop
- **GF High**: Applied at surface

**Linear Interpolation:**
Between first stop and surface, GF is interpolated linearly.

### Recommended Settings

#### Conservative (30/70)
- **Best for**: Cold water, heavy workload, older divers
- **Effect**: Deeper first stop, longer total deco time
- **Safety margin**: High

#### Moderate (40/80)
- **Best for**: Standard recreational/technical diving
- **Effect**: Balanced approach
- **Safety margin**: Medium

#### Aggressive (50/90)
- **Best for**: Warm water, light workload, experienced divers
- **Effect**: Shallower stops, shorter deco time
- **Safety margin**: Lower

### Adjusting Gradient Factors

1. Locate the **Gradient Factors** section
2. Use sliders to adjust:
   - **GF Low**: 10-90%
   - **GF High**: 50-100%
3. Observe changes in real-time
4. Recalculate dive profile

### GF Effects on Profile

**Lower GF Low (e.g., 20):**
- ✅ Deeper first stop
- ✅ More gradual ascent
- ⚠️ Longer total deco time

**Higher GF High (e.g., 90):**
- ✅ Shorter shallow stops
- ✅ Reduced total deco time
- ⚠️ Less conservative at surface

---

## Repetitive Dives

Plan multiple dives with proper surface intervals.

### Accessing Repetitive Dive Calculator

1. Click **"Repetitive Dives"** in navigation
2. View dive timeline

### Planning Your First Dive

1. Enter first dive parameters
2. Calculate profile
3. Note residual nitrogen loading

### Adding Surface Interval

1. Click **"Add Surface Interval"**
2. Enter duration (minutes)
3. View tissue desaturation

### Planning Second Dive

1. Click **"Add Dive"**
2. Enter second dive parameters
3. Calculator accounts for residual nitrogen
4. Review adjusted profile

### Tissue Desaturation

**View desaturation chart:**
- Shows all 16 tissue compartments
- Color-coded by saturation level
- Updates during surface interval

**Desaturation Rates:**
- Fast tissues: 4-12.5 min half-times
- Slow tissues: 18.5-635 min half-times

### Repetitive Dive Rules

- ⚠️ Allow adequate surface intervals
- ⚠️ Plan shallower second dives
- ⚠️ Monitor total nitrogen loading
- ⚠️ Consider 24-hour desaturation before flying

---

## Dive Sites

Manage your favorite dive locations with weather data.

### Adding a Dive Site

1. Navigate to **"Dive Sites"**
2. Click **"Add Dive Site"**
3. Enter details:
   - Name
   - Location (coordinates)
   - Maximum depth
   - Description
4. Save site

### Weather Integration

View real-time weather for dive sites:
- 🌡️ Temperature
- 🌊 Wave height
- 💨 Wind speed
- 🌤️ Conditions

### Using Dive Sites

1. Select a saved dive site
2. Pre-fill depth from site data
3. View weather conditions
4. Plan dive accordingly

---

## Reading Results

### Dive Profile Chart

**X-Axis**: Time (minutes)
**Y-Axis**: Depth (meters)

**Chart Elements:**
- 🔵 Blue line: Dive profile
- 🔴 Red markers: Decompression stops
- 🟢 Green area: Safety margins
- 🟡 Yellow markers: Gas switches

### Decompression Schedule

**Table Columns:**
- **Depth**: Stop depth in meters
- **Time**: Duration at this depth
- **Runtime**: Cumulative time from start
- **Gas**: Gas mix used at this stop

**Example:**
```
Depth | Time | Runtime | Gas
------|------|---------|--------
9m    | 2min | 32min   | Air
6m    | 3min | 35min   | EAN50
3m    | 5min | 40min   | O₂
```

### Statistics Panel

**Key Metrics:**
- **Total Dive Time**: Descent + bottom + deco + ascent
- **Bottom Time**: Time at target depth
- **Decompression Time**: Total time in deco stops
- **NDL**: No-decompression limit
- **CNS O₂**: Central nervous system oxygen toxicity

### Tissue Loading Display

Shows saturation of all 16 tissue compartments:
- 🟢 Green: < 70% saturated (safe)
- 🟡 Yellow: 70-90% saturated (caution)
- 🔴 Red: > 90% saturated (limit)

---

## Safety Warnings

The calculator provides real-time safety warnings.

### Warning Types

#### ⚠️ PPO₂ Warnings

**High PPO₂:**
- Oxygen partial pressure > 1.4 bar (working)
- Oxygen partial pressure > 1.6 bar (deco)
- **Action**: Use lower O₂ mix or reduce depth

**Low PPO₂ (Hypoxia):**
- Oxygen partial pressure < 0.16 bar
- **Action**: Use higher O₂ mix or increase depth

#### ⚠️ Narcosis Warnings

**Equivalent Narcotic Depth (END) > 30m:**
- High nitrogen narcosis risk
- **Action**: Use trimix with helium

#### ⚠️ Decompression Warnings

**Excessive Deco Time:**
- Decompression > 50% of total dive time
- **Action**: Reduce depth or bottom time

**Missed Decompression:**
- Ascent faster than calculated
- **Action**: Return to last stop depth

#### ⚠️ Gas Warnings

**Insufficient Gas:**
- Not enough gas for planned dive
- **Action**: Add more gas or reduce dive time

**MOD Exceeded:**
- Depth exceeds maximum operating depth
- **Action**: Switch to appropriate gas

### Responding to Warnings

1. **Read the warning carefully**
2. **Understand the risk**
3. **Adjust dive parameters**
4. **Recalculate profile**
5. **Verify warnings cleared**

---

## Export and Sharing

### PDF Export

1. Complete dive calculation
2. Click **"Export PDF"**
3. PDF includes:
   - Dive parameters
   - Profile chart
   - Decompression schedule
   - Safety warnings
   - Diver information

### Saving Diver Information

1. Click **"Diver Info"** in navigation
2. Enter details:
   - Name
   - Certification level
   - Emergency contact
3. Information encrypted locally
4. Auto-filled in exports

### Printing Dive Plans

1. Calculate dive profile
2. Click **"Print"** or use browser print (Ctrl+P)
3. Optimized print layout includes:
   - Dive summary
   - Decompression schedule
   - Emergency procedures
   - Space for notes

---

## Best Practices

### Before Diving

- ✅ Calculate multiple profiles with different GF settings
- ✅ Plan for contingencies (lost deco gas, etc.)
- ✅ Review all safety warnings
- ✅ Print or save dive plan
- ✅ Share plan with dive buddy

### During Planning

- ✅ Use conservative gradient factors
- ✅ Plan adequate surface intervals
- ✅ Consider environmental factors
- ✅ Account for workload and conditions
- ✅ Have backup plans

### After Calculation

- ✅ Review results carefully
- ✅ Understand all warnings
- ✅ Compare with dive computer
- ✅ Never exceed calculated limits
- ✅ Log actual dive profile

---

## Tips and Tricks

### Keyboard Shortcuts

- **Tab**: Navigate between fields
- **Enter**: Calculate (when in input field)
- **Ctrl+P**: Print dive plan
- **Ctrl+S**: Save (if implemented)

### Quick Calculations

**Preset Profiles:**
- Use common dive profiles as templates
- Save frequently used gas mixes
- Create dive site presets

### Mobile Usage

- Rotate device for better chart view
- Use pinch-to-zoom on charts
- Swipe between sections

---

## Common Scenarios

### Scenario 1: Recreational Reef Dive

**Parameters:**
- Depth: 18 meters
- Time: 50 minutes
- Gas: Air
- GF: 40/80

**Result:** No decompression required, safety stop recommended

### Scenario 2: Deep Wreck Dive

**Parameters:**
- Depth: 45 meters
- Time: 20 minutes
- Gas: Trimix 18/45
- Deco gases: EAN50, O₂
- GF: 30/70

**Result:** Multiple deco stops, total dive time ~60 minutes

### Scenario 3: Repetitive Dives

**Dive 1:**
- Depth: 25 meters, 30 minutes, Air

**Surface Interval:** 90 minutes

**Dive 2:**
- Depth: 18 meters, 40 minutes, Air

**Result:** Adjusted profile accounting for residual nitrogen

---

## Frequently Asked Questions

See the [FAQ](FAQ) page for answers to common questions.

---

## Need Help?

- 📖 [Algorithm Details](Algorithm-Details) - Understand the math
- 🔧 [Troubleshooting](Troubleshooting) - Solve problems
- 💬 [GitHub Discussions](../../discussions) - Ask questions
- 🐛 [Report Issues](../../issues) - Report bugs

---

**Remember**: This is an educational tool. Always use certified dive computers and follow proper training for real dives.

**Next**: [Algorithm Details](Algorithm-Details) - Deep dive into the Bühlmann algorithm

**Previous**: [Getting Started](Getting-Started) - Installation guide