Raw output:
* [TherGas](TherGas-1-propyl)
* [JThermodynamics](JThermodynamics-1-propyl)

<pre>
'1-propyl',ch3/ch2/ch2(.), -25.12,  64.45,  17.75,  22.68,  27.05,  30.88,  37.15,  41.87,  23.68,  67.85,  17.75,  22.68,  27.05,  30.88,  37.15,  41.87
</pre>

<pre>
BensonThermodynamicBase(Total):	Reference: 'Sum Total'
H298:  23.78 S298:  73.76 [  300.0, 20.89] [  400.0, 24.96] [  500.0, 28.55] [  600.0, 33.57] [  800.0, 37.86] [ 1000.0, 38.76] [ 1500.0, 45.03]
</pre>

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
H298:  -0.00 S298:   1.38
BensonThermodynamicBase:	Reference: 'Hydrogen Radical'
H298: -52.10 S298:   0.00
BensonThermodynamicBase:	Reference: 'InternalSymmetry-B(B1)(B2)(B2) (2)'
H298:   0.00 S298:  -1.38
BensonThermodynamicBase:	Reference: 'InternalSymmetry-B(B1)(B2)(B2)(B2) (3)'
H298:   0.00 S298:  -2.18
BensonThermodynamicBase:	Reference: 'InternalSymmetry-B(B1)(B2)(B2)(B2) (9)'
H298:  -0.00 S298:   4.36

Molecule Symmetry
Internal Symmetry: 9/6
External Symmetry: 2/1
Optical  Symmetry: 1/1
</pre>

|           | TherGas M/R| JThermodynamics M/R| total |
|---------- |:-------:|:------:|:------:|
| Internal| 9/6 | 9       | 4.36-1.38-2.18=0.8 |
| External | 2/1 | 2/1    | 1.38 |
| Optical | 1/1 | 1/1     | 0.0 |

Total entropy symmetry contribution 0.8+1.38 = 2.18

# Vibrational

## JThermodynamics 

### Vibrations that cancel out
<pre>
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(op)-Bend: 700.0	 Count=1.0'
H298:   0.00 S298:   0.24 [  300.0,  0.84] [  400.0,  1.20] [  500.0,  1.43] [  600.0,  1.58] [  800.0,  1.74] [ 1000.0,  1.83] [ 1500.0,  1.91]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(op)-BendRadical.CCH: 700.0	 Count=-1.0'
H298:   0.00 S298:  -0.24 [  300.0, -0.84] [  400.0, -1.20] [  500.0, -1.43] [  600.0, -1.58] [  800.0, -1.74] [ 1000.0, -1.83] [ 1500.0, -1.91]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(rk)-Bend: 700.0	 Count=-1.0'
H298:   0.00 S298:  -0.24 [  300.0, -0.84] [  400.0, -1.20] [  500.0, -1.43] [  600.0, -1.58] [  800.0, -1.74] [ 1000.0, -1.83] [ 1500.0, -1.91]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(rk)-BendRadical.CCH: 700.0	 Count=1.0'
H298:   0.00 S298:   0.24 [  300.0,  0.84] [  400.0,  1.20] [  500.0,  1.43] [  600.0,  1.58] [  800.0,  1.74] [ 1000.0,  1.83] [ 1500.0,  1.91]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(tw)-Bend: 1150.0	 Count=-2.0'
H298:   0.00 S298:  -0.09 [  300.0, -0.49] [  400.0, -1.12] [  500.0, -1.71] [  600.0, -2.18] [  800.0, -2.81] [ 1000.0, -3.18] [ 1500.0, -3.59]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(tw)-BendRadical.CCH: 1150.0	 Count=2.0'
H298:   0.00 S298:   0.09 [  300.0,  0.49] [  400.0,  1.12] [  500.0,  1.71] [  600.0,  2.18] [  800.0,  2.81] [ 1000.0,  3.18] [ 1500.0,  3.59]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary-Bend: 1150.0	 Count=1.0'
H298:   0.00 S298:   0.04 [  300.0,  0.24] [  400.0,  0.56] [  500.0,  0.86] [  600.0,  1.09] [  800.0,  1.41] [ 1000.0,  1.59] [ 1500.0,  1.80]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary-BendRadical.CCH: 1150.0	 Count=-1.0'
H298:   0.00 S298:  -0.04 [  300.0, -0.24] [  400.0, -0.56] [  500.0, -0.86] [  600.0, -1.09] [  800.0, -1.41] [ 1000.0, -1.59] [ 1500.0, -1.80]
BensonThermodynamicBase:	Reference: 'Correction:  CHH-Bend-RadicalCompC.HH: 1450.0	 Count=1.0'
H298:   0.00 S298:   0.01 [  300.0,  0.09] [  400.0,  0.30] [  500.0,  0.55] [  600.0,  0.79] [  800.0,  1.16] [ 1000.0,  1.40] [ 1500.0,  1.69]
BensonThermodynamicBase:	Reference: 'Correction:  CHH-Bend: 1450.0	 Count=-3.0'
H298:   0.00 S298:  -0.04 [  300.0, -0.27] [  400.0, -0.89] [  500.0, -1.65] [  600.0, -2.37] [  800.0, -3.48] [ 1000.0, -4.19] [ 1500.0, -5.08]
</pre>

