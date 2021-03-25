ch2//ch/ch(.)/ch2/ch3
* [TherGas](TherGas-ch2chch.ch2ch3) -- [Vibration](Vibration-ch2chch.ch2ch3)
* [JThermodynamics](JThermodynamics-ch2chch.ch2ch3)




<pre>
BensonThermodynamicBase(Total):	Reference: 'Sum Total'
H298:  26.15 S298:  84.02 [  300.0, 27.62] [  400.0, 33.62] [  500.0, 39.03] [  600.0, 44.57] [  800.0, 51.55] [ 1000.0, 55.56] [ 1500.0, 64.25]
</pre>

# Benson Contribution

<pre>
   liste des groupes et corrections trouves :
    ------------------------------------------
    ntab   ngr   nbr   description
    ----   ---   ---   -----------
      1      8    1    c/d-(h)/2                                       
      1      9    1    c/d-(h)-(c)                                     
      1     18    1    c-(c/d)-(c)-(h)/2                               
      1      5    1    c-(h)/2-(c)/2                                   
      1      1    1    c-(h)/3-(c)                                     
  

  1   1 1 c-(h)/3-(c)                                     0 0.0 3.0     1 1.0j73
  1   1 2  1 -10.098 1  30.423 1  6.15  7.84  9.40 10.79 13.02 14.77 17.58 0 j73
  1   1 3  0 0  0  1  0  0  0  0  0  3  0  0  0  0  0  0  0  0  0  0  0  0  0j7
  1   8 1 c/d-(h)/2                                       0 0.0 1.0     1 1.0j73
  1   8 2  1   6.289 1  27.603 1  5.11  6.36  7.51  8.50 10.07 11.27 13.19 0 j73
  1   8 3  0 0  0  1  0  0  0  0  0  2  0  0  0  0  0  0  0  0  0  0  0  0  0j7
  1   9 1 c/d-(h)-(c)                                     0 0.0 1.0     1 1.0j73
  1   9 2  1   8.679 1   7.897 1  4.48  5.03  5.81  6.50  7.65  8.45  9.62 0 j73
  1   9 3  0 0  0  1  0  0  0  0  0  1  0  0  0  0  0  0  0  0  0  0  0  0  0j7
  1  18 1 c-(c/d)-(c)-(h)/2                               0 0.0 1.0     1 1.0j73
  1  18 2  1  -4.989 1   9.128 1  4.93  6.86  8.32  9.49 11.22 12.48 14.36 0 j73
  1  18 3  0 0  0  1  0  0  0  0  0  2  0  0  0  0  0  0  0  0  0  0  0  0  0j7
  1   5 1 c-(h)/2-(c)/2                                   0 0.0 1.0     1 1.0j73
  1   5 2  1  -4.930 1   9.357 1  5.47  6.95  8.25  9.35 11.07 12.34 14.25 0 j73
  1   5 3  0 0  0  1  0  0  0  0  0  2  0  0  0  0  0  0  0  0  0  0  0  0  0j7

   </pre>

__TherGas__
| Benson            | Count | Enthalpy | Entropy  |    Cp |
| ----------------- |:-----:|:--------:|:--------:|:-----:|
| c-(h)/3-(c)       | 1    | -10.098   | 30.423    | 6.15  |
| c/d-(h)/2         | 1    | 6.289     | 27.603    | 5.11  |
| c/d-(h)-(c)       | 1    | 8.679     |  7.897    | 4.48  |
| c-(c/d)-(c)-(h)/2 | 1    | -4.989    |  9.128    | 4.93  |
| c-(h)/2-(c)/2     | 1    | -4.930    |  9.357    | 5.47  |
| Total             |      | -5.049    | 84.408    | 26.14 |

  ================== bensn =====================                                
   -5.04899931       82.2250595       26.1399994       33.0400009       39.29000
  ================== bensn =====================                                

