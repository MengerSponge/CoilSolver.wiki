# Scalar Potential Transfer Coil Design

## Prepare COMSOL model (by hand)

 1. Make new model. Add the following physics interfaces:
    - Magnetic fields, no currents
    - Magnetic fields, no currents 2
    - Magnetic fields
    - Magnetic fields, no currents 3
 3. Build geometry. Needs the following features:
    - "fiducial sphere": the inner sample volume over which the field will be optimized.
    - "Coil surface": flat-faced surface (does not *have* to be convex) where coils will go.
 4. 