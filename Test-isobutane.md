Isobutane
* [TherGas](TherGas-isobutane)
* [JThermodynamics](JThermodynamics-isobutane)



<pre>
BensonThermodynamicBase(Total):	Reference: 'Sum Total'
H298:   9.71 S298:  85.67 [  300.0, 27.63] [  400.0, 33.33] [  500.0, 38.14] [  600.0, 45.08] [  800.0, 50.59] [ 1000.0, 51.10] [ 1500.0, 59.32]

</pre>

# Benson Contribution

<pre>
  1   1 1 c-(h)/3-(c)                                     0 0.0 3.0     1 1.0j73
  1   1 2  1 -10.098 1  30.423 1  6.15  7.84  9.40 10.79 13.02 14.77 17.58 0 j73
  1   6 1 c-(h)-(c)/3                                     0 0.0 3.0     1 1.0j73
  1   6 2  1  -0.280 1 -12.808 1  4.80  6.00  7.17  8.05  9.31 10.05 11.17 0 j73
  1   6 3  0 0  0  1  0  0  0  0  0  1  0  0  0  0  0  0  0  0  0  0  0  0  0j7
</pre>
      1      1    3    c-(h)/3-(c)                                     
      1      6    1    c-(h)-(c)/3                                     

__TherGas__
| Benson            | Count | Enthalpy | Entropy  |    Cp |
| ----------------- |:-----:|:--------:|:--------:|:-----:|
| c-(h)/3-(c)       | 3    | -30.294   |  91.269    |  18.45  |
| c-(h)-(c)/3       | 1    | -0.280    | -12.808    |  4.80   |
| Total             |      | -30.574   | 78.461     |  23.25  |

<pre>
BensonThermodynamicBase(c-(h)/3-(c)):	Reference: 'Benson20210129'
H298: -10.01 S298:  30.29 [  300.0,  7.74] [  400.0,  9.24] [  500.0, 10.62] [  600.0, 12.84] [  800.0, 14.59] [ 1000.0, 14.77] [ 1500.0, 17.58]
BensonThermodynamicBase(c-(h)-(c)/3):	Reference: 'Benson20210129'
H298:  -2.14 S298: -11.43 [  300.0,  4.90] [  400.0,  6.73] [  500.0,  8.01] [  600.0,  8.81] [  800.0,  9.87] [ 1000.0, 10.43] [ 1500.0, 11.17]
BensonThermodynamicBase(c-(h)/3-(c)):	Reference: 'Benson20210129'
H298: -10.01 S298:  30.29 [  300.0,  7.74] [  400.0,  9.24] [  500.0, 10.62] [  600.0, 12.84] [  800.0, 14.59] [ 1000.0, 14.77] [ 1500.0, 17.58]
BensonThermodynamicBase(c-(h)/3-(c)):	Reference: 'Benson20210129'
H298: -10.01 S298:  30.29 [  300.0,  7.74] [  400.0,  9.24] [  500.0, 10.62] [  600.0, 12.84] [  800.0, 14.59] [ 1000.0, 14.77] [ 1500.0, 17.58]

</pre>

__JThermodynamics__
| Benson            | Count | Enthalpy | Entropy  |    Cp |
| ----------------- |:-----:|:--------:|:--------:|:-----:|
| c-(h)/3-(c)|| 2   | 3     |  -30.03   | 90.87    | 15.48  |
| c-(h)/2-(c)/2     | 1     | -2.14    | -11.43    | 5.59   |
| Total             |       | -32.17   |  79.44    | 21.07  |
| Difference        |       |  1.596   |  0.979    |-2.18   |



# Symmetry

<pre>
BensonThermodynamicBase:	Reference: 'ExternalSymmetry-C(B1)(B1)(B1)-X (3.0)'
H298:   0.00 S298:  -2.18
BensonThermodynamicBase:	Reference: 'ExternalSymmetry-C(B1)(B2)(B2)(B2)-L (3.0)'
H298:  -0.00 S298:   2.18
BensonThermodynamicBase:	Reference: 'InternalSymmetry-B(B1)(B1)(B1) (2)'
H298:   0.00 S298:  -1.38
BensonThermodynamicBase:	Reference: 'InternalSymmetry-B(B1)(B2)(B2)(B2) (27)'
H298:   0.00 S298:  -6.55
BensonThermodynamicBase:	Reference: 'InternalSymmetry-B(B1)(B2)(B2)(B2) (27)'
H298:  -0.00 S298:   6.55

Molecule Symmetry
Internal Symmetry: 27/54
External Symmetry: 3/3
Optical  Symmetry: 1/1
</pre>

|           | TherGas M/R| JThermodynamics M/R| total |
|---------- |:-------:|:------:|:------:|
| Internal| 27/54 | 27/54      | 6.55-6.55-1.38= -1.38 |
| External | 3/3 | 3/3     | 2.18-2.18= 0.0 |
| Optical | 1/1 | 1/1     | 0.0 |

Total entropy symmetry contribution -1.38 = -1.38

# Vibrational

## JThermodynamics 

