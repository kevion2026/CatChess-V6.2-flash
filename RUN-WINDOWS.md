# CatChess V6.2 Flash 运行说明（Windows）

## 下载与解压

下载本仓库的 `CatChess-V6.2-flash-windows-x64.zip`，解压得到 `CatChess-V6.2-flash.exe`。运行环境为 64 位 Windows 和支持 AVX2、FMA 的 x86-64 CPU。权重已内嵌在程序中，无需另行下载。

## 用 PowerShell 试跑

```powershell
'uci','isready','position startpos','go movetime 300','quit' | & '.\CatChess-V6.2-flash.exe'
```

看到 `uciok` 和 `readyok` 表示启动成功；搜索完成后 `bestmove` 后跟坐标着法（例如 `b2e2`）。

## 调整棋路推演

```powershell
'uci','isready','setoption name TraceMode value Neural','setoption name TracePlies value 6','position startpos','go movetime 300','quit' | & '.\CatChess-V6.2-flash.exe'
```

`TraceMode` 可为 `Off` / `Search` / `Neural`，`TracePlies` 支持 1–8 手。

## 校验文件

```powershell
Get-FileHash .\CatChess-V6.2-flash.exe -Algorithm SHA256
```

预期 SHA-256：

```text
b69b7cbcfbe2185864863c0b5418ad00550f783335783c437b8a02250c87e2a0
```

权重文件 `v62_weights.h` 预期 SHA-256：

```text
039c8ea44b2d2437ee6b6b449fd7251c6c327dbf226a01960cae319b8c59c79a
```

[权重授权与训练数据来源说明](README.md)