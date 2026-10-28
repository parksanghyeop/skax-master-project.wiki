[Windows에서 사내 LiteLLM으로 Claude Code 세팅하기 선택 편.md](https://github.com/user-attachments/files/34054029/Windows.LiteLLM.Claude.Code.md)
[Windows에서 사내 LiteLLM으로 Claude Code 세팅하기.md](https://github.com/user-attachments/files/34054031/Windows.LiteLLM.Claude.Code.md)

```
# %USERPROFILE%\.claude\hooks\notify.ps1
# Shows a Windows notification on Claude Code Stop / Notification events.
# Korean text is stored as Unicode code points so this file stays ASCII-only
# and works in Windows PowerShell 5.1 however the file was saved.

function K([int[]]$codes) { -join ($codes | ForEach-Object { [char]$_ }) }

# Notification text
$TITLE_DONE   = K 0xC791,0xC5C5,0x20,0xC644,0xB8CC                                  # task done
$TITLE_CHECK  = K 0xD655,0xC778,0x20,0xD544,0xC694                                  # needs attention
$BODY_DONE    = K 0xC751,0xB2F5,0xC774,0x20,0xB05D,0xB0AC,0xC5B4,0xC694,0x2E        # response finished
$BODY_DEFAULT = K 0xC54C,0xB9BC,0xC774,0x20,0xB3C4,0xCC29,0xD588,0xC5B4,0xC694,0x2E # notification arrived
$DOT          = K 0xB7

[Console]::InputEncoding = [System.Text.Encoding]::UTF8
$data = $null
try { $data = [Console]::In.ReadToEnd() | ConvertFrom-Json } catch { }

$project = 'Claude Code'
if ($data -and $data.cwd) { $project = Split-Path $data.cwd -Leaf }

$title = "Claude Code $DOT $project"
$body  = $BODY_DEFAULT

if ($data.hook_event_name -eq 'Stop') {
    $title = "$TITLE_DONE $DOT $project"
    $body  = $BODY_DONE
    if ($data.last_assistant_message) {
        $text = ($data.last_assistant_message -replace '\s+', ' ').Trim()
        if ($text.Length -gt 80) { $text = $text.Substring(0, 80) + '...' }
        $body = $text
    }
}
elseif ($data.hook_event_name -eq 'Notification') {
    $title = "$TITLE_CHECK $DOT $project"
    if ($data.message) { $body = $data.message }
}

function Show-Toast([string]$Title, [string]$Body) {
    [Windows.UI.Notifications.ToastNotificationManager, Windows.UI.Notifications, ContentType = WindowsRuntime] | Out-Null
    [Windows.Data.Xml.Dom.XmlDocument, Windows.Data.Xml.Dom.XmlDocument, ContentType = WindowsRuntime] | Out-Null

    $t = [System.Security.SecurityElement]::Escape($Title)
    $b = [System.Security.SecurityElement]::Escape($Body)
    $xml = New-Object Windows.Data.Xml.Dom.XmlDocument
    $xml.LoadXml("<toast><visual><binding template='ToastGeneric'><text>$t</text><text>$b</text></binding></visual></toast>")

    # Send the toast as Windows PowerShell
    $appId = '{1AC14E77-02E7-4E5D-B744-2EB1AE5198B7}\WindowsPowerShell\v1.0\powershell.exe'
    $toast = New-Object Windows.UI.Notifications.ToastNotification $xml
    [Windows.UI.Notifications.ToastNotificationManager]::CreateToastNotifier($appId).Show($toast)
}

function Show-Balloon([string]$Title, [string]$Body) {
    Add-Type -AssemblyName System.Windows.Forms, System.Drawing
    $icon = New-Object System.Windows.Forms.NotifyIcon
    $icon.Icon = [System.Drawing.SystemIcons]::Information
    $icon.Visible = $true
    $icon.ShowBalloonTip(5000, $Title, $Body, [System.Windows.Forms.ToolTipIcon]::Info)
    Start-Sleep -Seconds 6
    $icon.Dispose()
}

# Try a toast first; fall back to a tray balloon if it fails
try { Show-Toast $title $body } catch { Show-Balloon $title $body }
exit 0
```

• 토스트 알림은 Windows PowerShell 5.1(powershell.exe)에서 쓸 수 있는 API예요. 