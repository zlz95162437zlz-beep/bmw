# DaShengPlus for Black Myth: Wukong

Source snapshot for the DaShengPlus 0.6.120.582 distribution on Nexus Mods.
The loader entry point in src/DaShengPlus.Shell builds DaShengPlus.dll (0.6.120.242).
The gameplay project in src/DaShengPlus builds DaShengPlus.Core.dll (0.6.120.582).
The installer directory contains the three scripts copied from the distribution archive.
LocalPrerequisites.ps1 finds compatible, previously downloaded dependencies on local drives.
The .data file listed in the manifest is a Protobuf Loader data asset.

## Build on Windows

1. Install a .NET SDK (tested with 10.0.402) and the .NET Framework 4.7.2 targeting pack.
2. Create a folder for build references, for example C:\BMW-refs. Copy the contents of the upstream [GameDll directory](https://github.com/czastack/B1CSharpLoader/tree/5ae148a68dd81dadfdd22c1d6029d24f0563531b/GameDll) into it. Add 0Harmony.dll (assembly version 2.3.3.0) and CSharpModBase.dll (assembly version 0.0.6.0) from the hook-enabled CSharpLoader 0.0.8 package, under b1/Binaries/Win64/CSharpLoader. [CSharpLoader downloads](https://www.nexusmods.com/blackmythwukong/mods/664?tab=files)
3. From the repository root, run the following in Windows PowerShell.

~~~powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Build.ps1 -References C:\BMW-refs
~~~

4. Find the release DLLs under src/DaShengPlus/bin/Release/net472 and src/DaShengPlus.Shell/bin/Release/net472. Building either assembly does not require installing the mod or running the installer.

Build.ps1 generates the original core source stamp before MSBuild evaluates the projects. Directory.Build.targets omits two author-workspace checks (encoding baselines and patch diagnostics) and the redundant second stamp invocation. The game and loader references are supplied separately.

## Verification

The gameplay assembly and the source build both have SrcHash 28803e4656b114fd. Both projects compiled in a clean working directory. The SHA-256 of DaShengPlus-0.6.120.582.zip is 732aa095269c38ce52cc59d9c56ec2ff8579faacf0a17b657e7e8347965675a1. See release-sha256.txt for the hashes of individual release files.

[Nexus Mods listing](https://www.nexusmods.com/blackmythwukong/mods/1595)
