# Orbital elements

## Summary

Parameters and set of parameters describing the instantaneous state of an object in orbit.

## Body

### Common element sets

#### Keplerian elements

$$
\{ a, e, i, \Omega, \omega, \nu \}
$$

##### Singularities

#### Circular elements

##### Singularities

#### Equinoctial elements

##### Singularities

### Elements

#### Elliptic parameters

##### Semi-major axis $a$
##### Eccentricity $e$
##### Eccentricity vector $\vec{e} = (e_x,e_y)$
##### Semi-parameter $p$
##### Semi-minor axis $b$

#### Orbital plane rotation

##### Right Ascension of Ascending Node $\Omega$

##### Inclination $i$

##### Argument of periapsis $\omega$

#### Longitude of periapsis $\~{\omega}$

$$
\~{\omega} = \Omega + \omega
$$

Only useful if $i \approx 0$.

#### True longitude of periapsis $\~{\omega}_{true}$

Useful for very low inclinations ($i\approx 0$) **but valid for any inclination**, combines $\omega$ and $\Omega$.

Angle of periapsis measured eastward from vernal equinox ($\vec{I}$ vector in geocentric coordinated system, see [Frames](articles/frames.md)).

$$
\cos{\~{\omega}_{true}} = \frac{\vec{I} \cdot \vec{e}}{\vert\vec{I}\vert \vert\vec{e}\vert}
$$
If ($e_y < 0$) then $\~{\omega}_{true} = 2\pi - \~{\omega}_{true}$

When $i\approx 0$, $\~{\omega}_{true} \approx \~{\omega}$

#### Object position in the ellipse

##### Mean anomaly $M$

##### Eccentric anomaly $E$

##### True anomaly $\nu$

##### Argument of latitude $\lambda$


## See also


## Sources

- Vallado. Fundamentals of Astrodynamics and Applications Fourth Edition. §2