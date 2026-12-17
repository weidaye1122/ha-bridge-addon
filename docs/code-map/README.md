# Add-on 代码地图

## 2026-12-17 联动发布更新说明

基线 `b4a5aca` 加本轮修改。[candidate.finalize](../../release/candidate.py) 通过主事务授权并核对正式摘要后，从该事务绑定的记录工具读取对应版本 customer-log，交给 [version.set_version](../../release/version.py) 校验标题和正文并写入 CHANGELOG。缺稿或版本不符时中止，沿主程序事务恢复，不单独推送。旧格式独立恢复没有主稿时仅写明同步版本。已发布标签不回写。[版本测试](../../tests/test_release_flow.py) 和主程序模拟完整发布覆盖该调用，不涉及运行数据或 HAOS 控制。

## 2026-11-18 反代额外来源选项

局部基线 `09b9be5`，实现 `3aaeb71`，仅新增 `ha_bridge/config.yaml` 的空 `additional_public_origins` 列表、schema 和中英翻译，不改镜像/版本/挂载/权限。`APP_ADDON_OPTIONS_FILE=/data/options.json` 告知匹配主镜像的 `container_entrypoint.initialize_addon_options` 在降权前只读取该项；其余 options 不进入环境，显式环境值优先。主程序 Settings 的额外来源与 HTTP/runtime/Go2RTC 来源判断共用，默认空列表不影响内网直连。配置保存后由应用重启生效，不新增业务存档或后台任务。

验证：本项目离线检查；主程序 `test_container_entrypoint` 验证旧/空/错误 options、显式环境优先和降权顺序，`test_request_origin` 与配对/实时/视频集成覆盖实际允许与拒绝。真实 Supervisor 配置表单/升级仍待现场验收，离线 schema 读取不冒充真机通过。具体结果和主镜像提交见本组当前验证。

## 2026-11-07 真实候选的匿名仓库读取

本节基线`a2ee510`加本轮发布修复。`candidate.prepare`沿原不可变摘要使用`docker buildx imagetools inspect`核对匿名可读性；临时Docker配置写显式空auth条目，阻止macOS原生凭据自动发现，只保留Buildx插件定位路径。它不复制用户鉴权或放宽镜像/签名/平台/升级要求；失败仍停止准备，配置由原临时目录清理。主程序保持所属匿名检查及完整发布责任，行为由主程序真实临时Git/有状态仓库替身与本项目检查共同验证；实际远端结果见本轮当前验证。

## 2026-11-06 候选验收与正式提升

本节基线4f02384加本次修改，安装配置、容器入口和业务源码不变。主程序full_release_pipeline通过本仓库公开release/candidate.py准备Add-on候选，BASE_IMAGE_REF为阿里云候选主镜像repo@digest，PREVIOUS_ADDON_REF及旧应用版本来自上一次成功发布账本；临时数据/密钥与业务无关。prepare锁定源码/引用与摘要，双架构清单及匿名拉取、分平台调用verify_addon_upgrade.sh后保存verified；不写正式版本/latest/配置/Git。

主程序整轮check冻结必需验收和同一产物，正式提升后candidate.finalize调用所属主程序authorize-addon公开校验当前事务、来源、验收、正式渠道，再由本项目version.py同步配置与版本提交、标签/Git回查。中断产生的合法两文件版本提交沿receipt恢复，其他源码/摘要变化停止；abandon仅接受所属未提升主事务，保留尝试，不清未知远端内容。release_state旧format1仅用于既有恢复，直接新publish拒绝；无Add-on凭证的旧尾段必须由匹配且主镜像已发布的format1完整凭证授权。

verify_addon_upgrade.sh和upgrade_data_probe.py负责真实旧容器建立匿名账号/非空项目草稿，核对已有会话与凭据登录、业务表/实例/身份摘要、候选重启以及恢复完整旧数据后旧容器读取；所有资源由本脚本创建和销毁，删除失败保留数据/容器路径。主程序也复用这个公开容器验证入口检查其候选，不能把清单双架构当两平台已运行，或把Docker仿真当HAOS真机。

行为入口：本项目test_release_flow.py/test_release_recovery.py，主程序test_full_release_pipeline.py（真实临时Git及有状态镜像替身）、test_full_release_resume.py（format1）；实际匿名容器平台见主程序当前验证。以下原顺序按历史保留，现行流程以本节和DEVELOPMENT为准。


2026-11-04 局部核对：基线 `3a1e06d`（原0.8.4-1及规则差异）加分组开发说明。Add-on继续随主程序完整发布，主程序通过项目登记/显式路径调用本仓库脚本，原发布顺序、版本、digest与挂载实现未改。[tools/check.sh](../../tools/check.sh) 提供只依赖Python标准库的离线检查，不借用旧同级主程序虚拟环境。当前命令见 [开发入口](../DEVELOPMENT.md)；本轮脚本测试和现有正式镜像隔离升级结果在本组当前验证，真实HAOS验收另列。