### Vibrations that cancel out
<pre>
BensonThermodynamicBase:	Reference: 'Correction:  CCHPrimary(rk)-Bend: 1150.0	 Count=-6.0'
H298:   0.00 S298:  -0.26 [  300.0, -1.47] [  400.0, -3.36] [  500.0, -5.13] [  600.0, -6.55] [  800.0, -8.44] [ 1000.0, -9.53] [ 1500.0,-10.78]
BensonThermodynamicBase:	Reference: 'Correction:  CCHPrimary(rk)-BendRadical.CCH: 1150.0	 Count=6.0'
H298:   0.00 S298:   0.26 [  300.0,  1.47] [  400.0,  3.36] [  500.0,  5.13] [  600.0,  6.55] [  800.0,  8.44] [ 1000.0,  9.53] [ 1500.0, 10.78]
BensonThermodynamicBase:	Reference: 'Correction:  CCHPrimary(tw)-Bend: 1150.0	 Count=6.0'
H298:   0.00 S298:   0.26 [  300.0,  1.47] [  400.0,  3.36] [  500.0,  5.13] [  600.0,  6.55] [  800.0,  8.44] [ 1000.0,  9.53] [ 1500.0, 10.78]
BensonThermodynamicBase:	Reference: 'Correction:  CCHPrimary(tw)-BendRadical.CCH: 1150.0	 Count=-6.0'
H298:   0.00 S298:  -0.26 [  300.0, -1.47] [  400.0, -3.36] [  500.0, -5.13] [  600.0, -6.55] [  800.0, -8.44] [ 1000.0, -9.53] [ 1500.0,-10.78]

</pre>

Those that have a contribution
<pre>
BensonThermodynamicBase:	Reference: 'Correction:  CCHTertiary-Bend: 1150.0	 Count=-2.0'
H298:   0.00 S298:  -0.09 [  300.0, -0.49] [  400.0, -1.12] [  500.0, -1.71] [  600.0, -2.18] [  800.0, -2.81] [ 1000.0, -3.18] [ 1500.0, -3.59]
BensonThermodynamicBase:	Reference: 'Correction:  CH-Stretch: 3100.0	 Count=-1.0'
H298:   0.00 S298:  -0.00 [  300.0, -0.00] [  400.0, -0.00] [  500.0, -0.02] [  600.0, -0.06] [  800.0, -0.24] [ 1000.0, -0.47] [ 1500.0, -1.00]

</pre>
__JThermodynamic Contribution Summary__
| Vibration |  Count | Frequency | Entropy | Cp(300) | Cp(1500) |
| :--------------------- :| --------- | ------ | -------------|  -------------|  -------------| 
| CH-Stretch          | -1 |  3100.0 | -0.00    | -0.00 | -1.00 |
| CCHTertiary-Bend    | -2 |  1150.0 |  -0.09   | -0.49 | -3.59 |
| Total               |    |         | -0.09    | -0.49 | -4.59 |
<pre>
             bends             nombre   frequence  
              -----             ------   ---------  
   ( c    /  c    /  h  )         -2       1150     

       stretches        nombre   frequence  
       ---------        ------   ---------  
   ( c    /  h  )         -1       3100 

</pre>

# Disassociation Energy
JThermodynamic
<pre>
BensonThermodynamicBase:	Reference: 'Disassociation Energy From: t-c4h9(*)'
H298:  95.60 S298:   0.00
</pre>
TherGas
<pre>
Modele retenu :
 t-c4h9(*)                     95.6   2.0
 Valeur d'energie de dissociation retenue
 tab = -1 indique que le radical est tabule
     edl = 95.6   tab = -1
</pre>

# Radial
<pre>
BensonThermodynamicBase:	Reference: 'Hydrogen Radical'
H298: -52.10 S298:   0.00
</pre>
# Steric
<pre>
BensonThermodynamicBase(r ch3 tertiary):	Reference: 'Steric'
H298:  -0.54 S298:   0.00
BensonThermodynamicBase(r ch3 tertiary):	Reference: 'Steric'
H298:  -0.54 S298:   0.00
BensonThermodynamicBase(r ch3 tertiary):	Reference: 'Steric'
H298:  -0.54 S298:   0.00

    12      1    3    CH3 correction pour C tertiaire       
</pre>

Contribution: 3*(-0.54) = 1.62

# totals
__Enthalpy__
|                | Benson |Disassoc |H-Radical |  Steric |total |
|--------------- |:-------:|:------:|:------:|:------:|:------:|
| TherGas        | -30.574   | 95.6  | -52.10 | 1.62   | 14.546 |
| JThermodynamics| -32.17    | 95.6  | -52.10 | 1.62   |   |
| Difference     | -1.596    |  0.0   |   0.0  |  0.0  | -1.596 |

* JThermodynamics: 23.78
* TherGas:         23.68
* 19.36

__Entropy__
|                | Benson | RH sym | Symmetry | Vibration | Spin | total |
|--------------- |:--------:|:-------:|:-------:|:------:|:------:|:------:|
| TherGas        | 78.461  | -8.73  |  -1.38  | -0.09  | 1.38     |  69.641 |
| JThermodynamics| 79.44   | -8.73  |  -1.38  | -0.09  |  1.38    |  70.63 |
| Difference     | 0.979   |  0.00  |  0.00  | -0.00  | 0.0      | 0.979   |

* JThermodynamics: 70.63
* TherGas: 69.641   
* 
* TherGas(calc) - TherGas(from program) =  69.641 -  74.22  = -4.579
From p47 of thesis: 
     Rotation: 3(1.5)=4.5
     Translation 3rln(m(r.)/m(rh)) = 3*R*ln(57/58) = 0.103




