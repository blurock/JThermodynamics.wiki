Raw output:
* [TherGas](https://github.com/blurock/JThermodynamics/wiki/TherGas:%22ch3-ch2-ch3%22)
* [JThermodynamics:"ch3/ch2/ch3"](JThermodynamics:"ch3/ch2/ch3")


'propane',ch3/ch2/ch3, -25.12,  64.45,  17.75,  22.68,  27.05,  30.88,  37.15,  41.87   0.00,   0.00,   0.00,   0.00,   0.00,   0.00,   0.00,   0.00,   0.00

BensonThermodynamicBase(Total):	Reference: 'Sum Total'
H298: -25.02 S298:  64.49 [  300.0, 21.07] [  400.0, 25.56] [  500.0, 29.67] [  600.0, 35.21] [  800.0, 40.41] [ 1000.0, 42.02] [ 1500.0, 49.41]

# Benson Contribution

<pre>
  1   1 1 c-(h)/3-(c)                                     0 0.0 3.0     1 1.0j73
  1   1 2  1 -10.098 1  30.423 1  6.15  7.84  9.40 10.79 13.02 14.77 17.58 0 j73
  1   5 1 c-(h)/2-(c)/2                                   0 0.0 1.0     1 1.0j73
  1   5 2  1  -4.930 1   9.357 1  5.47  6.95  8.25  9.35 11.07 12.34 14.25 0 j73

</pre>

__TherGas__
| Benson            | Count | Enthalpy | Entropy  |    Cp |
| ----------------- |:-----:|:--------:|:--------:|:-----:|
| c-(h)/3-(c)       | 2    | -20.196    | 60.846    |  12.30  |
| c-(h)/2-(c)/2     | 1    | -4.93    | 9.65   | 5.47  |
| Total             |      | -25.126   | 70.203    |  17.77  |

<pre>
BensonThermodynamicBase(c-(h)/3-(c)):	Reference: 'Benson20210129'
H298: -10.01 S298:  30.29 [  300.0,  7.74] [  400.0,  9.24] [  500.0, 10.62] [  600.0, 12.84] [  800.0, 14.59] [ 1000.0, 14.77] [ 1500.0, 17.58]
BensonThermodynamicBase(c-(h)/2-(c)/2):	Reference: 'Benson20210129'
H298:  -5.00 S298:   9.65 [  300.0,  5.59] [  400.0,  7.08] [  500.0,  8.43] [  600.0,  9.53] [  800.0, 11.23] [ 1000.0, 12.48] [ 1500.0, 14.25]
BensonThermodynamicBase(c-(h)/3-(c)):	Reference: 'Benson20210129'
H298: -10.01 S298:  30.29 [  300.0,  7.74] [  400.0,  9.24] [  500.0, 10.62] [  600.0, 12.84] [  800.0, 14.59] [ 1000.0, 14.77] [ 1500.0, 17.58]

</pre>

__JThermodynamics__
| Benson            | Count | Enthalpy | Entropy  |    Cp |
| ----------------- |:-----:|:--------:|:--------:|:-----:|
| c-(h)/3-(c)|| 2   | 2     |  -20.02   | 60.58    | 15.48 |
| c-(h)/2-(c)/2     | 0.0    | -5.00    | 9.65    | 5.59   |
| Total             | 0.0    | -25.02   | 70.23    | 21.07  |
| Difference        |  0.0   |  -1.87   | 0.027     |  -3.3   |



# Symmetry

<pre>
BensonThermodynamicBase:	Reference: 'ExternalSymmetry-C(B1)(B1)(B2)(B2) (2.0)'
H298:   0.00 S298:  -1.38
BensonThermodynamicBase:	Reference: 'InternalSymmetry-B(B1)(B2)(B2)(B2) (9)'
H298:   0.00 S298:  -4.36

Molecule Symmetry
Internal Symmetry: 9
External Symmetry: 2
Optical  Symmetry: 1
</pre>

|          | TherGas | JThermodynamics | total |
|---------- |:-------:|:------:|:------:|
| Internal| 9 | 9 | -4.36 |
| External | 2 | 2 | -1.38 |
| Optical | 1 | 1 | -5.74 |

Total symmetry contribution -11.48

# totals
__Enthalpy__
|                | Benson | Symmetry | total |
|--------------- |:-------:|:------:|:------:|
| TherGas        | -25.126   | -11.48  | -25.12  |
| JThermodynamics| -25.02    | -11.48  |  -25.02 |
| Difference     | -0.106    | 0.0     | -0.1    |

__Entropy__
|                | Benson | Symmetry | total |
|--------------- |:-------:|:------:|:------:|
| TherGas        | 70.203   | -11.48  | 64.45  |
| JThermodynamics| 70.23    | -11.48  |  64.49 |
| Difference     |  0.027     | 0.0     | 0.04    |





Total entropy: 70.23-5.74= 64.49
