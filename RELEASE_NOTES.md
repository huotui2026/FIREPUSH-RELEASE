# FIREPUSH V1.0.3 LOCAL BYOK PILOT · UNSIGNED

> **状态：公开试点发行（Pre-release）。**  
> 本版本保持 `PILOT · UNSIGNED` 身份，不是正式稳定版，也不是正式代码签名版。  
> `draft=false` · `prerelease=true` · `published=true` · `publication_authorized=true` · `source_repo_public=false`

## 【普通用户下载说明】

**如果你是第一次安装 FIREPUSH，只需要下载下面这一个文件：**

### `FIREPUSH_V1.0.3_PILOT_UNSIGNED_INSTALLER.exe`

这是 FIREPUSH V1.0.3 的 Windows 安装程序。其他文件都不是安装程序。

| 文件 | 用途 | 普通用户是否需要下载 |
|---|---|---|
| `FIREPUSH_V1.0.3_PILOT_UNSIGNED_INSTALLER.exe` | Windows 软件安装程序 | **必须下载** |
| `latest.json` | 软件版本及更新信息 | 不需要 |
| `RELEASE_NOTES.md` | 版本说明及安装指南 | 可选 |
| `SHA256SUMS.txt` | 安装文件完整性校验 | 建议保留并用于校验 |
| Source code (zip) | GitHub 自动生成的发行仓库归档 | 不需要 |
| Source code (tar.gz) | GitHub 自动生成的发行仓库归档 | 不需要 |

**请注意：普通用户不要下载 Source code (zip) 或 Source code (tar.gz)。这两项是 GitHub 根据发行 Tag 自动生成的仓库归档，不是 Windows 安装程序，也不是 `FIREPUSH-DEV` 的研发源码。**

## 安装步骤

1. 下载唯一的 EXE 安装程序：`FIREPUSH_V1.0.3_PILOT_UNSIGNED_INSTALLER.exe`。
2. 核对 SHA256，确认与下方发布值完全一致。
3. 双击 EXE 开始安装。可保留默认安装目录，也可以选择自己的目录。
4. 安装完成后，从开始菜单启动“FIREPUSH”；如果安装时勾选了桌面快捷方式，也可以直接双击桌面的 FIREPUSH。
5. 浏览器访问本机工作台：`http://127.0.0.1:8897/`。

Windows SmartScreen 可能提示“未知发布者”。这是当前未签名试点安装包的已知情况；确认 SHA256 无误后，可选择“更多信息 → 仍要运行”。**本版本没有获得代码签名证书，不得声称已经签名。**

## 安装包

- 文件名：`FIREPUSH_V1.0.3_PILOT_UNSIGNED_INSTALLER.exe`
- 文件大小：**16,695,529 字节**
- SHA256：`EC7A98AA6ABE7C26100501985D7F3A57AAF59E208E8647B42666FB017FB1B7D8`
- Authenticode：`NotSigned`
- 文件版本：`1.0.3.0`
- 内置 Python 3.13 x64 运行时，不要求系统预装 Python
- 不需要管理员权限
- 安装过程不联网下载依赖

PowerShell 校验命令：

```powershell
Get-FileHash .\FIREPUSH_V1.0.3_PILOT_UNSIGNED_INSTALLER.exe -Algorithm SHA256
```

输出必须与上面的 SHA256 完全一致。不一致时不要运行安装包。

## 这是什么

FIREPUSH 是一个运行在用户自己 Windows 电脑上的 AI 短剧创作工作台，覆盖文本构思、图片资产、图片编辑和视频生成的本地工作流。

本版本采用 **BYOK（Bring Your Own Key，自带 API Key）** 模式：

- 软件不附带 API Key，不代付、不垫付生成费用。
- 用户自行配置 AI 服务商、模型和 Key。
- 不提供云端托管算力，生成请求由用户选择的服务商处理。
- 工作台和项目数据保存在本机。

## 四类能力

| 能力 | 用途 |
|---|---|
| 文本 | 小说解析、剧本、分镜、提示词、内容评估 |
| 图片生成 | 角色、场景、道具、关键帧 |
| 图片编辑 | 参考图修改、局部调整、风格延展 |
| 视频生成 | 文生视频、图生视频、任务轮询与结果回填 |

实际可用性取决于服务商协议、账户权限、模型 ID、区域限制、计费状态和接口兼容性，不承诺所有模型均可直接使用。

## 系统要求

- Windows 10 或 Windows 11，64 位
- 普通用户权限
- 约 200 MB 可用磁盘空间，另留项目数据和日志空间
- 首次配置 Provider 时需要访问对应 API 服务

## 数据与隐私

- 项目数据：`<安装目录>\runtime\data`
- 本地账户与会话：`<安装目录>\runtime\auth_data`
- 日志：`<安装目录>\runtime\logs`
- API Key 使用 Windows DPAPI 加密保存，绑定当前 Windows 用户
- 界面和普通日志不回显明文 Key
- 卸载保留 `runtime\data` 与 `runtime\auth_data`

安装目录和用户数据目录各有明确职责。升级或卸载应用时，不应删除、搬走或覆盖已有用户草稿、数据库、素材和 DPAPI 配置。

## 已知边界

- 安装器未签名，不是正式签名 FINAL 版本。
- 不提供云端算力托管。
- 不同服务商的视频协议、音频参数、尺寸和模型 ID 差异较大，接入前需阅读服务商文档。
- 视频任务中途重启恢复、逐笔实际账单金额仍属于独立验证项。
- 本发行包不包含研发源码仓库、研发源码 ZIP、内部测试日志或测试账户。

## 严格门禁

- `LOCAL_BYOK_PILOT_EQUIVALENCE_ACCEPTED=true`
- `LOCAL_BYOK_PILOT_RELEASE_READY=false`
- `STAGE_C_RELEASE_READY=false`
- `FORMAL_SIGNED_RELEASE_READY=false`

## 零费用声明

本发行通道使用 GitHub 公共发行仓库和 GitHub Release 免费分发，不购买服务器、域名、代码签名证书、商业授权或付费托管服务。软件不代付生成费用；用户自行承担其 Provider 账户产生的费用。

## 发布状态

当前为公开发行：

- `draft=false`
- `prerelease=true`
- `published=true`
- `publication_authorized=true`
- `source_repo_public=false`

发行仓库 `FIREPUSH-RELEASE` 为 Public，研发源码仓库 `FIREPUSH-DEV` 保持 Private。本版本为未签名、未获得代码签名证书的试点发行。