Ben - R ln 3 = 82.22505 = 80.0421
<pre>
BensonThermodynamicBase(c-(c/d)-(c)-(h)/2):	Reference: 'Benson20210129'
H298:  -5.48 S298:  13.26 [  300.0,  3.98] [  400.0,  5.00] [  500.0,  5.94] [  600.0,  6.73] [  800.0,  8.03] [ 1000.0,  8.98] [ 1500.0, 10.56]
BensonThermodynamicBase(c-(h)/2-(c)/2):	Reference: 'Benson20210129'
H298:  -5.00 S298:   9.65 [  300.0,  5.59] [  400.0,  7.08] [  500.0,  8.43] [  600.0,  9.53] [  800.0, 11.23] [ 1000.0, 12.48] [ 1500.0, 14.25]
BensonThermodynamicBase(c-(h)/3-(c)):	Reference: 'Benson20210129'
H298: -10.01 S298:  30.29 [  300.0,  7.74] [  400.0,  9.24] [  500.0, 10.62] [  600.0, 12.84] [  800.0, 14.59] [ 1000.0, 14.77] [ 1500.0, 17.58]
BensonThermodynamicBase(c/d-(h)/2):	Reference: 'Benson20210129'
H298:   5.95 S298:  27.23 [  300.0,  5.33] [  400.0,  6.46] [  500.0,  7.52] [  600.0,  8.45] [  800.0,  9.96] [ 1000.0, 11.12] [ 1500.0, 13.03]
BensonThermodynamicBase(c/d-(h)-(c)):	Reference: 'Benson20210129'
H298:   9.19 S298:   4.51 [  300.0,  5.55] [  400.0,  7.03] [  500.0,  8.29] [  600.0,  9.29] [  800.0, 10.78] [ 1000.0, 11.84] [ 1500.0, 13.41]
</pre>

__JThermodynamics__
| Benson            | Count | Enthalpy | Entropy  |    Cp |
| ----------------- |:-----:|:--------:|:--------:|:-----:|
| c-(h)/3-(c)       | 1    | -10.01   | 30.29    | 7.74  |
| c/d-(h)/2         | 1    | 5.95     | 27.23    | 5.33  |
| c/d-(h)-(c)       | 1    | 9.19     |  4.51    | 5.55  |
| c-(c/d)-(c)-(h)/2 | 1    | -5.48    |  13.26   | 3.98  |
| c-(h)/2-(c)/2     | 1    | -5.00    |  9.65    | 5.59  |
| Total             |      | -5.35    | 79.59    | 26.14 |
| Difference        |      |  0.301   |  4.818   |  0.00 |




# Symmetry

<pre>
BensonThermodynamicBase:	Reference: 'InternalSymmetry-B(B1)(B2)(B2)(B2) (3)'
H298:   0.00 S298:  -2.18

Molecule Symmetry Radical
Internal Symmetry: 3
External Symmetry: 1
Optical  Symmetry: 1
</pre>

|           | TherGas M/R| JThermodynamics M/R| total |
|---------- |:-------:|:------:|:------:|
| Internal  | 3/3       | 3    | -2.18 |
| External  | 1/1       | 1    | 0.0   |
| Optical   | 1/1       | 1    | 0.0   |

Total entropy symmetry contribution for radical -2.18


# Vibrational

## JThermodynamics 