Those that have a contribution
<pre>
BensonThermodynamicBase:	Reference: 'Correction:  CCHPrimary(rk)-Bend: 1150.0	 Count=-2.0'
H298:   0.00 S298:  -0.09 [  300.0, -0.49] [  400.0, -1.12] [  500.0, -1.71] [  600.0, -2.18] [  800.0, -2.81] [ 1000.0, -3.18] [ 1500.0, -3.59]
BensonThermodynamicBase:	Reference: 'Correction:  CCHPrimary(tw)-Bend: 1150.0	 Count=2.0'
H298:   0.00 S298:   0.09 [  300.0,  0.49] [  400.0,  1.12] [  500.0,  1.71] [  600.0,  2.18] [  800.0,  2.81] [ 1000.0,  3.18] [ 1500.0,  3.59]
BensonThermodynamicBase:	Reference: 'Correction:  CH-Stretch-RadicalCompC.H: 3100.0	 Count=2.0'
H298:   0.00 S298:   0.00 [  300.0,  0.00] [  400.0,  0.01] [  500.0,  0.04] [  600.0,  0.13] [  800.0,  0.47] [ 1000.0,  0.93] [ 1500.0,  1.99]
BensonThermodynamicBase:	Reference: 'Correction:  CH-Stretch: 3100.0	 Count=-3.0'
H298:   0.00 S298:  -0.00 [  300.0, -0.00] [  400.0, -0.01] [  500.0, -0.06] [  600.0, -0.19] [  800.0, -0.71] [ 1000.0, -1.40] [ 1500.0, -2.99]
BensonThermodynamicBase:	Reference: 'Correction:  CHH-Bend-RadicalCompC.HH: 1450.0	 Count=1.0'
H298:   0.00 S298:   0.01 [  300.0,  0.09] [  400.0,  0.30] [  500.0,  0.55] [  600.0,  0.79] [  800.0,  1.16] [ 1000.0,  1.40] [ 1500.0,  1.69]
BensonThermodynamicBase:	Reference: 'Correction:  CHH-Bend: 1450.0	 Count=-3.0'
H298:   0.00 S298:  -0.04 [  300.0, -0.27] [  400.0, -0.89] [  500.0, -1.65] [  600.0, -2.37] [  800.0, -3.48] [ 1000.0, -4.19] [ 1500.0, -5.08]
</pre>
__JThermodynamic Contribution Summary__
| Vibration |  Count | Frequency | Entropy | Cp(300) | Cp(1500) |
| :--------------------- :| --------- | ------ | -------------|  -------------|  -------------| 
| CCHPrimary(rk)-Bend | -2 | 1150.0	  |  -0.09            | -0.49         |  -3.59 |
| CCHPrimary(tw)-Bend |  2  | 1150.0	  | 0.09              |0.49           | 3.59 |
| CH-Stretch          | -3+2=-1 |  3100.0 |  0.00-0.00=0.00   |0.00-0.00=0.00 | 1.99-2.99=-1.0 |
| CHH-Bend            | -3.0 | 1450.0	  | 0.01-0.04=-0.03   |0.09-0.27=-0.18| 1.69-5.08= -3.39 |
| Total               | -4   |            | -0.03             | -0.18         |  -4.39            |
<pre>
Element                         count   frequency
( c    /  c    /  h  )tw           2       1150
( c    /  h    /  h  )            -2       1450
( c    /  c    /  h  )rk          -2       1150
Stretch Corrections
Element                         count   frequency
( c    /  h  )                    -1       3100
</pre>

# Disassociation Energy
JThermodynamic
<pre>
BensonThermodynamicBase:	Reference: 'Disassociation Energy From: n-c3h7(*)'
H298: 100.90 S298:   0.00
</pre>
TherGas
<pre>
Disassociation:  n-c3h7(*)        100.90
</pre>

# Radial
<pre>
BensonThermodynamicBase:	Reference: 'Hydrogen Radical'
H298: -52.10 S298:   0.00
</pre>

# totals
__Enthalpy__
|                | Benson | Symmetry |Disassoc |H-Radical |  total |
|--------------- |:-------:|:------:|:------:|:------:|:------:|
| TherGas        | -25.126   | 100.90 | -52.10 | 23.674  |
| JThermodynamics| -25.02    | 100.90 | -52.10 |23.78    |
| Difference     | -0.106    |  0.0   |   0.0  |  -0.106 |

* JThermodynamics: 23.78
* TherGas:         23.68

__Entropy__
|                | Benson | Symmetry | Vibration | Spin | total |
|--------------- |:--------:|:-------:|:------:|:------:|:------:|
| TherGas        | 70.203   |  2.18  | -0.03  | 1.38    | 73.73   |
| JThermodynamics| 70.23    |  2.18  | -0.03 |  1.38    | 73.76   |
| Difference     |  0.027   |  0.00  | -0.00  | 0.0     | 0.03    |

* JThermodynamics: 73.76  (
* TherGas:         67.85  
* 67.85 -  70.23  = -2.38    
* -2.38+2.18=0.2
* -2.38+1.38= 1 
* Difference:       5.91



