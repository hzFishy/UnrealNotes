# Resources
- [Reducing the size of Unreal Engine 5 source project](https://zompidev.blogspot.com/2026/05/reducing-size-of-unreal-engine-5-source.html)


# Clone

## Shallow clone
Use the following git cmd: `git clone --branch XX --single-branch --depth 1 RepoURL TargetRelativeDir`. 
For example `git clone --branch 5.5 --single-branch --depth 1 https://github.com/EpicGames/UnrealEngine.git 5.5`.


# Build
See [Github repo readme section](https://github.com/EpicGames/UnrealEngine/?tab=readme-ov-file#getting-up-and-running) for full details

## Engine

```cmd
# Inside Engine/Build/BatchFiles
Build.bat UnrealEditor Win64 Development -WaitMutex -architecture=x64
Build.bat ShaderCompileWorker Win64 Development -Quiet -WaitMutex -architecture=x64
```

Single command version
```cmd
# Inside Engine/Build/BatchFiles
Build.bat -Target="UnrealEditor Win64 Development" -Target="ShaderCompileWorker Win64 Development -Quiet" -WaitMutex -architecture=x64
```

## Other

### Unreal Insights
```cmd
# Inside Engine/Build/BatchFiles/
RunUAT.bat BuildTarget -Target=UnrealInsights -Platform=Win64 -nocompile -nocompileuat
```

# Installed build
```cmd
# Inside Engine/Build/BatchFiles
# The -clean argument is not required
RunUAT.bat BuildGraph -script=Engine/Build/InstalledEngineBuild.xml -target="Make Installed Build Win64" -nosign -set:GameConfigurations=Development;Shipping -set:WithWin64=true -set:WithAndroid=false -set:WithDDC=false -set:WithLinux=false -set:WithLinuxArm64=false -set:WithIOS=false -set:WithTVOS=false -set:WithMac=false -clean
```
