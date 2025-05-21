The Signal Processing utilities are within the `sigproc` namespace and can be found [here](https://github.com/nmcl-marquette/matlab-utils-sigproc).

## Features


## Installation
Here is how to install this namespace and add it to your MATLAB path.

In MATLAB, change your current directory to a folder that you would like to save the source code.
```MATLAB
cd "MyPathToStuff/matlab-utils"
```
Using git, clone the util repository:
```MATLAB
!git clone https://github.com/nmcl-marquette/matlab-utils-sigproc.git
```
This will add this repo as its own folder `matlab-utils-sigproc` to the `matlab-utils` folder.
Lastly, add this namespace to the MATLAB path:
```MATLAB
some code
```
To use this namespace, you can either import the namespace resources or explicitly use the namespace resources:
```MATLAB
% Import the namespace:
import sigproc

% OR use function/classes directly with dot notation:
data = sigproc.filter(rawdata);
```

# Time-Series Analysis
These tools can be used for time-domain signal processing.


# Frequency Analysis
These tools are used for frequency analysis.

