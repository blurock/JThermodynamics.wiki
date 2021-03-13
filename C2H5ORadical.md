Isobutane
* [TherGas](TherGas-CH5ORadical)
* [JThermodynamics](JThermodynamics-CH5ORadical)



<pre>
BensonThermodynamicBase(Total):	Reference: 'Sum Total'
H298:  -4.03 S298:  68.69 [  300.0, 16.68] [  400.0, 20.22] [  500.0, 22.92] [  600.0, 26.62] [  800.0, 30.36] [ 1000.0, 31.95] [ 1500.0, 36.84]
</pre>

# Benson Contribution

<pre>
 liste des groupes et corrections trouves :
    ------------------------------------------
    ntab   ngr   nbr   description
    ----   ---   ---   -----------
      1      1    1    c-(h)/3-(c)                                     
      2     50    1    c-(o)-(c)-(h)/2                                 
      2     29    1    o-(c)-(h)                                       
  

  1   1 1 c-(h)/3-(c)                                     0 0.0 3.0     1 1.0j73
  1   1 2  1 -10.098 1  30.423 1  6.15  7.84  9.40 10.79 13.02 14.77 17.58 0 j73
  1   1 3  0 0  0  1  0  0  0  0  0  3  0  0  0  0  0  0  0  0  0  0  0  0  0j7
  2  50 1 c-(o)-(c)-(h)/2                                 0 0.0 1.0     1 1.0j73
  2  50 2 20  -7.861 1  10.378 1  4.86  6.85  8.30  9.43 11.11 12.33 14.60 0 j73
  2  50 3  0 0  0  1  0  0  0  0  0  2  0  0  0  0  0  0  0  0  0  0  0  0  0j7
  2  29 1 o-(c)-(h)                                       0 0.0 1.0     1 1.0j73
  2  29 2  1 -38.072 1  29.032 1  4.34  4.45  4.82  5.23  6.02  6.61  8.04 0 j73
  2  29 3  0 0  0  0  0  0  0  0  0  1  0  0  0  1  0  0  0  0  0  0  0  0  0j7
   </pre>

__TherGas__
| Benson            | Count | Enthalpy | Entropy  |    Cp |
| ----------------- |:-----:|:--------:|:--------:|:-----:|
| c-(h)/3-(c)       | 1    | -10.098    | 30.423    |  6.15  |
| c-(o)-(c)-(h)/2   | 1    | -7.861     | 10.378     | 4.86  |
| o-(c)-(h)         | 1    | -38.072    | 29.032     | 4.34  |
| Total             |      | -56.031    | 69.833    |  15.35  |

<pre>
BensonThermodynamicBase(c-(h)/3-(c)):	Reference: 'Benson20210129'
H298: -10.01 S298:  30.29 [  300.0,  7.74] [  400.0,  9.24] [  500.0, 10.62] [  600.0, 12.84] [  800.0, 14.59] [ 1000.0, 14.77] [ 1500.0, 17.58]
BensonThermodynamicBase(c-(o)-(c)-(h)/2):	Reference: 'Benson20210129'
H298:  -8.02 S298:   9.15 [  300.0,  4.55] [  400.0,  6.60] [  500.0,  8.30] [  600.0,  9.53] [  800.0, 10.91] [ 1000.0, 11.95] [ 1500.0, 14.60]
BensonThermodynamicBase(o-(c)-(h)):	Reference: 'Benson20210129'
H298: -38.10 S298:  30.09 [  300.0,  4.60] [  400.0,  4.89] [  500.0,  4.82] [  600.0,  5.35] [  800.0,  6.46] [ 1000.0,  7.25] [ 1500.0,  7.44]
</pre>

__JThermodynamics__
| Benson            | Count | Enthalpy | Entropy  |    Cp |
| ----------------- |:-----:|:--------:|:--------:|:-----:|
| c-(h)/3-(c)       | 1    |  -10.01  | 30.29     | 7.74 |
| c-(o)-(c)-(h)/2   | 1    | -8.02    | 9.15      | 4.55   |
| o-(c)-(h)         | 1    | -38.10   | 30.09     | 4.60   |
| Total             | 1    | -56.22   | 69.53     | 16.89  |
| Difference        |      |  -0.189  | 0.303     |  -1.59 |




# Symmetry

<pre>
BensonThermodynamicBase:	Reference: 'InternalSymmetry-B(B1)(B2)(B2)(B2) (3)'
H298:   0.00 S298:  -2.18

Molecule Symmetry
Internal Symmetry: 3
External Symmetry: 1
Optical  Symmetry: 1
</pre>

|           | TherGas M/R| JThermodynamics M/R| total |
|---------- |:-------:|:------:|:------:|
| Internal| 3 | 3      | -2.18 |
| External | 1 | 1     | 1.38 |
| Optical | 1 | 1      | 0.0 |

