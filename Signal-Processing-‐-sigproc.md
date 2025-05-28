This is the Signal Processing MATLAB namespace. MATLAB namespaces are groups of functions.\
The Signal Processing utilities are within the `sigproc` namespace and can be found [here](https://github.com/nmcl-marquette/matlab-utils-sigproc).

## Features


## Installation and Updating

### Downloading
There are several ways to download this utility:
* Download a .zip and use as a regular set of source code. This can be done from the repo's page.
* Clone the repo with git. This allows you to easily download updates using `git pull`.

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
* Temporarily add the namespace to the path. This is reset when MATLAB restarts.
```MATLAB
addpath("MyPathToStuff/matlab-utils/matlab-utils-sigproc")
```
* Save this to your persistent MATLAB path:
```matlab
savepath("MyPathToStuff/matlab-utils/matlab-utils-sigproc")
```

### Updating
If you cloned the repository, you can use git to pull the latest updates. CD into the `matlab-utils-sigproc` folder and run:
```matlab
!git pull
```

## Usage
To use this namespace, you can either import the namespace resources or explicitly use the namespace resources:
```MATLAB
% Import the namespace:
import sigproc

% OR use function/classes directly with dot notation:
data = sigproc.filter(rawdata);
```

## Help
All functions include docstrings. You can use MATLAB's built-in doc viewer: `doc`
```matlab
doc sigproc.subsig
```

# Functions

- [`subsig`](https://github.com/nmcl-marquette/matlab-utils-sigproc/blob/main/%2Bsigproc/subsig.m) Extracts multiple equal-length signals from a larger signal.
- [`multiFFT`](https://github.com/nmcl-marquette/matlab-utils-sigproc/blob/main/%2Bsigproc/multiFFT.m) Performs single-sided FFTs on multiple equal-length signals.

# Classes


