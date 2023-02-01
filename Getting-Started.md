# Contents

- [Download](#download)
- [Usage](#usage)
- [Documentation](#docs)

# Download
You can download the scripts by typing the following commands below. These consist of cloning the repository and changing into the lfs-install directory. Once done you will make the main script executable and run said script.

```
git clone https://github.com/UnluckyTech/lfs-install
cd lfs-install
chmod +x ./main.sh
./main.sh
```
# Usage
When you run the script this menu will appear...

```
*********************************
********* LFS  Installer ********
*********************************
1. Preparing for the Build
2. Building LFS Cross Toolchain & Temp Tools
3. Building the LFS System
4. Documentation
5. Exit

```
Each option is another step of the installation process and starts from the top. You would begin with "Preparing for the build" which will allow you to ensure your system is ready to install LFS. You may skip the steps depending on how far you are into installing LFS but do understand the script is built to followup from the previously executed step.