Total entropy symmetry contribution -2.18

# Vibrational

## JThermodynamics 

### Vibrations that cancel out
<pre>

</pre>

Those that have a contribution
<pre>
BensonThermodynamicBase:	Reference: 'Correction:  COH-Bend: 1200.0	 Count=-1.0'
H298:   0.00 S298:  -0.04 [  300.0, -0.21] [  400.0, -0.51] [  500.0, -0.80] [  600.0, -1.04] [  800.0, -1.37] [ 1000.0, -1.56] [ 1500.0, -1.78]
BensonThermodynamicBase:	Reference: 'Correction:  OH-StretchOnCarbon: 3100.0	 Count=-1.0'
H298:   0.00 S298:  -0.00 [  300.0, -0.00] [  400.0, -0.00] [  500.0, -0.02] [  600.0, -0.06] [  800.0, -0.24] [ 1000.0, -0.47] [ 1500.0, -1.00]
</pre>
__JThermodynamic Contribution Summary__
| Vibration |  Count | Frequency | Entropy | Cp(300) | Cp(1500) |
| :--------------------- :| --------- | ------ | -------------|  -------------|  -------------| 
| COH-Bend                      | -1    |  1200.0 |  -0.04   | -0.21  | -1.78 |
| OH-StretchOnCarbon            | -1    |  3100.0 |  -0.00   | -0.00  | -1.00 |
| Total                         |       |         |  -0.04   | -0.21  | -2.78 |

<pre>
liste des vibrations qui apparaissent par difference avec la molecule modele.
 ----------------------------------------------------------------------------


              bends             nombre   frequence  
              -----             ------   ---------  
   ( o    /  c    /  h  )         -1       1200     


       stretches        nombre   frequence  
       ---------        ------   ---------  
   ( o    /  h  )         -1       3100 

</pre>
# Torsion

<pre>
 liste des torsions,la valeur -1 indique une rotation
 les rotations sont traitees de maniere differente.
   
     rotation         modele      radical  
     --------         ------      -------  
    o    /  c            -1           0    

</pre>



# Disassociation Energy
JThermodynamic
<pre>
BensonThermodynamicBase:	Reference: 'Disassociation Energy From: o/c2h5'
H298: 104.20 S298:   0.00
</pre>
TherGas
<pre>
Modele retenu :
 o/c2h5                       104.2   1.0
 Valeur d'energie de dissociation retenue
 tab = -1 indique que le radical est tabule
     edl =104.2   tab = -1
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
| TherGas        | -56.031   | 98.5 | -52.10  | -9.631   |
| JThermodynamics| -56.22    | 98.5 | -52.10  | -9.82    |
| Difference     | -0.189    |  0.0 |   0.0   |  -0.189  |

* Value internally from TherGas: -56.0309982

* JThermodynamics:  -4.03
* TherGas:          -3.93
* -4.03-(-3.93)= 0.1

__Entropy__
|                | Benson   | Symmetry | Vibration | Spin | total |
|--------------- |:--------:|:-------:|:-------:|:--------:|:-------:|
| JThermodynamics| 69.53    |  -2.98  | -0.04   |  1.38    |  65.453 |
| TherGas        | 69.833   |  -2.98  | -0.04   |  1.38    | 66.15   |
|TherGasoutput   | 67.650   |  0.000  |  0.00   | 1.377    | 
| Difference     |  0.303   |  0.00   |  0.00   |  0.00    |   0.303 |

<pre>
================== bensn =====================                                
   -56.0309982       67.6500549       15.3500004       19.1399994       22.52000
  ================== bensn =====================                                
 
 ======= barpot ===========                                                    
  ds0f:entropie de rotation libre    0.00000000                                 
  qf:fonction de partition          0.349858016                                 
  isig,ired                                  1  0.944449365                     
  qf=(3.6/isig)*(ired/100.)**0.5                                                
  isig,isig1,isig2,ired                      1           1           1          
  ired                              0.944449365                                 
  v(i):barriere de potentiel de i:   1.00000000       0.00000000       0.0000000
  0=valeur de barriere non tabulee                                              
  1=cas de resonance                                                            
  2=rotation apparue dans le modele                                             
  3=symetrie de 6                                                               
  cas(i,2):nbre de rotations i                 2           0           0        
  ======= barpot ===========                                                    
  ---------- trrad --------                                                     
  iwgr,iwgm, 3*alog(iwgr*1./iwgm) =          45          46  -6.59367070E-02    
  isymm,isymr,nintm, nintr           1           1           3           3      

  Spin           0.693147182       1.37728345                                   
  Optical         0.00000000       0.00000000                                   
  Translation    -6.59367070E-02 -0.131016240                                   
  Symmetry        0.00000000       0.00000000                                   
  Symmetry(RH/R)+Translation+Optical(R/RH)   0.627210498                        
  (entropie de rotation libre) ds0f=          0.00000000                        
  r=                                          1.98699999                        
  R*(Symmetry(RH/R)+Trans+Opt(R/RH))+Rotation                                   
  ds0c=r*ds0c+ds0f=    1.24626720                                               
  fonction de partition (qf) =   0.349858016                                    
  entropie de rotation libre (s0f) =    4.61284685 
