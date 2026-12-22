# EMT 5203 validation record

All strains below are microstrain (με). Stress values are MPa. Values are rounded for display; the browser app retains floating-point precision internally.

## Case 1: 2D stress, positive biaxial tension and shear
**Inputs:** σx=80 MPa, σy=20 MPa, τxy=30 MPa, θ=30°.

Let C=(σx+σy)/2=50 MPa and R=√[((80−20)/2)²+30²]=42.4264 MPa.

- σ1=C+R=92.4264 MPa
- σ2=C−R=7.5736 MPa
- τmax,in-plane=R=42.4264 MPa
- σx′=50+30cos60°+30sin60°=90.9808 MPa
- τx′y′=−30sin60°+30cos60°=−10.9808 MPa
- σy′=σx+σy−σx′=9.0192 MPa
- θp,1=22.5°; θp,2=112.5°.

## Case 2: 2D stress, compression/tension and negative shear
**Inputs:** σx=−80 MPa, σy=50 MPa, τxy=−25 MPa, θ=−30°.

- C=−15 MPa
- R=√[65²+25²]=69.6419 MPa
- σ1=54.6419 MPa
- σ2=−84.6419 MPa
- τmax,in-plane=69.6419 MPa
- σx′=−25.8494 MPa
- τx′y′=−68.7917 MPa
- σy′=−4.1506 MPa
- θp,1=100.52° (equivalent orientation modulo 180°); θp,2=190.52°.

The supplied lecture example reports approximately σx′=−25.9 MPa, σy′=−4.15 MPa and τx′y′=−68.8 MPa for this exact state and angle.

## Case 3: rectangular strain rosette
**Inputs:** εA=400 με, εB=375 με, εC=200 με; E=200 GPa; ν=0.25.

Rosette recovery:
- εx=εA=400 με
- εy=εC=200 με
- γxy=2(375)−400−200=150 με

Principal strains:
- εavg=300 με
- Rε=√[100²+75²]=125 με
- ε1=425 με; ε2=175 με
- θp,ε=0.5 atan2(150,200)=18.435°.

Plane-stress principal stresses:
- σ1=E/(1−ν²)(ε1+νε2)=100 MPa
- σ2=E/(1−ν²)(ε2+νε1)=60 MPa.

## Case 4: delta strain rosette
**Inputs:** εA=100 με, εB=250 με, εC=−50 με; E=200 GPa; ν=0.30.

Rosette recovery:
- εx=100 με
- εy=[2(250−50)−100]/3=100 με
- γxy=2[250−(−50)]/√3=346.4102 με

Principal strains:
- εavg=100 με
- Rε=√[0²+(173.2051)²]=173.2051 με
- ε1=273.2051 με; ε2=−73.2051 με
- θp,ε=45°.

Plane-stress principal stresses:
- σ1=E/(1−ν²)(ε1+νε2)=55.2184 MPa
- σ2=E/(1−ν²)(ε2+νε1)=1.9245 MPa.

## Comparison summary

| Case | Hand-calculated expected values | App result |
|---|---|---|
| Stress 1 | σ1 92.426; σ2 7.574; τmax 42.426; σx′ 90.981; τx′y′ −10.981 MPa | Match expected values to displayed rounding |
| Stress 2 | σ1 54.642; σ2 −84.642; τmax 69.642; σx′ −25.849; τx′y′ −68.792 MPa | Match expected values to displayed rounding |
| Rectangular | εx 400; εy 200; γxy 150; ε1 425; ε2 175 με; σ1 100; σ2 60 MPa | Match expected values to displayed rounding |
| Delta | εx 100; εy 100; γxy 346.410; ε1 273.205; ε2 −73.205 με; σ1 55.218; σ2 1.925 MPa | Match expected values to displayed rounding |

## Testing procedure
1. Open `index.html`.
2. Open the Validation cases tab.
3. Load each scenario and confirm the calculator fields and outputs.
4. Change the selected plane angle and verify transformed stresses update.
5. Change rosette type and measured strains; confirm all strain and stress outputs update.
6. Check that changing E scales stresses linearly and changing ν affects the plane-stress conversion.

## Browser checklist
- Confirm all four tabs switch correctly.
- Confirm stress outputs and Mohr circle redraw when any stress input or θ changes.
- Confirm each validation button loads the corresponding inputs.
- Confirm rosette outputs update when a gauge reading, rosette type, E, or ν changes.
- Check a narrow/mobile viewport for layout overflow.