核对：2026-10-12，基线 `41aa5b6`，开始时无未提交变更；本轮仅地图/规则。范围为安装配置、镜像适配、发布与升级责任，不审查主程序内部实现。下面的测试链接是定位；本轮实际运行结果见“验证状态”。

## 按任务定位

| 要改什么 | 入口与关键责任 | 影响与验证入口 |
| --- | --- | --- |
| HA 仓库展示 | [repository.yaml](../../repository.yaml)、[config.yaml](../../ha_bridge/config.yaml) | 插件来源/架构/镜像/webui，核对 Supervisor 安装展示 |
| 挂载与更新渠道 | [config.yaml](../../ha_bridge/config.yaml)、[Dockerfile](../../release/Dockerfile) | /data 与 /run/secrets 持久化；APP_UPDATE_CHANNEL=addon；[流程测试](../../tests/test_release_flow.py) |
| 版本与用户日志 | [version.py](../../release/version.py)：read_current_version、set_version、check_version | 同步 config.yaml 与 [CHANGELOG](../../ha_bridge/CHANGELOG.md)，不能改主程序版本 |
| 正式镜像与标签 | [candidate.py](../../release/candidate.py)；旧恢复[publish_addon_release.sh](../../release/publish_addon_release.sh) | 候选主镜像摘要→Add-on候选/升级→所属完整事务授权→版本Git；正式渠道由统一事务提升 |
| 隔离升级 | [verify_addon_upgrade.sh](../../release/verify_addon_upgrade.sh)：start_container、wait_ready | 临时 data/secrets 先旧后新，检查 ready/版本/UID；不能代替 HAOS 真机 |

## 执行与数据路线

`Supervisor → config.yaml 的镜像/挂载/环境 → Add-on Dockerfile → 已发布主镜像原有 entrypoint → HA Bridge`。Dockerfile 不复制业务源码，以 root 初始化后由主镜像入口降权；映射和权限变更会影响用户已有加密凭据与启动。

发布脚本 `preflight|publish`：参数与干净 Git → 查询 origin/main、标签、镜像是否存在 → 解析 BASE_VERSION 主镜像 digest → buildx push 双架构 → 匿名读取 → 临时旧/新镜像升级 → latest → version.py 与 Git。preflight 仍访问远端，不能当离线检查；中途失败不能仅靠已有镜像认定整次发布成功。

此仓库不保存用户业务数据；Supervisor 保管 /data 与 addon_config 映射的 secrets，生命周期由主程序入口和 Supervisor 协同管理。升级脚本用 mktemp 与独立容器，trap 仅清理自己的容器/目录；不操作用户安装数据。

## 修改前要核对的连接

- 改环境或挂载：核对主镜像 entrypoint、Settings 的密钥路径、持久化恢复和 UID，再测旧安装升级。
- 改 BASE_VERSION/修订号：核对主镜像确已发布，config/CHANGELOG/镜像标签同一版本，不能覆盖既有标签。
- 改发布順序：核对匿名拉取和升级失败后 latest/Git 是否保持合理状态；脚本测试与真 Supervisor 分别报告。

## 验证状态与维护

代码关键路线已核对；测试入口：[test_release_flow.py](../../tests/test_release_flow.py)，标准库 `python3 -m unittest discover -s tests -p test_release_flow.py`；shell 语法用 sh -n。本轮上述 4 项测试通过；结果汇总在总工作区初始核验记录。

待实测：真实 Supervisor/HAOS 安装、用户卷权限、恢复与升级。Docker 隔离脚本存在不等于本轮已执行镜像升级。

入口/镜像/挂载/版本责任变化时更新本页和相关安装文档，核对日期及基线随涉及章节更新；纯文案无需重写路线，交接注明原因。开发命令见 [开发入口](../DEVELOPMENT.md)，规则见 [AGENTS](../../AGENTS.md)。

## 2026-11-04 发布恢复与清理反馈

局部基线 `24ac354` 加本轮未提交工具修复。publish_addon_release.sh 增加 resume 动作；[release_state.py](../../release/release_state.py) 归属本组记录/发布事务，保存原 source/previous/base/image/digest。已有镜像只在原摘要匹配时复用，版本提交只允许原源提交后的两个版本文件变化；升级/Git 失败后沿用原 previous，不重复构建或移动已有标签。无摘要的未知推送结果及未提交改动停止人工核对，完成凭证保留。

verify_addon_upgrade.sh 的 EXIT 只清理自己的容器，删除失败保留临时目录并返回非零；SIGINT/SIGTERM/HUP 明确退出，不继续后续发布。正常路径在确认清理成功后才打印完成。行为回归见 [test_release_recovery.py](../../tests/test_release_recovery.py)，覆盖升级/Git 中断、摘要/源码漂移、清理失败和已不存在容器；这些使用本地 Git 和 Docker 替身，不代替 HAOS/镜像实测。tools/check.sh 发现全部本项目 test_*.py。
