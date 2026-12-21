# My Rime Config

Rime 输入法的用户配置，用于跨设备同步。本地定制放在这里，按 Rime 规则覆盖系统共享数据目录中的同名文件。

## 内容

- `default.custom.yaml`：本地配置补丁（方案列表、快捷键、`page_size` 等）。
- `*.custom.yaml`：方案补丁（如 `terra_pinyin.custom.yaml`），用 `patch:` 覆盖上游 schema 的设置（关闭反查、`menu/page_size` 等），上游 schema 本身保持原样。
- `<id>.schema.yaml` / `<id>.dict.yaml`：自建或改过的方案与词库，如 `toned_zhupin`、`greek_polytonic`、`monggol_qudum`。
- `terra_pinyin.extended.dict.yaml`：terra_pinyin 的扩展容器，导入 `terra_pinyin` 与 `terra_pinyin.custom`。
- `terra_pinyin.custom.dict.yaml`：terra_pinyin 的自定义词库，新词条加在这里。
- `opencc/`：自定义 OpenCC 文件。含 `TSPhrases.ocd2`、`TSCharacters.ocd2`（跨平台副本，避免 Windows 等平台找不到系统 OpenCC 词典而加载 `t2s.json` 失败）。
- `u.nu`：提交并推送仓库的 git helper。

与系统版逐字节相同的上游文件不入库，Rime 会直接读系统副本；与系统版不同的上游文件（如 `terra_pinyin.dict.yaml`、`symbols.yaml`）保留在仓库。

## 词条格式

词典文件每行 `词<TAB>拼音`：字与拼音之间是制表符，音节之间用空格，声调数字紧跟音节，如 `湮\tyan1`。新词条写在文件 `...` 之后。

## 不入库

`build/`、`*.userdb`、`installation.yaml`、`user.yaml`、`*.bak` 和临时文件，见 `.gitignore`。

## 部署

Linux 上用 `rime_deployer --build <用户配置目录> <共享数据目录>` 重新构建，改动才会生效。

Windows（小狼毫）上用 `WeaselDeployer.exe /deploy`。

其他平台按各自输入法前端的方式部署。

## Git

提交信息描述实际改动即可；推送前确认远程。