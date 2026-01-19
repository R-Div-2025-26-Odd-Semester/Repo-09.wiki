# MOTOR SIZING AND CALCULATIONS

## X AXIS CALCULATION

### Load handled by box transfer machine = 3 kg

### Acceleration due to gravity, 
### g=9.81m/s^2


### Radius of conveyor roller = 4 cm = 0.04 m

### Coefficient of friction between belt and roller = 0.13 (same value used earlier for nut–lead screw)

### Speed of DC motor = 30 RPM

### Factor of Safety (F.O.S) = 1.5

### Calculate Total Weight

### Weight=m×g=3×9.81=29.43N

### Calculate Net Horizontal Force

### Net horizontal force=μ×W=0.13×29.43
### Net horizontal force
### =
### 3.83
###  
### 𝑁
### Net horizontal force=3.83N


### Calculate Back Driving Torque Required
### Torque=F×r=3.83×0.04

### Torque=0.153Nm=153N−mm

### Total Torque Including Factor of Safety
### Total Torque
### =
### 153
### ×
### 1.5
### Total Torque=153×1.5

### Total Torque=230N−mm
### Convert torque into kg-cm
### 1kg-cm = 98.1N-mm
### torque=230/98.1=2.34kg-cm

### Motor Selection

### Required torque = 2.34 kg-cm

### Selected motor = 30 RPM DC Gear Motor

### Rated torque of selected motor = ≥ 3 kg-cm

### Operating voltage = 12 V DC
## conclusion 
### Therefore, the 30 RPM DC gear motor selected for the box transfer machine prototype is capable of delivering sufficient torque to move a 3 kg load with adequate factor of safety. The motor operates smoothly and reliably within the design requirements of the prototype.



# ADAPTER SELECTION
### DC Gear Motor voltage = 12 V

### DC Gear Motor current = 2 A (typical for 30 RPM gear motor under load)

### Control electronics (ESP32, sensors, LCD, etc.) current ≈ 1 A

### Total operating voltage required = 12 V DC

### Factor of Safety (F.O.S) = 1.5

### Calculate the total current requiremnts 
### I total =I motor+I electronics
### Itotal =2+1 =3A
### Apply Factor of Saftey 
### I rated =3x1.5=4.5A
### Calculate Power Requiments
### P=V X I
### P=12 X 4.5 =54 W
### Final Adapter Selection

### Output voltage = 12 V DC

### Output current = ≥ 5 A

### Power rating = ≥ 60 W

### Adapter type = SMPS DC Adapter


## CONCLUSION

### ### Therefore, a 12 V, 5 A DC adapter was selected for the box transfer machine prototype to supply sufficient power to the conveyor motor and control electronics. The selected adapter provides adequate current margin and ensures safe, reliable operation under full load conditions.

### ### Therefore, a 12 V, 5 A DC adapter was selected for the box transfer machine prototype to supply sufficient power to the conveyor motor and control electronics. The selected adapter provides adequate current margin and ensures safe, reliable operation under full load conditions.