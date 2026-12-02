
# Engine

```cmd
# Inside Engine/Build/BatchFiles
Build.bat UnrealEditor Win64 Development -WaitMutex -architecture=x64
Build.bat ShaderCompileWorker Win64 Development -Quiet -WaitMutex -architecture=x64
```

Single command version
```cmd
Build.bat -Target="UnrealEditor Win64 Development" -Target="ShaderCompileWorker Win64 Development -Quiet" -WaitMutex -architecture=x64
```

# Other

## Unreal Insights
```cmd
# Inside Engine/Build/BatchFiles/
RunUAT.bat BuildTarget -Target=UnrealInsights -Platform=Win64 -nocompile -nocompileuat
```
