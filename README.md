# my_nixos_bins_version

存放指定版本的二进制文件，用于固定NixOS构建，防止hash漂移

## 使用方法

1. 打开仓库的 **Actions** 页面。
2. 选择 **Publish binary to GitHub Release**。
3. 点击 **Run workflow**，填写：
   - **release_tag**：Release 标签，例如 `wechat-4.1.13.29`、`fdm-6.36.0.7128`。
   - **download_url**：上游二进制文件的公开 HTTPS 下载地址。
   - **asset_name**：上传到 Release 后的文件名，例如 `WeChatLinux_x86_64.deb`。
   - **expected_sha256**：可选。填写上游公布的 SHA-256 十六进制值（64 位）或 Nix SRI 格式（`sha256-...`）。填写后会先校验下载内容，不匹配就停止发布。
   - **release_title**：可选，默认使用 tag。
   - **release_notes**：可选，仅在创建新 Release 时作为初始说明。
   - **prerelease**：可选，新建 Release 时是否标记为预发布。
4. 点击运行。Actions 会下载文件、计算 Nix SRI hash、创建或复用 Release、上传文件，并把下载链接和 hash 写入 Release 描述。

## 在 Nix 中使用

Release 成功后，Actions Summary 和 Release 描述都会显示可直接使用的表达式：

```nix
src = pkgs.fetchurl {
  url = "https://github.com/liuxunchenglxc/my_nixos_bins_version/releases/download/<tag>/<asset-name>";
  hash = "sha256-...";
};
```

这里计算的是普通文件内容的 SHA-256 SRI，与 `pkgs.fetchurl` 使用的 flat hash 对应。

## 重跑和覆盖行为

- 相同的 `release_tag` 会复用已有 Release。
- 相同 Release 中，若 `asset_name` 已存在，会用新文件覆盖该附件（`gh release upload --clobber`）。
- Release 描述中对应文件名的 hash 区块会被更新；其他附件的 hash 区块和原有说明会保留。
- 如果使用同一个 tag 发布不同文件名，会在同一 Release 中增加多个附件和各自的 Nix hash 区块。

## 权限

工作流仅申请 `contents: write`，使用 GitHub Actions 自动提供的 `GITHUB_TOKEN`，无需创建 Personal Access Token。若仓库/组织策略禁止工作流写入内容，请在仓库 **Settings → Actions → General → Workflow permissions** 中允许工作流写入仓库内容。

## 注意

- 下载 URL 必须是公开 HTTPS 地址；不要把访问令牌或密码写进 URL，因为 workflow_dispatch 的输入对有权限查看 Actions 运行记录的人可见。
- 文件名只允许字母、数字、点、下划线、加号和连字符；tag 只允许字母、数字、点、下划线和连字符。这是为了保证 Release 下载链接稳定且安全。
- GitHub Release 单个附件必须小于 2 GiB。
- `expected_sha256` 是可选的上游来源完整性校验；如果没有填写，工作流仍会计算并记录下载文件自身的 hash，但这不等于证明上游来源可信。