### Those that have a contribution
<pre>
BensonThermodynamicBase:	Reference: 'Correction:  CCC-ResonantSecondaryBend: 420.0	 Count=1.0'
H298:   0.00 S298:   0.70 [  300.0,  1.43] [  400.0,  1.65] [  500.0,  1.76] [  600.0,  1.83] [  800.0,  1.89] [ 1000.0,  1.93] [ 1500.0,  1.96]
BensonThermodynamicBase:	Reference: 'Correction:  CCC-ResonantSecondaryResonantBend: 420.0	 Count=-1.0'
H298:   0.00 S298:  -0.70 [  300.0, -1.43] [  400.0, -1.65] [  500.0, -1.76] [  600.0, -1.83] [  800.0, -1.89] [ 1000.0, -1.93] [ 1500.0, -1.96]
BensonThermodynamicBase:	Reference: 'Correction:  C.C-ResonantSecondaryStretch: 1300.0	 Count=1.0'
H298:   0.00 S298:   0.02 [  300.0,  0.15] [  400.0,  0.41] [  500.0,  0.69] [  600.0,  0.93] [  800.0,  1.28] [ 1000.0,  1.49] [ 1500.0,  1.75]
BensonThermodynamicBase:	Reference: 'Correction:  CC-ResonantSecondaryStretch: 1000.0	 Count=-1.0'
H298:   0.00 S298:  -0.08 [  300.0, -0.38] [  400.0, -0.74] [  500.0, -1.04] [  600.0, -1.26] [  800.0, -1.53] [ 1000.0, -1.68] [ 1500.0, -1.84]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(op)-Bend: 700.0	 Count=2.0'
H298:   0.00 S298:   0.49 [  300.0,  1.67] [  400.0,  2.40] [  500.0,  2.86] [  600.0,  3.16] [  800.0,  3.49] [ 1000.0,  3.65] [ 1500.0,  3.83]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(op)-BendRadical.CCH: 700.0	 Count=-1.0'
H298:   0.00 S298:  -0.24 [  300.0, -0.84] [  400.0, -1.20] [  500.0, -1.43] [  600.0, -1.58] [  800.0, -1.74] [ 1000.0, -1.83] [ 1500.0, -1.91]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(rk)-Bend: 700.0	 Count=-2.0'
H298:   0.00 S298:  -0.49 [  300.0, -1.67] [  400.0, -2.40] [  500.0, -2.86] [  600.0, -3.16] [  800.0, -3.49] [ 1000.0, -3.65] [ 1500.0, -3.83]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(rk)-BendRadical.CCH: 700.0	 Count=1.0'
H298:   0.00 S298:   0.24 [  300.0,  0.84] [  400.0,  1.20] [  500.0,  1.43] [  600.0,  1.58] [  800.0,  1.74] [ 1000.0,  1.83] [ 1500.0,  1.91]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(tw)-Bend: 1150.0	 Count=-4.0'
H298:   0.00 S298:  -0.17 [  300.0, -0.98] [  400.0, -2.24] [  500.0, -3.42] [  600.0, -4.36] [  800.0, -5.63] [ 1000.0, -6.35] [ 1500.0, -7.18]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary(tw)-BendRadical.CCH: 1150.0	 Count=2.0'
H298:   0.00 S298:   0.09 [  300.0,  0.49] [  400.0,  1.12] [  500.0,  1.71] [  600.0,  2.18] [  800.0,  2.81] [ 1000.0,  3.18] [ 1500.0,  3.59]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary-Bend: 1150.0	 Count=2.0'
H298:   0.00 S298:   0.09 [  300.0,  0.49] [  400.0,  1.12] [  500.0,  1.71] [  600.0,  2.18] [  800.0,  2.81] [ 1000.0,  3.18] [ 1500.0,  3.59]
BensonThermodynamicBase:	Reference: 'Correction:  CCHSecondary-BendRadical.CCH: 1150.0	 Count=-1.0'
H298:   0.00 S298:  -0.04 [  300.0, -0.24] [  400.0, -0.56] [  500.0, -0.86] [  600.0, -1.09] [  800.0, -1.41] [ 1000.0, -1.59] [ 1500.0, -1.80]
BensonThermodynamicBase:	Reference: 'Correction:  CH-Stretch-RadicalCompC.H: 3100.0	 Count=1.0'
H298:   0.00 S298:   0.00 [  300.0,  0.00] [  400.0,  0.00] [  500.0,  0.02] [  600.0,  0.06] [  800.0,  0.24] [ 1000.0,  0.47] [ 1500.0,  1.00]
BensonThermodynamicBase:	Reference: 'Correction:  CH-Stretch: 3100.0	 Count=-2.0'
H298:   0.00 S298:  -0.00 [  300.0, -0.00] [  400.0, -0.01] [  500.0, -0.04] [  600.0, -0.13] [  800.0, -0.47] [ 1000.0, -0.93] [ 1500.0, -1.99]
BensonThermodynamicBase:	Reference: 'Correction:  CHH-Bend: 1450.0	 Count=-1.0'
H298:   0.00 S298:  -0.01 [  300.0, -0.09] [  400.0, -0.30] [  500.0, -0.55] [  600.0, -0.79] [  800.0, -1.16] [ 1000.0, -1.40] [ 1500.0, -1.69]
</pre>
__JThermodynamic Contribution Summary__
| Vibration |  Count | Frequency | Entropy | Cp(300) | Cp(1500) |
| :--------------------- :| --------- | ------ | -------------|  -------------|  -------------| 
  | CCC-ResonantSecondaryBend         | 1      |  420   |   0.70   |   1.43 |  1.96    |
  | CCHSecondary-Bend                 | 2-1   |  1150.0 |   0.04   |  0.24  |  1.80 |
  | CCHSecondary(op)-Bend:            | 2-1   |  700.0  |   0.24    | 0.84  |  1.91 |
  | CCC-ResonantSecondaryResonantBend | -1     |  420   |  -0.70   |  -1.43 | -1.96    |
  | CCHSecondary(tw)-Bend             | -4+2  |  1150.0 |  -0.09   | -0.49  | -3.59 |
  | CHH-Bend                          | -1    |  1450.0 |  -0.01   | -0.09  | -1.69 |
  | CCHSecondary(rk)-Bend             | -2+1  |  700.0  |  -0.24   | -0.84  | -1.91 |

  | CH-Stretch                        | -1    |  3100.0 |  -0.00   | -0.00  | -1.00 |
  | CC-ResonantSecondaryStretch       | -1    |  1000.0 |  -0.08   | -0.38  | -1.84 |
  | C.C-ResonantSecondaryStretch      | 1     |  1300.0 |   0.02    |  0.15  | 1.75 |
  | Total                             |       |         |  -0.12   |        |       |

