Isobutane
* [TherGas](TherGas-2-propyl)  [(Vibrations) ](TherGas-2-propy-vib)
* [JThermodynamics](JThermodynamics-2-propyl)



<pre>
BensonThermodynamicBase(Total):	Reference: 'Sum Total'
H298:  21.38 S298:  65.81 [  300.0, 20.73] [  400.0, 24.70] [  500.0, 28.25] [  600.0, 33.27] [  800.0, 37.61] [ 1000.0, 38.57] [ 1500.0, 44.92]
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
| c-(h)/2-(c)/2     | 1    | -4.93      | 9.357     | 5.47  |
| Total             |      | -25.126    | 70.203    |  17.77  |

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
| c-(h)/3-(c)       | 2     |  -20.02   | 60.58    | 15.48 |
| c-(h)/2-(c)/2     | 0.0    | -5.00    | 9.65    | 5.59   |
| Total             | 0.0    | -25.02   | 70.23    | 21.07  |
| Difference        |  0.0   |  -0.106  | 0.027     |  -3.3   |




# Symmetry

<pre>
BensonThermodynamicBase:	Reference: 'ExternalSymmetry-C(B1)(B2)(B2)-L (2.0)'
H298:   0.00 S298:  -1.38
BensonThermodynamicBase:	Reference: 'Hydrogen Radical'
H298: -52.10 S298:   0.00
BensonThermodynamicBase:	Reference: 'InternalSymmetry-B(B1)(B2)(B2)(B2) (9)'
H298:   0.00 S298:  -4.36
BensonThermodynamicBase:	Reference: 'Spin Contribution: Rln(2) = (1.98587755)*(0.6931471805599453)'
H298:   0.00 S298:   1.38

Molecule Symmetry
Internal Symmetry: 9
External Symmetry: 2
Optical  Symmetry: 1
</pre>

|           | TherGas M/R| JThermodynamics M/R| total |
|---------- |:-------:|:------:|:------:|
| Internal| 9 | 9      | -4.36 |
| External | 2 | 2     | 1.38 |
| Optical | 1 | 1     | 0.0 |

Total entropy symmetry contribution -2.98

# Vibrational

## JThermodynamics 

### Vibrations that cancel out
<pre>
BensonThermodynamicBase:	Reference: 'Correction:  CCHPrimary(rk)-Bend: 1150.0	 Count=-4.0'
H298:   0.00 S298:  -0.17 [  300.0, -0.98] [  400.0, -2.24] [  500.0, -3.42] [  600.0, -4.36] [  800.0, -5.63] [ 1000.0, -6.35] [ 1500.0, -7.18]
BensonThermodynamicBase:	Reference: 'Correction:  CCHPrimary(rk)-BendRadical.CCH: 1150.0	 Count=4.0'
H298:   0.00 S298:   0.17 [  300.0,  0.98] [  400.0,  2.24] [  500.0,  3.42] [  600.0,  4.36] [  800.0,  5.63] [ 1000.0,  6.35] [ 1500.0,  7.18]
BensonThermodynamicBase:	Reference: 'Correction:  CCHPrimary(tw)-Bend: 1150.0	 Count=4.0'
H298:   0.00 S298:   0.17 [  300.0,  0.98] [  400.0,  2.24] [  500.0,  3.42] [  600.0,  4.36] [  800.0,  5.63] [ 1000.0,  6.35] [ 1500.0,  7.18]
BensonThermodynamicBase:	Reference: 'Correction:  CCHPrimary(tw)-BendRadical.CCH: 1150.0	 Count=-4.0'
H298:   0.00 S298:  -0.17 [  300.0, -0.98] [  400.0, -2.24] [  500.0, -3.42] [  600.0, -4.36] [  800.0, -5.63] [ 1000.0, -6.35] [ 1500.0, -7.18]

</pre>

Those that have a contribution
<pre>
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(tw)-Bend: 1150.0	 Count=-2.0'
H298:   0.00 S298:  -0.09 [  300.0, -0.49] [  400.0, -1.12] [  500.0, -1.71] [  600.0, -2.18] [  800.0, -2.81] [ 1000.0, -3.18] [ 1500.0, -3.59]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary-Bend: 1150.0	 Count=1.0'
H298:   0.00 S298:   0.04 [  300.0,  0.24] [  400.0,  0.56] [  500.0,  0.86] [  600.0,  1.09] [  800.0,  1.41] [ 1000.0,  1.59] [ 1500.0,  1.80]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(op)-Bend: 700.0	 Count=1.0'
H298:   0.00 S298:   0.24 [  300.0,  0.84] [  400.0,  1.20] [  500.0,  1.43] [  600.0,  1.58] [  800.0,  1.74] [ 1000.0,  1.83] [ 1500.0,  1.91]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(rk)-Bend: 700.0	 Count=-1.0'
H298:   0.00 S298:  -0.24 [  300.0, -0.84] [  400.0, -1.20] [  500.0, -1.43] [  600.0, -1.58] [  800.0, -1.74] [ 1000.0, -1.83] [ 1500.0, -1.91]
ensonThermodynamicBase:	Reference: 'Correction:  CH-Stretch-RadicalCompC.H: 3100.0	 Count=1.0'
H298:   0.00 S298:   0.00 [  300.0,  0.00] [  400.0,  0.00] [  500.0,  0.02] [  600.0,  0.06] [  800.0,  0.24] [ 1000.0,  0.47] [ 1500.0,  1.00]
BensonThermodynamicBase:	Reference: 'Correction:  CH-Stretch: 3100.0	 Count=-2.0'
H298:   0.00 S298:  -0.00 [  300.0, -0.00] [  400.0, -0.01] [  500.0, -0.04] [  600.0, -0.13] [  800.0, -0.47] [ 1000.0, -0.93] [ 1500.0, -1.99]
BensonThermodynamicBase:	Reference: 'Correction:  CHH-Bend: 1450.0	 Count=-1.0'
H298:   0.00 S298:  -0.01 [  300.0, -0.09] [  400.0, -0.30] [  500.0, -0.55] [  600.0, -0.79] [  800.0, -1.16] [ 1000.0, -1.40] [ 1500.0, -1.69]
</pre>
__JThermodynamic Contribution Summary__
| Vibration |  Count | Frequency | Entropy | Cp(300) | Cp(1500) |
| :--------------------------- :| ---- | ------- | -------------|  -------------|  -------------| 
| CCHSecondary-Bend             | 1    |  1150.0 |  0.04   | 0.24  | 1.80 |
| CCHSecondary(op)-Bend         | 1    |  700.   |  0.24   | 0.24  | 1.80 |
| CCHSecondary(tw)-Bend         | -2   |  1150.0 | -0.09   | -0.49 | -3.59 |
| CHH-Bend                      | -1   | 1450.0  | -0.01   | -0.09 | -1.69 |
| CCHSecondary(rk)-Bend         | -1   |  700.0  | -0.24   | -0.84 | -1.91 |
| CH-Stretch                    | -2+1 |  700.0  | -0.00   | -0.84 | -1.91 |
| Total                         |      |         | -0.06   | -1.78 | -5.47 |

