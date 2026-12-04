# Two-Lines Elements (TLE)

## Summary

Orbital description used by Space-Track

## Body

### TLE format

| 1 | Satellite number |   Classification  | Launch year (last two digits) | Launch number of the year |    Piece of the launch    | Epoch year last two digits | Epoch day (decimal, fraction of day) | First time derivative of mean motion | Second time derivative of mean motion | BStar drag term | Ephemeris type | Element number | Checksum |
|:-:|:----------------:|:-----------------:|:-----------------------------:|:-------------------------:|:-------------------------:|:--------------------------:|:------------------------------------:|:------------------------------------:|---------------------------------------|-----------------|----------------|----------------|----------|
| 2 | Satellite number | Inclination (deg) |           RAAN (deg)          |        Eccentricity       | Argument of perigee (deg) |     Mean anomaly (deg)     |         Mean motion (rev/day)        |          Rev number at epoch         | Checksum                              |                 |                |                |          |

### First time derivative of mean motion

### Second time derivative of mean motion

### B star

$$
B^* = \frac{1}{2} \frac{C_D A}{m} \rho_0
$$

Where :

* $\rho_0$ atmospheric density at perigee $(kg.m^{-3})$
* $C_d$ drag coefficient (unitless)
* $A$ cross-section area ($m^3$)
* $m$ mass ($kg$)

## See also
- [Orbital elements](orbital_elements.md)

## Sources

- Vallado. Fundamentals of Astrodynamics and Applications Fourth Edition. §9.3
- [Celestrak documentation](https://celestrak.org/NORAD/documentation/tle-fmt.php)