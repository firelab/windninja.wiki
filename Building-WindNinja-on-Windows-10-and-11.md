# Building WindNinja on Windows 10 and 11

Build the 64-bit Release GUI and CLI with the mass-conservation solver. For CLI only, set `$gui = $false`. To add the momentum solver, set `$foam = $true`.

## 1. Set up your shell

- **Required** — Visual Studio 2022 with **Desktop development with C++** (MSVC v143, Windows SDK, CMake and Ninja), Git, Python 3 and PowerShell 7.
- **GUI** — The commands below use [aqtinstall](https://aqtinstall.readthedocs.io/en/latest/getting_started.html) to download the [Qt 6.2.4 Windows packages](https://download.qt.io/online/qtsdkrepository/windows_x86/desktop/qt6_624/).
- **Optional** — Node.js 22 for map tests and [NSIS](https://nsis.sourceforge.io/Download) for packaging.

Open **x64 Native Tools Command Prompt for VS 2022** and run `pwsh -NoProfile`. Adjust the paths and switches below. Use the same shell throughout.

```powershell
$ErrorActionPreference = 'Stop'
$root = 'C:\wn'
$gui = $true
$foam = $false
$qt = "$root\Qt\6.2.4\msvc2019_64"
$src = "$root\windninja"
$build = "$root\build-gui-$gui-foam-$foam"
$env:VCPKG_ROOT = "$root\vcpkg"
New-Item -ItemType Directory -Force $root | Out-Null
Set-Location $root
Get-Command cl, git, cmake, ninja, python, ctest
if ($gui -and !(Test-Path "$qt\lib\cmake\Qt6\Qt6Config.cmake")) {
    python -m venv "$root\aqt"
    $py = "$root\aqt\Scripts\python.exe"
    & $py -m pip install aqtinstall
    & $py -m aqt install-qt windows desktop 6.2.4 win64_msvc2019_64 -O "$root\Qt" -m qtwebengine qtpositioning qtserialport qtwebchannel
}
if ($gui) { Get-Item "$qt\lib\cmake\Qt6\Qt6Config.cmake" }
```

## 2. Get the source and build dependencies

Run once. The [Windows workflow](https://github.com/firelab/windninja/blob/master/.github/workflows/windows-build.yml) pins vcpkg to the manifest baseline and builds LLVM OpenMP separately.

```powershell
git clone https://github.com/firelab/windninja.git $src
$baseline = (Get-Content "$src\vcpkg.json" -Raw | ConvertFrom-Json).'builtin-baseline'
git clone https://github.com/microsoft/vcpkg.git $env:VCPKG_ROOT
git -C $env:VCPKG_ROOT checkout --detach $baseline
& "$env:VCPKG_ROOT\bootstrap-vcpkg.bat" -disableMetrics

git clone --depth 1 --filter=blob:none --sparse --branch llvmorg-19.1.7 https://github.com/llvm/llvm-project.git llvm-project
git -C llvm-project sparse-checkout set cmake openmp llvm/cmake
$ompOptions = @(
    '-DCMAKE_BUILD_TYPE=Release'
    "-DCMAKE_INSTALL_PREFIX=$root\libomp"
    '-DOPENMP_MSVC_NAME_SCHEME=OFF'
    '-DOPENMP_ENABLE_LIBOMPTARGET=OFF'
    '-DOPENMP_ENABLE_OMPT_TOOLS=OFF'
)
cmake -S llvm-project/openmp -B omp-build -G Ninja @ompOptions
cmake --build omp-build --target install --parallel 2
Copy-Item llvm-project\openmp\LICENSE.TXT "$root\libomp\LICENSE.TXT"
Get-Item "$root\libomp\lib\libomp.lib", "$root\libomp\bin\libomp.dll"
```

## 3. Optional OpenFOAM setup

Skip unless `$foam = $true`. Download and verify Firelab’s OpenFOAM distribution and the VC++ 2010 x64 runtime required by MPI.

```powershell
$rev = '81b6ab3ea0d4b6a5c87c884da23a666bc7b638b0'
$base = "https://raw.githubusercontent.com/firelab/OpenFOAM-2.2.x/$rev"
$zip = "$root\OpenFOAM-2.2.x.zip"
Invoke-WebRequest "$base/OpenFOAM-2.2.x.zip" -OutFile $zip
if ((Get-FileHash $zip).Hash -ne 'b9c6e3d1446ce651e2581228226c70c54cd751d762c3523a5e1cedc99bd09f1f') {
    throw 'Unexpected OpenFOAM checksum'
}
Expand-Archive $zip -DestinationPath $root
Invoke-WebRequest "$base/COPYING" -OutFile "$root\OpenFOAM-2.2.x\COPYING"
"https://github.com/firelab/OpenFOAM-2.2.x/tree/$rev" | Set-Content "$root\OpenFOAM-2.2.x\SOURCE.txt"
$exe = "$root\vcredist_x64.exe"
Invoke-WebRequest 'https://download.microsoft.com/download/1/6/5/165255e7-1014-4d0a-b094-b6a430a6bffc/vcredist_x64.exe' -OutFile $exe
$sig = Get-AuthenticodeSignature $exe
if ($sig.Status -ne 'Valid' -or $sig.SignerCertificate.Subject -notmatch 'O=Microsoft Corporation,') {
    throw 'Invalid Microsoft redistributable signature'
}
```

## 4. Build

CMake installs vcpkg dependencies on the first run. After source edits, repeat only `cmake --build $build --parallel 2`.

```powershell
$options = @(
    '-DCMAKE_BUILD_TYPE=Release'
    "-DCMAKE_TOOLCHAIN_FILE=$env:VCPKG_ROOT\scripts\buildsystems\vcpkg.cmake"
    '-DVCPKG_TARGET_TRIPLET=x64-windows'
    '-DVCPKG_INSTALL_OPTIONS=--clean-after-build'
    "-DWINDNINJA_LIBOMP_ROOT=$root\libomp"
    "-DNINJA_GUI=$gui"
    '-DNINJA_CLI=ON'
    '-DBUILD_FETCH_DEM=ON'
    "-DNINJAFOAM=$foam"
    '-DFIRELAB_PACKAGE=OFF'
    '-DBUILD_TESTING=ON'
    '-DRUN_CFG_TESTS=ON'
)
if ($gui) { $options += "-DCMAKE_PREFIX_PATH=$qt" }
if ($foam) {
    $options += "-DFOAM_MINGW_PATH=$root\OpenFOAM-2.2.x"
    $options += "-DOPENFOAM_VC10_REDIST=$root\vcredist_x64.exe"
}
cmake -S $src -B $build -G Ninja @options
if ($LASTEXITCODE) { throw 'Configuration failed' }
cmake --build $build --parallel 2
if ($LASTEXITCODE) { throw 'Build failed' }
```

## 5. Run and test

Stage the runtime data and launch WindNinja. In a new shell, repeat step 1 first.

```powershell
$deps = "$build\vcpkg_installed\x64-windows"
$env:PATH = "$root\libomp\bin;$deps\bin;$env:PATH"
if ($gui) { $env:PATH = "$qt\bin;$env:PATH" }
$env:WINDNINJA_DATA = "$build\runtime-data"
$env:GDAL_DATA = "$deps\share\gdal"
$env:PROJ_DATA = "$deps\share\proj"
New-Item -ItemType Directory -Force $env:WINDNINJA_DATA | Out-Null
Copy-Item "$src\data\*" $env:WINDNINJA_DATA -Recurse -Force
foreach ($name in 'gdal', 'proj') {
    $dest = "$env:WINDNINJA_DATA\$name-data\data"
    New-Item -ItemType Directory -Force $dest | Out-Null
    Copy-Item "$deps\share\$name\*" $dest -Recurse -Force
}
& "$build\src\cli\WindNinja_cli.exe" --help
if ($gui) {
    Get-Item "$build\src\gui\QtWebEngineProcess.exe"
    & "$build\src\gui\WindNinja.exe"
}
```

Close the GUI before testing. The full suite includes live services.

```powershell
ctest --test-dir $build -C Release -N
ctest --test-dir $build -C Release --no-tests=error --output-on-failure --timeout 600
```

## 6. Optional desktop installer

```powershell
cpack --config "$build\CPackConfig.cmake" -G NSIS -C Release -B "$build\dist"
if ($LASTEXITCODE) { throw 'Packaging failed' }
Get-ChildItem "$build\dist\*.exe"
```

Run the installer from `$build\dist`. Test OpenFOAM from the installed application so it can find its runtime files.