<pre>
              bends             nombre   frequence  
              -----             ------   ---------  
   ( c    /  c    /  h  )          1       1150     
   ( c    /  c    /  h  )op        1        700     
   ( c    /  c    /  h  )tw       -2       1150     
   ( c    /  h    /  h  )         -1       1450     
   ( c    /  c    /  h  )rk       -1        700     


       stretches        nombre   frequence  
       ---------        ------   ---------  
   ( c    /  h  )         -1       3100 

</pre>

# Disassociation Energy
JThermodynamic
<pre>
BensonThermodynamicBase:	Reference: 'Disassociation Energy From: i-c3h7(*)'
H298:  98.50 S298:   0.00
</pre>
TherGas
<pre>
 Modele retenu :
 i-c3h7(*)                     98.5   1.0
 Valeur d'energie de dissociation retenue
 tab = -1 indique que le radical est tabule
     edl = 98.5   tab = -1
</pre>

# Radial
<pre>
BensonThermodynamicBase:	Reference: 'Hydrogen Radical'
H298: -52.10 S298:   0.00
</pre>

# totals
__Enthalpy__
|                | Benson | Disassoc |H-Radical |  total |
|--------------- |:-------:|:------:|:------:|:------:|
| TherGas        | -25.126   | 98.5 | -52.10  | 21.274   |
| JThermodynamics| -25.02    | 98.5 | -52.10  | 21.38    |
| Difference     | -0.106    |  0.0   |   0.0 |  -0.106  |

* JThermodynamics: 21.38
* TherGas:         21.274
* 21.28

__Entropy__
|                | Benson   | Symmetry| Vibration |Translation| Spin   | total |
|--------------- |:--------:|:-------:|:---------:|:---------:|:------:|:------:|
| JThermodynamics| 70.230   |  -5.7431 | -0.06     |  -0.137040392   |   1.37728345    |  65.667 |
| TherGas        | 70.203   |  -5.7431| -0.06     | -0.137040392   |  1.37728345     |  65.64 |
| Difference     |  0.027   |  0.00   |  0.00     |  0.00    |  0.00    | 0.027   |

* JThermodynamics: 66.85 
* TherGas: 66.63   
* 
* TherGas(calc) - TherGas(from program) =  66.823 -  66.63  = 0.193

<pre>
Benson:               (Ben)    64.4598312      Benson - 2 ln(symmetry) = 70.262 - 5.803
Symmetry              (Symm)    0.0000000      
Spin                  (Spin)    1.37728345     R ln(2)
Translation           (Trans)  -0.137040392    3 R ln(M(R)/M(RH))
Rotation:             (Rot)     0.00000000
internal rotation:    (Irot)    0.00000000     4.67 - ln (I(OH)*I(c2h5))/I(OH)+I(c2h5)) 
Vibration             (Vib)     -0.0690606 
Barrier               (Bar)     1.000000000    V=1.0  1/Qf=0.165577024
Barrier               (Bar)     0.303271294    V=1.0  1/Qf=0.0.165024146

Ben        + Symm      + Spin       + Vibration   + Bar         - Irot       + trans
64.4598312 + 0.0000000 + 1.37728345 - 0.0.069060  + 1.000000000 - 0.00000000 + (-0.137040392) = 66.6310

</pre>

3 R ln(RH/R.) = 3 (1.98) ln(43.1/44.1) = 0.136 

0.193-0.136= 0.057

__Cp300__
|                | Benson | 
|--------------- |:--------:|
| JThermodynamics| 21.07    |
| TherGas        | 17.77    |
| Difference     |  3.3   | 
* TherGas(calc) - TherGas(from program) =  17.77 - 17.31   = 0.46

__Cp1500__
|                | Benson | 
|--------------- |:--------:|
| JThermodynamics| 44.92    |
| TherGas        | 44.92    |
| Difference     |  0.000   | 
* TherGas(calc) - TherGas(from program) =  44.92 - 44.52   = 0.40




