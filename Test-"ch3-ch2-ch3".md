Raw output:
* [TherGas:"ch3/ch2/ch3"](TherGas:"ch3/ch2/ch3")
* [JThermodynamics:"ch3/ch2/ch3"](JThermodynamics:"ch3/ch2/ch3")


'propane',ch3/ch2/ch3, -25.12,  64.45,  17.75,  22.68,  27.05,  30.88,  37.15,  41.87   0.00,   0.00,   0.00,   0.00,   0.00,   0.00,   0.00,   0.00,   0.00

# Benson Contribution

<pre>
  1   1 1 c-(h)/3-(c)                                     0 0.0 3.0     1 1.0j73
  1   1 2  1 -10.010 1  30.290 1  7.74  9.24 10.62 12.84 14.59 14.77 17.58 0 b15
  1   5 1 c-(h)/2-(c)/2                                   0 0.0 1.0     1 1.0j73
  1   5 2  1  -5.000 1   9.650 1  5.59  7.08  8.43  9.53 11.23 12.48 14.25 0 b15

</pre>

__TherGas__
| Benson            | Count | Enthalpy | Entropy  |    Cp |
| ----------------- |:-----:|:--------:|:--------:|:-----:|
| c-(h)/3-(c)       | 2    | -20.02    | 60.58    |  15.48  |
| c-(h)/2-(c)/2     | 1    | -5.00    | 9.65   | 5.59  |
| Total             |      | -25.02   | 70.23    | 21.07   |


__JThermodynamics__
| Benson            | Count | Enthalpy | Entropy  |    Cp |
| ----------------- |:-----:|:--------:|:--------:|:-----:|
| c-(h)/3-(c)|| 2   | 2     |  20.02   | 60.58    | 15.48 |
| c-(h)/2-(c)/2     | 0.0    | -5.00    | 9.65    | 5.59   |
| Total             | 0.0    | 15.02   | 70.23    | 21.07  |
| Difference        |  0.0   |   0.0    | 0.0     |  0.0   |

They are exactly the same

# Symmetry

| Type      | TherGas | JThermodynamics | total |
|---------- |:-------:|:------:|:------:|
| Internal| 9 | 9 | 0.0 |
| External | 2 | 1 | 0.0 |
| Optical | 1 | 1 | 0.0 |

Error: External symmetry

Total contribution: Entropy = 
