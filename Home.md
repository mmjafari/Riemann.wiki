Welcome to the Riemann wiki!

# list of functions included in:

## RiemannES.h
### lgamma function
Natural logarithm of Euler's Gamma function, over the entire Complex plain.
```
long double cloggamma(float complex z)
```
can be used both as R -> R and C -> C

### Error function
Complex error function (Guassian error, probability integral)
```
long double cerf(float complex z)
```
can be used both as R -> R and C -> C

### Riemann Zeta function
Euler's alternating version of Riemann zeta function. Defined for 0 < Re(s) < 1
```
long double complex aezeta(float complex s)
```
can only be used as C -> C function