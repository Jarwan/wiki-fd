# Orbital elements

## Summary

Parameters and set of parameters describing the instantaneous state of an object in orbit.

## Body

### Common Elements

#### Elliptic parameters

##### Semi-major axis $a$
##### Eccentricity $e$
##### Eccentricity vector $\vec{e} = (e_x,e_y)$

$$
\vec{e} = \frac{1}{\mu} \Big( (v^2 - \frac{\mu}{r})\vec{r} - (\vec{r} \cdot \vec{v})\vec{v} \Big)
$$

##### Semi-parameter $p$

$$
p = a (1-e^2)
$$

##### Semi-minor axis $b$

#### Orbital plane rotation

##### Right Ascension of Ascending Node $\Omega$

##### Inclination $i$

##### Argument of periapsis $\omega$

#### Longitude of periapsis $\tilde\omega$

$$
\tilde\omega = \Omega + \omega
$$

Only useful if $i \approx 0$.

#### True longitude of periapsis $\tilde\omega_{true}$

Useful for very low inclinations ($i\approx 0$) **but valid for any inclination**, combines $\omega$ and $\Omega$.

Angle of periapsis measured eastward from vernal equinox ($\vec{I}$ vector in geocentric coordinated system, see [Frames](articles/frames.md)).

$$
\cos{\tilde\omega_{true}} = \frac{\vec{I} \cdot \vec{e}}{\vert\vec{I}\vert \vert\vec{e}\vert}
$$

If ($e_y < 0$) then $\tilde\omega_{true} = 2\pi - \tilde\omega_{true}$

When $i\approx 0$, $\tilde\omega_{true} \approx \tilde\omega$

#### Object position in the ellipse

##### Mean anomaly $M$

##### Eccentric anomaly $E$

##### True anomaly $\nu$

##### Argument of latitude $\lambda$


### Element sets

#### Keplerian elements

$$
\{ a, e, i, \Omega, \omega, \nu \}
$$

##### Singularities

#### Circular elements

##### Singularities

#### Equinoctial elements

$$
\{ a, h_e, k_e, p_e, q_e, L_{M} \}
$$

$$
h_e = e \sin(\Omega + \omega)
$$

$$
k_e = e \cos(\Omega + \omega)
$$

$$
p_e = \tan\frac{i}{2}\sin\Omega
$$

$$
q_e = \tan\frac{i}{2}\cos\Omega
$$

Mean longitude :

$$
L_{M} = \Omega + \omega + M
$$

##### Singularities

Undefined if $i = 180°$.

#### Modified Equinoctial elements

$$
\{ p, f_{me}, g_{me}, h_{me}, k_{me}, L_\nu \}
$$

$$
f_{me} = e \cos(\Omega + \omega)
$$

$$
g_{me} = e \sin(\Omega + \omega)
$$

$$
h_{me} = \tan\frac{i}{2}\cos\Omega
$$

$$
k_{me} = \tan\frac{i}{2}\sin\Omega
$$

True longitude :

$$
L_\nu = \Omega + \omega + \nu
$$

##### Singularities

Undefined if $i = 180°$.

## See also


## Sources

- Vallado. Fundamentals of Astrodynamics and Applications Fourth Edition. §2
- [AI Solution documentation - Orbit elements types](https://ai-solutions.com/_help_Files/orbit_element_types.htm)