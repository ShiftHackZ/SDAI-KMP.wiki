## Run Unit tests

### Instructions

1. Clone project (if not already)

```bash
git clone https://github.com/ShiftHackZ/Stable-Diffusion-Android.git 
```

2. Navigate to cloned directory

```bash
cd Stable-Diffusion-Android 
```

3. Run Unit Test locally

```bash
./gradlew clean testDebugUnitTest
```

### Screenshots

Example of successfully passed Unit Tests console output:

![swappy-20240814_195236](https://github.com/user-attachments/assets/35c64d46-9fc3-41c0-9912-145e48419bb8)

## SDAI FOSS Release build

Requirements:
- Unix compatible OS
- Open JDK 17

### Instructions (for Arch Linux)

1. Install Open JDK 17.

```bash
sudo pacman -S jdk17-openjdk
```

2. Clone project (if not already)

```bash
git clone https://github.com/ShiftHackZ/Stable-Diffusion-Android.git 
```

3. Navigate to cloned directory

```bash
cd Stable-Diffusion-Android 
```

4. Build

```bash
./gradlew clean assembleFossRelease
```

5. Take the output apk, it will be located at: **./Stable-Diffusion-Android/app/build/outputs/apk/foss/release/app-foss-release.apk**