<pre>
              bends             nombre   frequence  
              -----             ------   ---------  
   ( c   ./  c    /  c  )          1        420      1.43  0.89
   ( c    /  c    /  h  )          1       1150      0.24  0.05
   ( c   ./  c    /  h  )op        1        700      0.83  0.30
   ( c    /  c    /  c  )         -1        420     -1.43 -0.89
   ( c    /  c    /  h  )tw       -2       1150     -0.24 -0.05
   ( c    /  h    /  h  )         -1       1450     -0.09 -0.01
   ( c    /  c    /  h  )rk       -1        700     -0.83 -0.30


       stretches        nombre   frequence  
       ---------        ------   ---------  
   ( c    /  h  )         -1       3100 
   ( c    /  c  )         -1       1000 
   ( c   ./  c  )          1       1300 

frequence  nbr  c0v  s0v
    420      1  1.43  0.89
   1150      1  0.24  0.05
    700      1  0.83  0.30
    420     -1  1.43  0.89
   1150     -2  0.24  0.05
   1450     -1  0.09  0.01
    700     -1  0.83  0.30
Total           0.09 -0.01 
</pre>
# Torsion

<pre>
 liste des torsions,la valeur -1 indique une rotation
 les rotations sont traitees de maniere differente.
   
     rotation         modele      radical  
     --------         ------      -------  
    c    /  c            -1         157    
    c    /  c            -1          -1    

etude des torsions.
 -------------------
     frequence  nbr  c0v  s0v
 tor:          157   298.000000      0.758657753       2.13540816      -1.25511968       1.32767498    
        157      1  1.89  2.58
</pre>



# Disassociation Energy
JThermodynamic
<pre>
BensonThermodynamicBase:	Reference: 'Disassociation Energy From: ch2//ch/ch(ch3)'
H298:  83.60 S298:   0.00
</pre>
TherGas
<pre>
 Modele retenu :
 ch2//ch/ch(ch3)               83.6   1.3
 Valeur d'energie de dissociation retenue
 tab = -1 indique que le radical est tabule
     edl = 83.6   tab = -1
 </pre>

