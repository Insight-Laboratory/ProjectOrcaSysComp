# Project ORCA System Composer Architecture Repository

## Overview

This repository contains the System Composer architecture models, requirements, and supporting artifacts for Project ORCA.

Primary repository contents include:

- `BIP_UPRxMorganState.slx` - Main System Composer architecture model
- `BIP_UPRxMorganStateSystemRequirements.slreqx` - Requirements Toolbox requirements set
- `GeneralStereotypes.xml` - System Composer stereotype definitions
- `ProjectOrcaSystemArch_Complete.pdf` - Architecture documentation export
- Supporting documentation and configuration files

---

# Software Requirements

## Required

- MATLAB R2025a
- System Composer
- Requirements Toolbox

## Recommended

- Simulink
- Simulink Check
- Model Verification and Validation products (if used by project workflows)
- Git

---

# Clone the Repository

```bash
git clone https://github.com/Insight-Laboratory/ProjectOrcaSysComp.git
cd ProjectOrcaSysComp
```

Alternatively, download the repository ZIP directly from GitHub and extract it to a local workspace.

---

# MATLAB Product Verification

Launch MATLAB R2025a and verify required toolboxes are installed:

```matlab
ver
```

Confirm that the following products appear:

- MATLAB
- Simulink
- System Composer
- Requirements Toolbox

You can also verify licenses:

```matlab
license('test','System_Composer')
license('test','Simulink_Requirements')
```

A return value of `1` indicates an available license.

---

# Windows Setup

## Prerequisites

### Install MATLAB R2025a

1. Download MATLAB R2025a from MathWorks.
2. Run the installer as Administrator.
3. Select:
   - MATLAB
   - Simulink
   - System Composer
   - Requirements Toolbox
4. Complete installation.
5. Activate your license.

## Open the Repository

Start MATLAB and navigate to the repository directory:

```matlab
cd('C:\Projects\ProjectOrcaSysComp')
```

Open the architecture model:

```matlab
open_system('BIP_UPRxMorganState.slx')
```

Open requirements:

```matlab
slreq.open('BIP_UPRxMorganStateSystemRequirements.slreqx')
```

---

# macOS Setup

## Prerequisites

### Install MATLAB R2025a

1. Download the macOS installer from MathWorks.
2. Install MATLAB into the default Applications directory.
3. Include:
   - Simulink
   - System Composer
   - Requirements Toolbox
4. Activate using your MathWorks account.

## Open the Repository

From MATLAB:

```matlab
cd('~/Projects/ProjectOrcaSysComp')
```

Open the architecture model:

```matlab
open_system('BIP_UPRxMorganState.slx')
```

Open requirements:

```matlab
slreq.open('BIP_UPRxMorganStateSystemRequirements.slreqx')
```

---

# Debian Linux Setup

## Supported Platforms

MATLAB R2025a supports several Linux distributions. Verify your Debian version satisfies current MathWorks requirements.

## Install Dependencies

Before installing MATLAB, update system packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install commonly required packages:

```bash
sudo apt install -y \
build-essential \
libxt6 \
libxmu6 \
libxpm4 \
libxext6 \
libxrender1 \
libglu1-mesa
```

## Install MATLAB

1. Download MATLAB R2025a for Linux.
2. Extract installer:

```bash
unzip matlab_R2025a_glnxa64.zip
```

3. Launch installer:

```bash
sudo ./install
```

4. Select:
   - MATLAB
   - Simulink
   - System Composer
   - Requirements Toolbox

## Open the Repository

Launch MATLAB:

```bash
matlab
```

Navigate to the repository:

```matlab
cd('~/ProjectOrcaSysComp')
```

Open the model:

```matlab
open_system('BIP_UPRxMorganState.slx')
```

Open requirements:

```matlab
slreq.open('BIP_UPRxMorganStateSystemRequirements.slreqx')
```

---

# Loading System Composer Stereotypes

If stereotypes are not automatically available after opening the model:

1. Open System Composer.
2. Import stereotype definitions from:

```
GeneralStereotypes.xml
```

3. Save the architecture model after the profile loads.

---

# Repository Structure

```
ProjectOrcaSysComp/
│
├── BIP_UPRxMorganState.slx
├── BIP_UPRxMorganStateSystemRequirements.slreqx
├── BIP_UPRxMorganStateSystemRequirements.pdf
├── GeneralStereotypes.xml
├── ProjectOrcaSystemArch_Complete.pdf
├── SLReqMatrixSnapShot.xlsx
└── .gitignore
```

---

# Common Issues

## Missing Product License

Error:

```
License checkout failed.
```

Solution:

Verify your license includes:

- Simulink
- System Composer
- Requirements Toolbox

---

## Missing Requirements Toolbox

Error opening `.slreqx` files.

Solution:

Install and activate Requirements Toolbox.

---

## Missing Stereotypes

Components appear without custom properties or stereotypes.

Solution:

Re-import `GeneralStereotypes.xml` and reopen the model.

---

# Contributing

1. Create a feature branch.
2. Commit changes with descriptive messages.
3. Validate the architecture model opens without warnings.
4. Submit a pull request.

---

# Maintainer

**Insight Laboratory**  
Morgan State University

For questions regarding Project ORCA architecture artifacts, contact the project maintainers.