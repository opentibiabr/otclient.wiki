# Microsoft Visual Studio 2022 with Visual Studio using solution

## 1. Download/install the required software

To compile on Windows, you will need to download and install:
* [Git](https://git-scm.com/download/win)
* [Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/) (compiler and english language pack)
* [vcpkg](https://github.com/Microsoft/vcpkg) (package manager)

## 2. Set up vcpkg

Make sure to follow full installation of `vcpkg`, per [Official Quickstart](https://github.com/Microsoft/vcpkg#quick-start) execute the following in _Powershell_:
```
git clone https://github.com/Microsoft/vcpkg
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg integrate install
```

## 3. Download the source code

    git clone --recursive https://github.com/mehah/otclient.git

## 4. Install libraries

The libs are installed automatically following the next step.

## 5. Build

1. **Open `vc17/otclient.vcxproj`**. This should launch Visual Studio.

1. Choose build configuration from the drop downs (Release and x64).

1. To start compiling **press F7**.