# Radial
<pre>
BensonThermodynamicBase:	Reference: 'Hydrogen Radical'
H298: -52.10 S298:   0.00
</pre>

# totals
================== bensn =====================
  -5.04899931       82.2250595       26.1399994       33.0400009       39.2900009       44.6300
__Enthalpy__
|                | Benson | Disassoc |H-Radical |  total |
|--------------- |:-------:|:------:|:------:|:------:|
| TherGas        | -5.049    | 83.6 | -52.10  |   26.451 |
| JThermodynamics| -5.35     | 83.6 | -52.10  |   26.15 |
| Difference     | -0.301    |  0.0 |   0.0   |   -0.301  |

* Value internally from TherGas: -56.0309982

* JThermodynamics:  26.15
* TherGas:          26.451 
* From TherGas: 26.45 
* 

__Entropy__
|                | Benson   | Symmetry | Vibration | Spin | total |
|--------------- |:--------:|:-------:|:-------:|:--------:|:-------:|
| JThermodynamics| 79.59    |  -2.18  |  0.14   |  1.38    |  65.453 |
| TherGas        | 84.40   |  -2.18  |  0.14   |  1.38    |  66.15  |
|TherGasoutput   | 67.650   |  0.000  |  0.00   | 1.377    | 
| Difference     |  0.303   |  0.00   |  0.00   |  0.00    |   0.303 |

<pre>
 
 ======= barpot ===========                                                    
  ds0f:entropie de rotation libre    0.00000000                                 
  qf:fonction de partition           1.25669551                                 
  isig,ired                                  1   12.1858292                     

  qf=(3.6/isig)*(ired/100.)**0.5                                                
  isig,isig1,isig2,ired                      1           1           1          
  ired                               12.1858292                                 
  v(i):barriere de potentiel de i:   3.33349991      -1.00000000      -5.0000000
  0=valeur de barriere non tabulee                                              
  1=cas de resonance                                                            
  2=rotation apparue dans le modele                                             
  3=symetrie de 6                                                               
  cas(i,2):nbre de rotations i                 1           4           4        
  ======= barpot ===========                                                    
   ---------- trrad --------                                                     
  iwgr,iwgm, r*3*alog(iwgr*1./iwgm) =          69          70  -8.57714415E-02  
  isymm,isymr,nintm, nintr           1           1           3           3      
  Spin             1.37728345                                                   
  Optical          0.00000000                                                   
  Translation     -8.57714415E-02                                               
  Symmetry         0.00000000                                                   
  Free Rotation    0.00000000                                                   
  r=               1.98699999                                                   
  internal sym             3                                                    

  external sym             1                                                    
  optical sym              1                                                    
  ---------- trad --------                                                      
                     
  ===========moldat =========                                                   
  Vibration:      (Vib)       2.45196533                                        
  Internal  Rotation (IRot)  -5.09587288                                        
  Spin+translation+optical+rotation =    1.29151201                             
  Total                      -1.35239553                                        
  ===========moldat =========                                                   


Benson:               (Ben)    82.2250595    Ben - R ln(sym)
Symmetry              (Symm)   0.0000000
Spin                  (Spin)    2.1829         R ln(3)
Translation           (Trans)  -0.131016240    3 R ln(M(R)/M(RH))
Rotation:             (Rot)    
internal rotation:    (Irot)   -5.09587288     4.67 - ln (I(OH)*I(c2h5))/I(OH)+I(c2h5)) 
Vibration             (Vib)    2.45196533 
Barrier               (Bar)                    V=1.0  1/Qf=0.165577024
Barrier               (Bar)                    V=1.0  1/Qf=0.0.165024146

Spin + translation + optical + rotation = 1.29151201

Ben        + Symm      + Spin       + Vibration   + Bar         - Irot       + trans
82.2250595  + 0.0000000 + 1.37728345 + 2.45196533  +  0.0000000 -5.09587288 + (-0.131016240) = 
82.2250595-1.35239553=80.872

S 298: 80.86 from computed output
</pre>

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




