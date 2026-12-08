# Yi Cloud CLI

Use `yicloud` to manage Yi Cloud sandboxes and VMs from your terminal or a local coding agent. The standalone executable includes its runtime.

## Install

Download an installer from [Releases](https://github.com/WorldMind-Tech/yicloud-cli/releases). For macOS or Linux:

```sh
curl -fL https://github.com/WorldMind-Tech/yicloud-cli/releases/latest/download/install.sh -o install-yicloud.sh
sh install-yicloud.sh
```

For Windows x64, run in PowerShell:

```powershell
Invoke-WebRequest https://github.com/WorldMind-Tech/yicloud-cli/releases/latest/download/install.ps1 -OutFile install-yicloud.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File .\install-yicloud.ps1
```

Follow the PATH instructions printed by the installer. It verifies the selected executable against the release's SHA-256 manifest before installation. Rerun the installer to upgrade.

## Use

```sh
yicloud configure
yicloud class list
yicloud vm create --class small --hours 1 --dry-run
yicloud sandbox list --output json
yicloud model list --for claude
```

On a headless machine, provide a scoped workspace key via `YI_CLOUD_API_KEY`. To launch an installed Claude Code or Codex, select an available model ID for that agent and run `yicloud agent run claude --model MODEL_ID` or `yicloud agent run codex --model MODEL_ID`. Consult the release notes for tested configurations.

Wait for a VM to stop with `yicloud vm wait VM_ID --state stopped`. Connect with `yicloud vm ssh VM_ID` or read the boot console with `yicloud vm serial VM_ID`. After deletion, `yicloud vm receipt VM_ID` reports the final charges. Sandboxes also support receipts and can stream command output with `yicloud sandbox exec SANDBOX_ID --cmd "python3 --version" --stream`.

Use `yicloud --help` and `yicloud sandbox --help` for available commands. To uninstall, rerun the original installer with `--uninstall` on macOS/Linux or `-Uninstall` on Windows.

## Agent workflows in 0.3.0

Use `yicloud profile list` and `yicloud profile use NAME` to switch between configured accounts. Check the effective endpoint, workspace, API key permissions and available tools with `yicloud doctor --require sandbox --output json`.

To run a billable temporary job, upload an input, execute a command and download its output:

```sh
yicloud sandbox run --class small --label job=checksum --upload ./input.txt /workspace/input.txt --cmd "sha256sum /workspace/input.txt > /workspace/result.txt" --download /workspace/result.txt ./result.txt --output json
```

Read `execution.exit_code` and `cleanup.confirmed` in the result. If a create request is interrupted before returning a resource ID, use `yicloud operation list` and `yicloud operation recover OPERATION_ID` on the same device and profile. List matching resources with `yicloud sandbox list --label job=checksum --all`. See the [CLI guide](https://theyilabs.com/docs/cloud/guides/cli.html#agent-workflows).
