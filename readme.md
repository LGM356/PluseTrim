# PulseTrim v4.0.1 — Native Windows 11 RAM, CPU, Game FPS & Storage Optimizer

**PulseTrim** is a native **.NET 8 WPF** desktop utility for Windows 11 designed to safely reclaim idle RAM, stop useless background CPU-spiking tasks, optimize Windows & gaming performance, and clean junk files across all connected internal and external drives—without ever randomly killing your personal apps or Windows core processes.
<img width="1071" height="690" alt="image" src="https://github.com/user-attachments/assets/ea463cc9-d9ea-43ab-b502-64bf839e6242" />

## Key Features

| Module | What It Does |
| :--- | :--- |
| **RAM Auto-Lock & Hard Lock** | Continuously trims idle working sets, combines duplicate memory pages, flushes file cache, and purges Standby/Modified lists toward a selectable target (**1.5 GB – 4.0 GB**). Automatically skips aggressive trimming when CPU load exceeds 40% or while a 3D game is active. |
| **CPU Hog Killer & Auto-CPU Guard** | Live **Top CPU Hogs** ticker on the Dashboard plus 1-click **Stop CPU Hogs** and **Auto-CPU Guard** (triggers above 25% idle CPU). Stops useless background tasks (`CompatTelRunner`, `SearchIndexer`, `Widgets`, `PhoneExperienceHost`, background updaters) and puts other background hogs (> 6% CPU) into **Idle Priority + Windows EcoQoS Efficiency Mode**. |
| **Windows 11 & Game FPS Optimizer** | Activates the native Windows 11 [Best Performance Power Overlay](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/customize-power-slider), unparks all CPU cores (`CPMINCORES=100`, `PERFBOOSTMODE=2`, `PERFEPP=0`), disables Windows Memory Compression (`Disable-MMAgent -mc`), sets `Win32PrioritySeparation = 0x26`, enables `0.50 ms` timer resolution, boosts [MMCSS Games priority](https://learn.microsoft.com/en-us/windows/win32/procthread/multimedia-class-scheduler-service), disables GameDVR/telemetry/PCIe ASPM, and enables [HAGS](https://www.ninjaone.com/blog/manage-hardware-accelerated-gpu-scheduling/) + Windowed Game Optimizations. Includes a 1-click **Restore Defaults** button. |
| **Live Game Booster & GPU Picker** | Automatically detects running games (known titles + fullscreen 3D apps), boosts them to **High CPU Priority** with **EcoQoS OFF**, pauses mid-game Standby RAM purges to prevent texture stutters, and lets you pick any game `.exe` to force your dedicated High-Performance GPU via [UserGpuPreferences (`GpuPreference=2`)](https://www.ninjaone.com/blog/restore-gpu-preferences-for-apps-in-windows/) while disabling Fullscreen Optimizations. |
| **PC-Adaptive Bloatware Cleaner** | Reads your motherboard/BIOS manufacturer and installed services to show only bloatware relevant to your laptop or desktop (**ASUS**, **HP**, **Dell/Alienware**, **Lenovo**, **Acer**, **MSI**, and **Universal** Windows/antivirus/updater bloat), with an **All Brands** toggle and 1-click **Restore Services**. |
| **All-Drives Storage Cleanup** | Displays live usage bars for every connected internal, secondary, and external USB/SSD drive. Safely cleans Temp, Windows Update Cache, DirectX/NVIDIA/AMD Shader Caches, Crash Dumps, Browser/Discord Caches, Thumbnail Cache, Prefetch, and All-Drives Recycle Bin—plus 1-click **SSD TRIM** and **Deep WinSxS** (`DISM /StartComponentCleanup`). |
| **Protected App Shield** | Hard-locks Windows Core OS/driver processes and maintains an editable personal whitelist (`pulsetrim_config.json`) so your own apps are never terminated or throttled. |

## Quick Start & Installation

1. Extract `PulseTrim_v3.1_CPU_and_RAM_Optimizer.zip` to a permanent folder (for example, `C:\Tools\PulseTrim`).
2. Double-click **`Install_and_Add_To_Desktop.bat`**.
   - **Smart `.NET 8 SDK` Reuse:** `Install_PulseTrim.ps1` automatically scans `PATH`, `Program Files`, `%LOCALAPPDATA%\dotnet8-sdk`, `%USERPROFILE%\.dotnet`, `Downloads`, `Desktop`, `Documents`, and parent folders to reuse any `.NET 8 SDK` already on your PC.
   - **One-Time Shared Download:** If no `.NET 8 SDK` is found, it downloads it once (with live progress) into `%LOCALAPPDATA%\dotnet8-sdk` so future updates never re-download it.
   - **Native Build & Desktop Shortcut:** Publishes a standalone `App\PulseTrim.exe` with its embedded icon (`Assets\app.ico`), creates a **PulseTrim** shortcut on your Windows Desktop, and launches elevated.

## How It Works Under the Hood

- **Native Memory APIs:** Calls Win32 [EmptyWorkingSet](https://learn.microsoft.com/en-us/windows/win32/api/psapi/nf-psapi-emptyworkingset), `SetSystemFileCacheSize`, and `ntdll.dll` [NtSetSystemInformation](https://learn.microsoft.com/en-us/windows/win32/sysinfo/ntsetsysteminformation) (`SystemMemoryListInformation = 80` and `SystemCombinePhysicalMemoryInformation = 130`), using the same native Windows memory-list mechanism as [Mem Reduct](https://github.com/henrypp/memreduct).
- **Zero-Stutter Game Awareness:** While a 3D game is in the foreground, PulseTrim pauses automatic Standby cache purges so game assets remain hot in memory, while keeping your game at `High` CPU priority with EcoQoS disabled.
- **Safety First:** Every kill and throttle path double-checks both `SafetyCatalog.WindowsCoreProcesses` and your `ProtectedApps` list before acting. All Windows registry, power, and service optimizations can be reverted via **Restore Defaults** / **Restore Services**.

## Project Structure

```text
PulseTrim/
├── PulseTrim.csproj              # .NET 8 WPF x64 project configuration
├── app.manifest                  # UAC requireAdministrator & PerMonitorV2 DPI manifest
├── App.xaml / App.xaml.cs        # Dark glassmorphic WPF theme & global crash logger
├── MainWindow.xaml / .cs         # Dashboard, Windows & CPU, Storage, Bloatware, Processes, Shield UI
├── Assets/
│   ├── app.ico                   # Multi-size Windows application & tray icon
│   └── app_logo.png              # 256x256 high-DPI logo
├── Models/
│   └── AppModels.cs              # Telemetry, Process, BloatRule, WinTweakRule, DriveItem, StorageRule, UserConfig
├── Engine/
│   ├── NativeMemoryApi.cs        # P/Invoke Win32/NT memory trimming, page combining & live telemetry
│   ├── OptimizerEngine.cs        # Smart Boost, Hard Lock passes & safe process scanner
│   ├── CpuOptimizer.cs           # CPU hog killer, service pauser & EcoQoS Efficiency Mode throttler
│   ├── WindowsOptimizer.cs       # Modern Standby power overlay, CPU unpark, MemComp, MMCSS, HAGS & restore
│   ├── GameBooster.cs            # Live game detection, High CPU priority & background hog demotion
│   ├── StorageCleaner.cs         # Multi-drive detector, safe junk cleaner, SSD TRIM & DISM WinSxS cleanup
│   └── SafetyCatalog.cs          # PC hardware brand detector, bloatware rules & Protected App Shield
├── Install_and_Add_To_Desktop.bat # Clean CRLF launcher
├── Install_PulseTrim.ps1         # PC-wide .NET 8 SDK scanner, builder & Desktop shortcut creator
└── Run_PulseTrim.bat             # Quick elevated launcher
```

## Troubleshooting & Tips

- **Reboot Once After Applying Windows & CPU Tweaks:** Settings like **Disable Memory Compression**, **HAGS**, and **MMCSS** require a single Windows restart to take full effect.
- **Laptop Gaming FPS Tip:** Always plug in your AC adapter and switch your laptop's OEM fan profile (e.g., `Fn+F5` on ASUS laptops) to **Performance** or **Turbo** so firmware wattage limits don't cap your GPU/CPU.
- **Crash Diagnostics:** If an unexpected error occurs, PulseTrim logs full details to `App\pulsetrim_error.log`.
