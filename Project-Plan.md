## Package Development
Our first goal is to develop a package to retrieve and analyze the light curves.

### `LightCurve` Class
This class analyzes a light curve, and should contain at least the following methods.

1. `cut_eclipses`
    * Remove the eclipses from the light curve.
2. `periodogram`
    * Make a periodogram.

### `RealBinary` Class
This will create a `LightCurve` instance for a real EB system. This class will need to do the following.

1. Retrieve the EB parameters for a given KIC.
2. Retrieve the light curve for a given KIC. 

***

## Candidate Identification
Next, we will use the package to systematically search for candidate systems. We may want to write some additional code to help this process.

***

## Simulated Light Curves
We will also apply the same package to simulated light curves to test our code and to understand what types of systems we can detect. 