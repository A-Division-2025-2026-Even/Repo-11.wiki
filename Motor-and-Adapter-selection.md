# 3. Motor Selection Calculation

The motor was selected based on the required conveyor speed, object travel time, and torque requirements.

## Given Data

| Parameter | Value |
|-----------|--------|
| Motor Voltage | 12 V |
| Motor Speed | 60 RPM |
| Roller Diameter | 25 mm (0.025 m) |
| Conveyor Length | 0.12 m |

---

## Step 1: Roller Circumference

The circumference of the roller is calculated using:

```text
C = π × D
  = 3.14 × 0.025
  = 0.0785 m
```

### Result

| Parameter | Value |
|-----------|--------|
| Roller Circumference | 0.0785 m |

---

## Step 2: Conveyor Linear Speed

The linear speed of the conveyor is calculated as:

```text
v = (RPM × Circumference) / 60

v = (60 × 0.0785) / 60

v = 0.0785 m/s
```

Converting to centimeters per second:

```text
v = 7.85 cm/s
```

### Result

| Parameter | Value |
|-----------|--------|
| Conveyor Speed | 0.0785 m/s |
| Conveyor Speed | 7.85 cm/s |

---

## Step 3: Object Travel Time

The time required for an object to travel along the conveyor is:

```text
t = Distance / Speed

t = 0.12 / 0.0785

t = 1.53 s
```

### Result

| Parameter | Value |
|-----------|--------|
| Travel Time | 1.53 s |

### Observation

The calculated travel time of **1.53 seconds** provides sufficient time for:

- Color sensing and identification
- Signal processing by the microcontroller
- Servo motor actuation for sorting

---

## 3.1 Torque Verification

To verify that the selected motor can drive the conveyor safely, the required torque is calculated.

### Assumptions

| Parameter | Value |
|-----------|--------|
| Maximum Object Mass | 0.1 kg |
| Gravitational Acceleration | 9.81 m/s² |
| Roller Radius | 0.0125 m |
| Safety Factor | 5 |

---

### Step 1: Force Exerted by Object

```text
Force = m × g

Force = 0.1 × 9.81

Force = 0.981 N
```

---

### Step 2: Required Torque

```text
Torque = Force × Radius

Torque = 0.981 × 0.0125

Torque = 0.0123 N·m
```

---

### Step 3: Apply Safety Factor

```text
Required Torque = 0.0123 × 5

Required Torque = 0.061 N·m
```

### Result

| Parameter | Value |
|-----------|--------|
| Calculated Torque | 0.0123 N·m |
| Safety Factor | 5 |
| Required Torque | 0.061 N·m |

---

## Motor Capability Check

Typical 12 V DC geared motors operating at **60 RPM** provide output torques in the range:

```text
0.5 N·m to 2.0 N·m
```

Comparison:

| Parameter | Torque (N·m) |
|-----------|--------------|
| Required Torque | 0.061 |
| Available Torque | 0.5 – 2.0 |

Since the available motor torque is significantly greater than the required torque, the selected motor can safely operate the conveyor under the expected loading conditions.

---

## Selected Motor

| Specification | Value |
|--------------|--------|
| Type | DC Geared Motor |
| Voltage | 12 V |
| Speed | 60 RPM |
| Required Torque | 0.061 N·m |
| Available Torque | 0.5–2.0 N·m |

### Final Selection

**12 V, 60 RPM DC Geared Motor**

The selected motor satisfies both the speed and torque requirements of the sorting and counting machine while providing an adequate safety margin for reliable operation.