# mentor-all-packages · 谋定部署包公共仓库

谋定（mentor）个人投资罗盘 **部署版**安装包的公开分发仓库。任何人可匿名下载，**无需 git、无需账号、无需 token**。

## 快速拉取（部署谋定）

```bash
# 主源：GitHub 公开包仓库（raw 匿名下载，curl 即可）
curl -L --connect-timeout 8 --max-time 90 https://raw.githubusercontent.com/windfallsheng/mentor-all-packages/main/mentor-deploy-1.73.55.tar.gz -o mentor-deploy.tar.gz

# 备源：华为云公开端点（恒指向最新包）
curl -L --connect-timeout 8 --max-time 120 http://101.245.106.84:8501/dl/mentor-deploy.tar.gz -o mentor-deploy.tar.gz

# 解包即用（认证外壳 serve.py + core 计算链 + 页面 + vendor + presets + geoip 库）
mkdir -p mentor-deploy && tar xzf mentor-deploy.tar.gz -C mentor-deploy && cd mentor-deploy && python3 serve.py
```

## 包清单

| 文件 | 版本 | 大小 | md5 |
|:---|:---|:---|:---|
| mentor-deploy-1.75.4.tar.gz | deploy@1.75.4 | 8.2M | 05ef9b0cf0238893c33e5786376f6f6d |
| mentor-deploy-1.73.49.tar.gz | deploy@1.73.49 | 4.1M | 75f5d37cd79c7b9edd5c02e8542d393a |
| mentor-deploy-1.73.50.tar.gz | deploy@1.73.50 | 4.1M | 3b62c6f8ccb2af8cb1dc5e2c74e1bbda |
| mentor-deploy-1.73.52.tar.gz | deploy@1.73.52 | 4.1M | cf7f7a1ff9e9415a7a8f4bc1d2e941bf |
| mentor-deploy-1.73.53.tar.gz | deploy@1.73.53 | 4.1M | c28b7e553d934f00aeb68a9e8cc36fb8 |
| mentor-deploy-1.73.55.tar.gz | deploy@1.73.55 | 4.1M | 69456e34a9fda3581335cd61727a5ef5 |
| mentor-deploy-1.73.54.tar.gz | deploy@1.73.54 | 4.1M | d1043c8682c9d40c3d4db18b3f7be98d |
| mentor-deploy-1.73.48.tar.gz | deploy@1.73.48 | 4.1M | 1fe73a0326e5248a7fffb35c962070ef |
| mentor-deploy-1.73.45.tar.gz | deploy@1.73.45 | 4.1M | 73569aa1fc5b75cbf83f5816ac59b093 |
| mentor-deploy-1.73.46.tar.gz | deploy@1.73.46 | 4.1M | 944d4c924db6f55885f0e17c5e61afbf |
| mentor-deploy-1.73.47.tar.gz | deploy@1.73.47 | 4.1M | def1ea8d287c8ddcd67faa3b7af0784a |
| mentor-deploy-1.73.42.tar.gz | deploy@1.73.42 | 4.1M | 2d58f6949bc062edd452cd3d7cf7c276 |
| mentor-deploy-1.73.43.tar.gz | deploy@1.73.43 | 4.1M | 87098297d2faa93c64da8fff3ac4348d |
| mentor-deploy-1.73.44.tar.gz | deploy@1.73.44 | 4.1M | c8ae589b8f994900184db007b967a4be |
| mentor-deploy-1.73.40.tar.gz | deploy@1.73.40 | 4.1M | 7dbcc62144b8f7e7b76e372a5b9bdedd |
| mentor-deploy-1.73.39.tar.gz | deploy@1.73.39 | 4.1M | cf5e828bcb0ec499ec19e366c7ab45be |
| mentor-deploy-1.73.35.tar.gz | deploy@1.73.35 | 8.2MB | cc340817a257982d415f74aa50300ed1 |
| mentor-deploy-1.73.36.tar.gz | deploy@1.73.36 | 4.1M | 1964f437fa32a9a10b4278532a35b658 |
| mentor-deploy-1.73.38.tar.gz | deploy@1.73.38 | 4.1M | f6ec6ba780b09115c4073fcf6fa2bbd1 |
| mentor-deploy-1.73.37.tar.gz | deploy@1.73.37 | 4.1M | 5fbdc5dc40974ec887e9f6ae2cf44776 |
| mentor-deploy-1.73.34.tar.gz | deploy@1.73.34 | 8.2MB | 4bd7e329084f84659b03bcb79c81585d |
| mentor-deploy-1.73.33.tar.gz | deploy@1.73.33 | 8.2MB | 5c327d04f6848fc2112e10ba8ee91ac3 |
| mentor-deploy-1.73.32.tar.gz | deploy@1.73.32 | 8.2MB | 3243368fbbdfbca4b7dbc49193fd57cb |
| mentor-deploy-1.73.31.tar.gz | deploy@1.73.31 | 8.2MB | 64536bed9fb4ba0a7463182d6a4989fa |
| mentor-deploy-1.73.30.tar.gz | deploy@1.73.30 | 8.2MB | 8b5edc29b2764b64ef0e7dd5ebc02c3e |
| mentor-deploy-1.73.29.tar.gz | deploy@1.73.29 | 8.2MB | 7de250577ff1035dc0c4e29089065db6 |

- 包内结构见包内 `README.md`（`serve.py` / `core/` / `web/` / `presets/` / `config.yaml` / `requirements.txt`）
- 部署方式：`python3 -m venv .venv && .venv/bin/pip install -r requirements.txt` → `systemd` 常驻（主密码走 `.env` 环境变量，见谋定 skill 的「云部署」说明）
- 部署包只含代码与示例配置，**不含任何运行时数据、个人持仓或密钥**（隐私硬门禁打包纪律）

## 版本与更新

- 新版本包以 `mentor-deploy-X.Y.Z.tar.gz` 命名追加到本仓库根目录（旧版保留，历史部署可回滚）
- 华为云公开端点 `/dl/mentor-deploy.tar.gz` 恒指向最新包（自动被新包覆盖）
- 版本递增规则见谋定 skill 包 `CHANGELOG.md` 的「部署版维护者规则」
