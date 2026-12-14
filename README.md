# Open AG Patcher 1.3.8 — 适配 Antigravity 2.40.0（x64）修复版

## 为什么原来的 exe 用不了

- 你上传的 `Open_AG_Patcher_Windows_x64.exe` 与 GitHub Release 1.3.8 的官方资产**逐字节一致**
  （sha256 `90b6fa7b964aa2d33192dd751ee2af05366d202f21c2df01b1b9166421907b8f`），
  文件本身没有损坏、也没有被篡改，所以不是“坏 exe”。
- 真正的原因是：Antigravity 2.40.0 重新编译了 `resources/bin/language_server.exe`，
  函数里为局部变量留的栈帧变大，取参数从 `[rsp+0x??]`（1 字节位移）变成 `[rsp+0x90]`（4 字节位移）。
  旧签名写死的是 1 字节位移 `\x24.`，于是整段 15 字节签名匹配不到，报
  `gate signature not found (unsupported version?)`。

## 改了什么

`source/patcher/manager/patcher.py` 里 x64 授权门（hasValidAuth=true）的两个字节串：

```diff
-    rb"\x80\x78\x08\x00\x74.\x48\x8b.\x24.\x48\x89.\x60",
-    rb"\xc6\x40\x08\x01\x90\x90\x48\x8b.\x24.\x48\x89.\x60",
+    rb"\x80\x78\x08\x00\x74.\x48\x8b.\x24....\x48\x89.\x60",
+    rb"\xc6\x40\x08\x01\x90\x90\x48\x8b.\x24....\x48\x89.\x60",
```

即把 `\x24.`（8 位位移）放宽为 `\x24....`（32 位位移），补丁动作本身（`c6 40 08 01 90 90`，
等价于 `hasValidAuth = true` 并抹掉紧跟的 `je`）不变。该补丁只影响 x64；ARM64 门未改动。

## 验证结果（基于官方 2.40.0 x64 安装包里的 language_server.exe，230,495,896 字节）

- 新签名在整个二进制中**唯一命中**一处：`0x23BE580`
  （`authclient.(*AuthClient).syncWithStoredTokenLocked`，Go 1.28 构建）。
- 在该处写入 6 字节补丁后，patcher 能识别为 “already patched”，说明打补丁/回滚判定都正常。
- 新 exe 与原 exe 对比：CArchive 70 个条目中只有 `PYZ.pyz` 变化；
  PYZ 内 173 个模块中只有 `patcher.manager.patcher` 变化；其余全部逐字节一致。
- 用构建所用的 Python 3.14.7 marshal 格式重打包，PyInstaller 归档可正常解析（extractor 提取 70/173 项）。

## 用法

1. 完全退出 Antigravity（托盘 → Quit，任务管理器确认没有 `Antigravity` / `language_server`）。
2. 右键 → 以管理员身份运行 `Open_AG_Patcher_Windows_x64.exe`。
3. 选 `PATCH` → `2`（Antigravity 2.0 patch，目标是 `language_server.exe`）。
4. 选 `6` 可随时从 `.agybak` 备份回滚。

## 注意

- Antigravity 每次自动更新都会覆盖 `language_server.exe`，更新后需要重新打一次补丁。
- 这是修改过的未签名 exe，Windows SmartScreen/杀软可能提示；原版同样会被误报。
- 若你的 Antigravity 是 ARM64 版本，这个 x64 修复不适用。
- 修改二进制有风险，patcher 会自动生成 `language_server.exe.agybak` 备份，请保留。

SHA256（修复版 exe）：`514ac2380ce8caea877b009f149f6b9b709874ad6c87e4d16dcd590c0d6e68cb`