===========moldat =========                                                   
  ds0r(nel)=ds0c(nel)+ds0v+ds0b                                                 
  ds0r,ds0c,ds0v,ds0b  -3.10101008       5.00142806E-26   1.24626720      -4.107
  ===========moldat =========                                                   
                               
</pre>
<pre>
3 R ln (MR./MRH) = 3/2 * (1.987) ln(17/18) = 3/2 * (1.987) (0.05716) = 3/2 * (.11357) 

Value internally from TherGas: 67.6500549
Difference from final value:  67.6500549 - 64.54 = -3.11

  Spin          1.37728345                                   
  Optical       0.00000000                                   
  Translation  -0.131016240 
  Rotation:     0.00000000  
  Sum:          1.24626720

3.11 +1.246= 4.356
==========================

s0f= 4.67 - ln (I(OH)*I(c2h5))/I(OH)+I(c2h5))
Table A.18
I(OH) = 1.0
I(c2h5)= 17
4.67-4.61284685= 0.057153
ln (I(OH)*I(c2h5))/I(OH)+I(c2h5)) = ln(1*17/(1+17)) = ln (0.944449365) = 0.05716
barpot: s0f=4.67+alog(ired)   0.944449365       4.61284685 
==========================
Table A.18
∞-OH     Qf(300) = 6.2    S(300)=4.6
Irot
==========================
table A.19   
ch3--oh   V=1.1
V=1  V/RT=1000/(300)(2)=1.6  1/Qf=0.16

qf:fonction de partition          0.349858016                                 
isig,ired                         1  0.944449365   
                  

qfinv=1/qftk
1/6.03948 = 0.165577024
calscp:v(i,mol),qfinv,ds   1.00000000      0.165577024      0.306648940 
qf:fonction de partition          0.349858016
1/qf=2.8


From Program: 
qf=(3.6/isig)*(ired/100.)**0.5           0.349858016
qftk=qf*(temp**0.5)                      6.03948
Qf(300)    6.2        table A.18
1/Qf = 

Benson:               (Ben)    67.6500549      Benson - 2 ln(symmetry)
Symmetry              (Symm)    0.0000000
Spin                  (Spin)    1.37728345     R ln(2)
Translation           (Trans)  -0.131016240    3 R ln(M(R)/M(RH))
Rotation:             (Rot)     0.00000000
internal rotation:    (Irot)    4.61284685     4.67 - ln (I(OH)*I(c2h5))/I(OH)+I(c2h5)) 
Vibration             (Vib)     0.0424609147  
Barrier               (Bar)     0.306648940    V=1.0  1/Qf=0.165577024
Barrier               (Bar)     0.303271294    V=1.0  1/Qf=0.0.165024146

Ben        + Symm      + Spin       + Vibration   + Bar         - Irot       + trans
67.6500549 + 0.0000000 + 1.37728345 + 0.04246091  + 0.306648940 - 4.61284685 + (-0.131016240) = 64.6325
67.6500549 + 0.0000000 + 1.37728345 + 0.04246091  + 0.303271294 - 4.61284685 + (-0.131016240) = 

ds0r,ds0c,ds0v,ds0b                                                           
   -3.10576916       1.24626720      -4.24609147E-02  -4.30957556 
1.24626 = Spin + translation + optical + rotation
-4.24609147E-02 = vibration
-4.30957556 = Bar + Irot
67.6500549-3.10576916 = 64.544285
</pre>

* JThermodynamics: 68.69 
* TherGas:  64.54   
* 
* TherGas(calc) - TherGas(from program) =  66.15 -  64.54  = 1.61
* 3 R ln(RH/R.) = 3 (1.9872) ln(45.07/46.07) = -0.130 
* 66.15 - 0.130 = 66.02
* 66.02 - 64.54 = 1.48


From p48 from thesis
Sr = 67.5 (tabulated ch2h5oh) + Rln(2/3) + Rln2 -4.3 + 3 R ln(45/46)

HO-inf: 4.6 cal/mol/K
Barrier = ho-ch3 V=1 kcal/mol from Table A-19
V/RT = 1000/2x300 = 1.6 = Sf-Sh = 0.3 cal/mol   value of 1/Qf (Table 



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




