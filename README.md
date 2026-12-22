# EMT 5203 Experimental Stress Analysis Lab

An interactive, browser-based tool for the EMT 5203 practical CAT: 2D plane-stress transformation and rectangular/delta strain-rosette analysis.

## Run locally
Open `index.html` in a modern browser. No server, package installation, external library, account, or API key is required.

## Features
- Inputs for σx, σy, τxy and arbitrary anticlockwise plane angle.
- Transformed σx′, σy′ and τx′y′.
- In-plane principal stresses, associated principal directions, and maximum in-plane shear.
- Interactive Mohr's circle with original and transformed stress points.
- Schematic rotated stress element.
- Rectangular (0°, 45°, 90°) and delta (0°, 60°, 120°) rosette input.
- Recovered εx, εy and engineering γxy; principal strains/direction; plane-stress principal stresses.
- Four built-in validation scenarios.

## Equations and conventions

### Stress transformation
For θ measured anticlockwise from the +x axis to the +x′ axis:

σx′ = (σx+σy)/2 + (σx−σy)/2 cos(2θ) + τxy sin(2θ)

σy′ = (σx+σy)/2 − (σx−σy)/2 cos(2θ) − τxy sin(2θ)

τx′y′ = −(σx−σy)/2 sin(2θ) + τxy cos(2θ)

Principal stresses:

σ1,2 = (σx+σy)/2 ± √{[(σx−σy)/2]² + τxy²}

θp,1 = 0.5 atan2(2τxy, σx−σy); θp,2 = θp,1 + 90°. The atan2 form selects the quadrant correctly. The larger principal stress is associated with θp,1.

Maximum in-plane shear magnitude:

τmax,in-plane = √{[(σx−σy)/2]² + τxy²}

The normal stress on the maximum in-plane shear planes is (σx+σy)/2. The corresponding positive-shear orientation is θp,1+45° under the stated transformation convention.

### Strain transformation
εθ = (εx+εy)/2 + (εx−εy)/2 cos(2θ) + (γxy/2) sin(2θ)

γxy is engineering shear strain. Principal strains:

ε1,2 = (εx+εy)/2 ± √{[(εx−εy)/2]² + (γxy/2)²}

θp,ε = 0.5 atan2(γxy, εx−εy).

### Rosette equations
For readings εA, εB, εC in the stated gauge directions:

**Rectangular (0°, 45°, 90°)**
- εx = εA
- εy = εC
- γxy = 2εB − εA − εC

**Delta (0°, 60°, 120°)**
- εx = εA
- εy = [2(εB+εC) − εA]/3
- γxy = 2(εB−εC)/√3

### Isotropic linear elasticity, plane stress
E is converted from GPa to MPa; strains are converted from με to dimensionless strain.

σx = E/(1−ν²)(εx+νεy)

σy = E/(1−ν²)(εy+νεx)

τxy = E/[2(1+ν)] γxy

Equivalent principal-stress equations:

σ1 = E/(1−ν²)(ε1+νε2)

σ2 = E/(1−ν²)(ε2+νε1)

## Assumptions and limitations
- Homogeneous, isotropic, linearly elastic material.
- Small strains and infinitesimal rotations.
- Rosette is bonded to a free surface; plane stress is assumed.
- Gauge A is aligned with +x; B and C are anticlockwise from A at the specified nominal angles.
- Normal tensile stress/strain is positive.
- Shear sign follows the convention in the course's principal-stress notes: τxy is the shear on the positive x face acting in the positive y direction.
- Stress units in the 2D stress calculator are MPa; strain readings are με; E is GPa; calculated rosette stresses are MPa.
- The application calculates in-plane maximum shear. In a plane-stress body, the third principal stress is zero. Absolute 3D maximum shear requires sorting σ1, σ2 and σ3=0 and taking half the largest-minus-smallest principal stress. It is intentionally not labelled as in-plane maximum shear.
- The rotated-element drawing is a schematic orientation illustration; numerical transformed components are reported in the result panel.

## Validation
See `VALIDATION.md` for the hand-calculation cases and numerical comparisons.

## Deploy to GitHub Pages
1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/(root)`, then save.
4. Once the Pages deployment completes, open the published URL and test it on a second browser/device.

## Academic use
AI-assisted development is permitted by the assignment brief. Review the equations, run the validation cases, and be prepared to explain the sign convention, plane-stress assumptions, rosette recovery, and the distinction between in-plane and absolute maximum shear.

Do not add student IDs, passwords, access tokens, or other personal credentials to this public repository.
