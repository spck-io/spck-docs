# <a name="claude-skill"></a>Claude Skill：將 Spck CLI 作為 Linux 服務執行

這個 [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) 會將 Spck CLI 設定為 `systemd` 服務，讓它在開機時啟動，並在當機時自動重新啟動。請 Claude Code「run spck as a service」，它就會檢查您的系統、用您實際的路徑撰寫 unit 檔案、安裝服務，並確認它正在執行。

它的作用與[手動設定](./tmux#linux-service)相同，另外還會做一些手動設定時容易遺漏的檢查。

## <a name="download"></a><a name="installation"></a>安裝

請將 skill 安裝在**要執行 `spck` 的 Linux 電腦上**。若是遠端伺服器，請透過 SSH 在該伺服器上執行 Claude Code。

```bash
mkdir -p ~/.claude/skills/spck-cli-service
curl -fsSL https://docs.spck.io/assets/skills/spck-cli-service/SKILL.md \
  -o ~/.claude/skills/spck-cli-service/SKILL.md
```

或下載 <a href="/assets/skills/spck-cli-service/SKILL.md" download>SKILL.md</a> 並儲存到該資料夾。接著啟動 Claude Code，執行 `/skills` 確認 `spck-cli-service` 已列出。若沒有，請重新啟動 Claude Code。

使用 skill 之前，請先以互動方式執行一次 `spck`，讓它完成登入。

## <a name="usage"></a>使用方式

用一般的語言提出要求即可，例如：

- 「Install spck as a systemd service」
- 「Make the Spck CLI start on boot」
- 「My spck-cli.service keeps restarting, can you debug it?」

Claude Code 在執行每個指令前都會先詢問。請仔細檢查，尤其是會寫入 `/etc/systemd/system/` 的 `sudo` 指令。

## <a name="what-the-skill-does"></a>檢查項目

<a name="why-a-skill-instead-of-copy-paste"></a>

- 電腦執行的是搭配 `systemd` 的 Linux。
- `ExecStart` 使用 `spck` 的絕對路徑。systemd 無法使用登入 shell 的 `PATH`。
- Node 不是透過 `nvm` 安裝的；它的路徑會隨每次 Node 升級而改變，導致服務失效。
- 您已登入（`~/.spck-editor/.credentials.json` 存在）。若沒有登入，服務會無聲無息地結束。
- 服務使用者擁有專案資料夾。否則 CLI 會因 `EACCES` 失敗並不斷重新啟動。
- 無頭伺服器上的使用者服務已設定 `loginctl enable-linger`，因此不需要登入工作階段也能執行。

接著它會選擇**使用者服務**（`~/.config/systemd/user/spck-cli.service`，不需要 `sudo`）或**系統服務**（`/etc/systemd/system/spck-cli.service`），啟用服務，並檢查記錄以確認 CLI 已連上中繼。若服務之後出問題，skill 會協助 Claude Code 診斷原因，而不只是重寫檔案。

<a name="what-gets-installed"></a>

## <a name="uninstall"></a>解除安裝

```bash
# User service
systemctl --user disable --now spck-cli
rm ~/.config/systemd/user/spck-cli.service
systemctl --user daemon-reload

# System service
sudo systemctl disable --now spck-cli
sudo rm /etc/systemd/system/spck-cli.service
sudo systemctl daemon-reload

# The skill itself
rm -rf ~/.claude/skills/spck-cli-service
```
