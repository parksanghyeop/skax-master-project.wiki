# Claude Code Hook으로 상황별 Windows 알림 받기

Oct 28, 2026 · @sanghyeop

## 들어가며

Windows에서 사내 LiteLLM으로 Claude Code 세팅하기: 선택 편의 기본 알림은 "응답이 끝났다"와 "확인이 필요하다" 두 가지뿐이었어요. 쓰다 보면 금방 아쉬운 점이 보여요. 3초 만에 끝난 답변에도 알림이 오고, 토큰이 틀려서 멈췄는지 그냥 끝났는지 알림만 봐서는 구분이 안 되거든요.

이 가이드는 같은 Hook 구조를 그대로 쓰면서, 상황을 8가지로 나눠 각각 다른 제목과 소리로 알려주도록 고도화해요.

### 기본 알림과 달라진 점

|  | 기본 알림 | 이 가이드 |
| --- | --- | --- |
| 알림 종류 | 작업 완료, 확인 필요 | 작업 완료, 승인 필요, 답변 필요, 입력 대기, 오류, 대화 압축, 서브에이전트, 백그라운드 세션 |
| 짧은 응답 | 매번 알림 | 정해둔 시간(기본 20초)보다 짧으면 생략 |
| 걸린 시간 | 표시 안 함 | 제목에 "2분 10초"처럼 표시 |
| 오류 | 알림 없음 | 오류 종류별 원인과 대처 방법 안내 |
| 소리 | 모두 같은 소리 | 확인이 필요한 알림만 다른 소리, 참고용 알림은 무음 |
| 쌓이는 알림 | 계속 쌓여요 | 같은 세션의 같은 종류는 덮어쓰고, 내가 다시 입력하면 알림 센터에서 지워요 |
| 설정 | 스크립트를 직접 고쳐야 해요 | `notify-config.json`에서 켜고 끄기 |

### 준비물

- Windows에서 사내 LiteLLM으로 Claude Code 세팅하기: 필수 편을 마쳐서 Claude Code가 사내 LiteLLM으로 동작하는 PC
- Windows 10 이상, Windows PowerShell 5.1 (Windows에 기본 포함)
- 선택 편의 기본 알림을 이미 쓰고 있다면, 이 가이드의 `notify.ps1`과 Hook 설정으로 그대로 덮어쓰면 돼요.

파일은 두 개만 만들어요. 둘 다 `%USERPROFILE%\.claude\hooks\` 폴더에 둬요.

| 파일 | 하는 일 |
| --- | --- |
| `notify-config.json` | 어떤 알림을 켤지, 몇 초 이상일 때 알릴지 같은 설정 |
| `notify.ps1` | Claude Code가 넘겨준 이벤트를 보고 알맞은 알림을 띄우는 스크립트 |

## 어떤 상황에 알림이 오나요

Claude Code는 정해진 순간마다 Hook 이벤트를 보내요. 스크립트는 이벤트 이름과 종류를 보고 아래 8가지 중 하나로 나눠 알림을 띄워요. 괄호 안 이름은 설정 파일에서 켜고 끌 때 쓰는 키예요.

| 알림 | 언제 오나요 | Hook 이벤트 | 소리와 표시 | 기본값 |
| --- | --- | --- | --- | --- |
| 작업 완료 (`done`) | 응답이 끝났고, 걸린 시간이 기준(기본 20초) 이상일 때 | `Stop` | 기본 소리 | 켜짐 |
| 승인 필요 (`permission`) | 도구 실행 승인 창이 6초 넘게 떠 있을 때 | `Notification` · `permission_prompt` | 알림 소리, 오래 표시 | 켜짐 |
| 답변 필요 (`question`) | MCP 서버나 에이전트가 내 입력을 요청할 때 | `Notification` · `elicitation_dialog`, `elicitation_url_dialog`, `agent_needs_input` | 알림 소리, 오래 표시 | 켜짐 |
| 입력 대기 (`idle`) | 응답이 끝나고 60초 동안 아무것도 입력하지 않았을 때 | `Notification` · `idle_prompt` | 무음, 작업 완료 알림을 덮어써요 | 켜짐 |
| 오류로 중단 (`error`) | API 오류로 응답이 중간에 끝났을 때 | `StopFailure` | 기본 소리, 오래 표시 | 켜짐 |
| 대화 압축 (`compact`) | 컨텍스트가 차서 자동 압축이 시작될 때 | `PreCompact` · `auto` | 무음 | 켜짐 |
| 서브에이전트 완료 (`subagent`) | 서브에이전트 하나가 일을 마쳤을 때 | `SubagentStop` | 무음 | 꺼짐 |
| 백그라운드 세션 종료 (`background`) | agent view의 백그라운드 세션이 끝나거나 실패했을 때 | `Notification` · `agent_completed` | 기본 소리 | 켜짐 |

여기에 알림을 띄우지 않는 이벤트가 하나 더 있어요. `UserPromptSubmit`은 내가 메시지를 보낼 때마다 실행되는데, 스크립트는 이때 작업 시작 시각을 적어두고 그 세션에서 띄웠던 알림을 알림 센터에서 지워요. 작업 완료 알림의 "걸린 시간"과 "짧은 응답 생략"이 이 기록으로 동작해요.

### 오류 알림은 원인까지 알려줘요

사내 LiteLLM을 쓰다 보면 토큰 만료나 컨텍스트 초과로 응답이 멈추는 일이 종종 있어요. 오류 알림은 오류 종류에 따라 제목과 대처 방법을 다르게 보여줘요. 본문 뒤에는 게이트웨이가 보낸 오류 메시지 앞부분이 붙어요.

| 오류 종류 | 알림 제목 | 알림에 나오는 대처 방법 |
| --- | --- | --- |
| `authentication_failed` | 오류로 중단: 인증 실패 | LiteLLM 토큰을 확인해 주세요. |
| `invalid_request` | 오류로 중단: 잘못된 요청 | 컨텍스트 한도를 넘었을 수 있어요. /compact 후 다시 시도해 보세요. |
| `model_not_found` | 오류로 중단: 모델 없음 | 설정의 모델명을 확인해 주세요. |
| `rate_limit` | 오류로 중단: 요청 한도 초과 | 잠시 후 다시 시도해 주세요. |
| `overloaded`, `server_error` | 오류로 중단: 서버 과부하, 서버 오류 | 잠시 후 다시 시도하거나 게이트웨이 상태를 확인해 주세요. |
| `max_output_tokens` | 오류로 중단: 출력 한도 초과 | 답변이 길어 중간에 끊겼어요. |
| 그 밖의 오류 | 오류로 중단: 알 수 없는 오류 | 게이트웨이가 보낸 오류 메시지를 그대로 보여줘요. |

## 1단계. 설정 파일 만들기

설정은 스크립트와 따로 둬요. 알림을 켜고 끌 때마다 스크립트를 고치지 않아도 되고, 나중에 스크립트를 새 버전으로 바꿔도 내 설정은 그대로 남아요.

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\hooks" | Out-Null
notepad "$env:USERPROFILE\.claude\hooks\notify-config.json"
```

아래 내용을 붙여 넣고 저장해요. 영문과 숫자만 있어서 인코딩은 신경 쓰지 않아도 돼요.

```json
{
  "minDoneSeconds": 20,
  "sound": true,
  "clearOnPrompt": true,
  "skipWhenFocused": false,
  "focusApps": ["WindowsTerminal"],
  "log": false,
  "events": {
    "done": true,
    "permission": true,
    "question": true,
    "idle": true,
    "error": true,
    "compact": true,
    "subagent": false,
    "background": true
  }
}
```

| 키 | 기본값 | 하는 일 |
| --- | --- | --- |
| `minDoneSeconds` | `20` | 응답에 걸린 시간이 이보다 짧으면 작업 완료 알림을 생략해요. `0`이면 매번 알려요 |
| `sound` | `true` | `false`면 모든 알림을 무음으로 띄워요 |
| `clearOnPrompt` | `true` | 내가 메시지를 보내면 그 세션에서 띄웠던 알림을 알림 센터에서 지워요 |
| `skipWhenFocused` | `false` | `true`면 `focusApps`에 있는 앱이 맨 앞에 있을 때 알림을 생략해요 |
| `focusApps` | `["WindowsTerminal"]` | 위 옵션이 볼 프로세스 이름이에요. VS Code 터미널에서 쓴다면 `"Code"`를 더해요 |
| `log` | `false` | `true`면 알림을 띄우거나 생략할 때마다 `notify.log`에 이유를 남겨요 |
| `events` | 위 표 참고 | 알림 종류별로 켜고 꺼요 |

- 설정 파일이 없거나 내용이 잘못되면 스크립트는 위 기본값으로 동작해요. 알림이 아예 안 뜨는 일은 없어요.
- `skipWhenFocused`는 Windows Terminal 창이 앞에 있는지만 봐요. 다른 탭을 보고 있어도 알림이 생략되니, 탭을 여러 개 쓴다면 꺼 두는 게 나아요.
- 설정을 바꾸면 다음 알림부터 바로 반영돼요. Claude Code를 다시 띄울 필요는 없어요.

## 2단계. 스크립트 만들기

```powershell
notepad "$env:USERPROFILE\.claude\hooks\notify.ps1"
```

아래 내용을 통째로 붙여 넣고 저장해요. 선택 편의 기본 `notify.ps1`이 있다면 내용을 모두 지우고 덮어써요.

```powershell
# %USERPROFILE%\.claude\hooks\notify.ps1  (v2)
# Windows notifications for Claude Code hook events.
# Korean text is stored as Unicode code points (function K), so the code itself
# is ASCII-only and runs the same in Windows PowerShell 5.1 however it was saved.
# Comments show the Korean text in double quotes. Keep the closing quote: it
# protects the line break when the file is read with the wrong encoding.
param([switch]$DryRun)

$ErrorActionPreference = 'SilentlyContinue'
$AppId      = '{1AC14E77-02E7-4E5D-B744-2EB1AE5198B7}\WindowsPowerShell\v1.0\powershell.exe'
$ConfigPath = Join-Path $PSScriptRoot 'notify-config.json'
$LogPath    = Join-Path $PSScriptRoot 'notify.log'
$StateDir   = Join-Path ([IO.Path]::GetTempPath()) 'claude-notify'

function K([int[]]$c) { -join ($c | ForEach-Object { [char]$_ }) }

# ---------- text ----------
$T = @{
    done       = K 0xC791,0xC5C5,0x20,0xC644,0xB8CC                                          # "작업 완료"
    permission = K 0xC2B9,0xC778,0x20,0xD544,0xC694                                          # "승인 필요"
    question   = K 0xB2F5,0xBCC0,0x20,0xD544,0xC694                                          # "답변 필요"
    idle       = K 0xC785,0xB825,0x20,0xB300,0xAE30,0x20,0xC911                              # "입력 대기 중"
    error      = K 0xC624,0xB958,0xB85C,0x20,0xC911,0xB2E8                                   # "오류로 중단"
    compact    = K 0xB300,0xD654,0x20,0xC555,0xCD95,0x20,0xC911                              # "대화 압축 중"
    subagent   = K 0xC11C,0xBE0C,0xC5D0,0xC774,0xC804,0xD2B8,0x20,0xC644,0xB8CC              # "서브에이전트 완료"
    background = K 0xBC31,0xADF8,0xB77C,0xC6B4,0xB4DC,0x20,0xC138,0xC158,0x20,0xC885,0xB8CC  # "백그라운드 세션 종료"
}
$B = @{
    # "응답이 끝났어요."
    done       = K 0xC751,0xB2F5,0xC774,0x20,0xB05D,0xB0AC,0xC5B4,0xC694,0x2E
    # "도구 실행 승인을 기다리고 있어요."
    permission = K 0xB3C4,0xAD6C,0x20,0xC2E4,0xD589,0x20,0xC2B9,0xC778,0xC744,0x20,0xAE30,0xB2E4,0xB9AC,0xACE0,0x20,0xC788,0xC5B4,0xC694,0x2E
    # "입력을 요청하고 있어요."
    question   = K 0xC785,0xB825,0xC744,0x20,0xC694,0xCCAD,0xD558,0xACE0,0x20,0xC788,0xC5B4,0xC694,0x2E
    # "입력을 기다리고 있어요."
    idle       = K 0xC785,0xB825,0xC744,0x20,0xAE30,0xB2E4,0xB9AC,0xACE0,0x20,0xC788,0xC5B4,0xC694,0x2E
    # "대화가 길어져서 자동으로 압축하고 있어요."
    compact    = K 0xB300,0xD654,0xAC00,0x20,0xAE38,0xC5B4,0xC838,0xC11C,0x20,0xC790,0xB3D9,0xC73C,0xB85C,0x20,0xC555,0xCD95,0xD558,0xACE0,0x20,0xC788,0xC5B4,0xC694,0x2E
    # "서브에이전트가 일을 마쳤어요."
    subagent   = K 0xC11C,0xBE0C,0xC5D0,0xC774,0xC804,0xD2B8,0xAC00,0x20,0xC77C,0xC744,0x20,0xB9C8,0xCCE4,0xC5B4,0xC694,0x2E
    # "백그라운드 세션이 끝났어요."
    background = K 0xBC31,0xADF8,0xB77C,0xC6B4,0xB4DC,0x20,0xC138,0xC158,0xC774,0x20,0xB05D,0xB0AC,0xC5B4,0xC694,0x2E
}
# StopFailure error types: title suffix and hint
$E = @{
    # "인증 실패" / "LiteLLM 토큰을 확인해 주세요."
    authentication_failed = @((K 0xC778,0xC99D,0x20,0xC2E4,0xD328), (K 0x4C,0x69,0x74,0x65,0x4C,0x4C,0x4D,0x20,0xD1A0,0xD070,0xC744,0x20,0xD655,0xC778,0xD574,0x20,0xC8FC,0xC138,0xC694,0x2E))
    # "잘못된 요청" / "컨텍스트 한도를 넘었을 수 있어요. /compact 후 다시 시도해 보세요."
    invalid_request       = @((K 0xC798,0xBABB,0xB41C,0x20,0xC694,0xCCAD), (K 0xCEE8,0xD14D,0xC2A4,0xD2B8,0x20,0xD55C,0xB3C4,0xB97C,0x20,0xB118,0xC5C8,0xC744,0x20,0xC218,0x20,0xC788,0xC5B4,0xC694,0x2E,0x20,0x2F,0x63,0x6F,0x6D,0x70,0x61,0x63,0x74,0x20,0xD6C4,0x20,0xB2E4,0xC2DC,0x20,0xC2DC,0xB3C4,0xD574,0x20,0xBCF4,0xC138,0xC694,0x2E))
    # "모델 없음" / "설정의 모델명을 확인해 주세요."
    model_not_found       = @((K 0xBAA8,0xB378,0x20,0xC5C6,0xC74C), (K 0xC124,0xC815,0xC758,0x20,0xBAA8,0xB378,0xBA85,0xC744,0x20,0xD655,0xC778,0xD574,0x20,0xC8FC,0xC138,0xC694,0x2E))
    # "요청 한도 초과" / "잠시 후 다시 시도해 주세요."
    rate_limit            = @((K 0xC694,0xCCAD,0x20,0xD55C,0xB3C4,0x20,0xCD08,0xACFC), (K 0xC7A0,0xC2DC,0x20,0xD6C4,0x20,0xB2E4,0xC2DC,0x20,0xC2DC,0xB3C4,0xD574,0x20,0xC8FC,0xC138,0xC694,0x2E))
    # "서버 과부하" / "잠시 후 다시 시도해 주세요."
    overloaded            = @((K 0xC11C,0xBC84,0x20,0xACFC,0xBD80,0xD558), (K 0xC7A0,0xC2DC,0x20,0xD6C4,0x20,0xB2E4,0xC2DC,0x20,0xC2DC,0xB3C4,0xD574,0x20,0xC8FC,0xC138,0xC694,0x2E))
    # "서버 오류" / "게이트웨이 상태를 확인해 주세요."
    server_error          = @((K 0xC11C,0xBC84,0x20,0xC624,0xB958), (K 0xAC8C,0xC774,0xD2B8,0xC6E8,0xC774,0x20,0xC0C1,0xD0DC,0xB97C,0x20,0xD655,0xC778,0xD574,0x20,0xC8FC,0xC138,0xC694,0x2E))
    # "출력 한도 초과" / "답변이 길어 중간에 끊겼어요."
    max_output_tokens     = @((K 0xCD9C,0xB825,0x20,0xD55C,0xB3C4,0x20,0xCD08,0xACFC), (K 0xB2F5,0xBCC0,0xC774,0x20,0xAE38,0xC5B4,0x20,0xC911,0xAC04,0xC5D0,0x20,0xB04A,0xACBC,0xC5B4,0xC694,0x2E))
    # "알 수 없는 오류"
    unknown               = @((K 0xC54C,0x20,0xC218,0x20,0xC5C6,0xB294,0x20,0xC624,0xB958), '')
}
$UnitMin = K 0xBD84  # "분"
$UnitSec = K 0xCD08  # "초"
$Dot     = K 0xB7    # "·"

# ---------- config (defaults apply when the file is missing or broken) ----------
$Cfg = $null
if (Test-Path $ConfigPath) {
    try { $Cfg = Get-Content $ConfigPath -Raw -Encoding UTF8 | ConvertFrom-Json } catch { $Cfg = $null }
}
function Opt([string]$Name, $Default) {
    if ($Cfg -and ($Cfg.PSObject.Properties.Name -contains $Name)) { return $Cfg.$Name }
    return $Default
}
function IsOn([string]$Cat) {
    $defaults = @{ done = $true; permission = $true; question = $true; idle = $true
                   error = $true; compact = $true; subagent = $false; background = $true }
    if ($Cfg -and $Cfg.events -and ($Cfg.events.PSObject.Properties.Name -contains $Cat)) {
        return [bool]$Cfg.events.$Cat
    }
    return [bool]$defaults[$Cat]
}

# ---------- helpers ----------
function Write-Log([string]$Line) {
    if (-not $DryRun -and -not (Opt 'log' $false)) { return }
    $stamp = (Get-Date).ToString('yyyy-MM-dd HH:mm:ss')
    if ($DryRun) { Write-Output "[$stamp] $Line"; return }
    try { Add-Content -Path $LogPath -Value "[$stamp] $Line" -Encoding UTF8 } catch { }
}
function Short([string]$s, [int]$n = 90) {
    if (-not $s) { return '' }
    $s = ($s -replace '[`*#>]', '' -replace '\s+', ' ').Trim()
    if ($s.Length -gt $n) { return $s.Substring(0, $n) + '...' }
    return $s
}
function Format-Duration([int]$sec) {
    if ($sec -lt 60) { return "$sec$UnitSec" }
    return ('{0}{1} {2}{3}' -f [math]::Floor($sec / 60), $UnitMin, ($sec % 60), $UnitSec)
}
function Test-Focused {
    $apps = @(Opt 'focusApps' @('WindowsTerminal'))
    try {
        if (-not ('CcNotify.Win' -as [type])) {
            Add-Type -Namespace CcNotify -Name Win -MemberDefinition @'
[DllImport("user32.dll")] public static extern IntPtr GetForegroundWindow();
[DllImport("user32.dll")] public static extern uint GetWindowThreadProcessId(IntPtr hWnd, out uint processId);
'@
        }
        $procId = [uint32]0
        [void][CcNotify.Win]::GetWindowThreadProcessId([CcNotify.Win]::GetForegroundWindow(), [ref]$procId)
        $name = (Get-Process -Id $procId).ProcessName
        return ($apps -contains $name)
    } catch { return $false }
}
function Load-ToastTypes {
    [Windows.UI.Notifications.ToastNotificationManager, Windows.UI.Notifications, ContentType = WindowsRuntime] | Out-Null
    [Windows.Data.Xml.Dom.XmlDocument, Windows.Data.Xml.Dom.XmlDocument, ContentType = WindowsRuntime] | Out-Null
}
function Show-Toast([string]$Title, [string]$Body, [string]$Tag, [string]$Group, [string]$Audio, [bool]$Long) {
    Load-ToastTypes
    $t = [Security.SecurityElement]::Escape($Title)
    $b = [Security.SecurityElement]::Escape($Body)
    $duration = if ($Long) { " duration='long'" } else { '' }
    $audioXml = if ($Audio) { "<audio src='$Audio'/>" } else { "<audio silent='true'/>" }
    $xml = New-Object Windows.Data.Xml.Dom.XmlDocument
    $xml.LoadXml("<toast$duration><visual><binding template='ToastGeneric'><text>$t</text><text>$b</text></binding></visual>$audioXml</toast>")
    $toast = New-Object Windows.UI.Notifications.ToastNotification $xml
    $toast.Tag   = $Tag
    $toast.Group = $Group
    [Windows.UI.Notifications.ToastNotificationManager]::CreateToastNotifier($AppId).Show($toast)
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
function Clear-SessionToasts([string]$Group) {
    try {
        Load-ToastTypes
        [Windows.UI.Notifications.ToastNotificationManager]::History.RemoveGroup($Group, $AppId)
    } catch { }
}

# ---------- read the hook event ----------
[Console]::InputEncoding = [System.Text.Encoding]::UTF8
$raw = [Console]::In.ReadToEnd()

# Toast notifications need Windows PowerShell 5.1. Claude Code prefers PowerShell 7
# (pwsh) when it is installed, so hand the event over to powershell.exe in that case.
if ($PSVersionTable.PSEdition -eq 'Core') {
    $winPs = Join-Path $env:SystemRoot 'System32\WindowsPowerShell\v1.0\powershell.exe'
    $fwd = @('-NoProfile', '-ExecutionPolicy', 'Bypass', '-File', $PSCommandPath)
    if ($DryRun) { $fwd += '-DryRun' }
    $raw | & $winPs @fwd
    exit 0
}

$data = $null
try { $data = $raw | ConvertFrom-Json } catch { }
if (-not $data) { exit 0 }

$evt     = [string]$data.hook_event_name
$sid     = [string]$data.session_id
$group   = 'cc-' + ($(if ($sid.Length -ge 8) { $sid.Substring(0, 8) } else { 'session' }))
$project = 'Claude Code'
if ($data.cwd) { $project = Split-Path ([string]$data.cwd) -Leaf }
$startFile = Join-Path $StateDir (($sid -replace '[^A-Za-z0-9-]', '') + '.start')

# UserPromptSubmit: remember when the turn started, clear old toasts. Never print anything here.
if ($evt -eq 'UserPromptSubmit') {
    if ($DryRun) { Write-Log "prompt: start recorded for $group"; exit 0 }
    try {
        New-Item -ItemType Directory -Force $StateDir | Out-Null
        Set-Content -Path $startFile -Value ([DateTime]::UtcNow.Ticks) -Encoding ASCII
        Get-ChildItem $StateDir -Filter '*.start' |
            Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-7) } | Remove-Item -Force
    } catch { }
    if (Opt 'clearOnPrompt' $true) { Clear-SessionToasts $group }
    exit 0
}

# ---------- decide which notification ----------
$cat = $null; $title = $null; $body = $null
$audio = 'ms-winsoundevent:Notification.Default'; $long = $false; $tag = $null

switch ($evt) {
    'Stop' {
        $cat = 'done'; $tag = 'turn'
        $title = $T.done; $body = $B.done
        if ($data.last_assistant_message) { $body = Short ([string]$data.last_assistant_message) }
        if (Test-Path $startFile) {
            try {
                $ticks = [long](Get-Content $startFile -Raw).Trim()
                $sec = [int]([DateTime]::UtcNow - [DateTime]::new($ticks, [DateTimeKind]::Utc)).TotalSeconds
                if ($sec -lt [int](Opt 'minDoneSeconds' 20)) {
                    Write-Log "skip done: ${sec}s < minDoneSeconds"
                    exit 0
                }
                $title = "$($T.done) ($(Format-Duration $sec))"
            } catch { }
        }
    }
    'StopFailure' {
        $cat = 'error'; $tag = 'error'; $long = $true
        $etype = 'unknown'
        foreach ($c in @($data.error_type, $data.error)) {
            if ($c -and $E.ContainsKey([string]$c)) { $etype = [string]$c; break }
        }
        $detail = ''
        foreach ($c in @($data.error_message, $data.error_details, $data.last_assistant_message)) {
            if ($c) { $detail = Short ([string]$c) 100; break }
        }
        $title = "$($T.error): $($E[$etype][0])"
        $body  = (@($E[$etype][1], $detail) | Where-Object { $_ }) -join ' '
        if (-not $body) { $body = $etype }
    }
    'Notification' {
        $nt  = [string]$data.notification_type
        $msg = [string]$data.message
        if (-not $nt) {
            if ($msg -match 'permission') { $nt = 'permission_prompt' }
            elseif ($msg -match 'waiting for your input') { $nt = 'idle_prompt' }
        }
        switch ($nt) {
            'permission_prompt' {
                $cat = 'permission'; $tag = 'ask'; $long = $true
                $audio = 'ms-winsoundevent:Notification.Reminder'
                $title = $T.permission; $body = $(if ($msg) { Short $msg } else { $B.permission })
            }
            { $_ -in 'elicitation_dialog', 'elicitation_url_dialog', 'agent_needs_input' } {
                $cat = 'question'; $tag = 'ask'; $long = $true
                $audio = 'ms-winsoundevent:Notification.Reminder'
                $title = $T.question; $body = $(if ($msg) { Short $msg } else { $B.question })
            }
            'idle_prompt' {
                $cat = 'idle'; $tag = 'turn'; $audio = $null
                $title = $T.idle; $body = $B.idle
            }
            'agent_completed' {
                $cat = 'background'; $tag = 'bg'
                $title = $T.background; $body = $(if ($msg) { Short $msg } else { $B.background })
            }
        }
    }
    'SubagentStop' {
        $cat = 'subagent'; $tag = 'sub'; $audio = $null
        $title = $T.subagent
        $who = [string]$data.agent_type
        $what = $(if ($data.last_assistant_message) { Short ([string]$data.last_assistant_message) 70 } else { $B.subagent })
        $body = $(if ($who) { "${who}: $what" } else { $what })
    }
    'PreCompact' {
        $cat = 'compact'; $tag = 'compact'; $audio = $null
        $title = $T.compact; $body = $B.compact
    }
}

if (-not $cat) { Write-Log "ignore: $evt $($data.notification_type)"; exit 0 }
if (-not (IsOn $cat)) { Write-Log "skip ${cat}: turned off in config"; exit 0 }
if (-not (Opt 'sound' $true)) { $audio = $null }
if ((Opt 'skipWhenFocused' $false) -and -not $DryRun -and (Test-Focused)) {
    Write-Log "skip ${cat}: terminal is focused"; exit 0
}

$fullTitle = "$title $Dot $project"
Write-Log "show ${cat}: $fullTitle | $body"
if ($DryRun) { exit 0 }

try { Show-Toast $fullTitle $body $tag $group $audio $long }
catch { Show-Balloon $fullTitle $body }
exit 0
```

### 스크립트가 하는 일

- **한글 문구는 문자 코드로, 원래 글자는 주석으로 적었어요.** `K 0xC791,0xC5C5,...`가 실행할 때 "작업 완료" 같은 글자로 바뀌고, 옆이나 위의 주석에 원래 한글이 적혀 있어요. 코드 부분은 영문과 숫자로만 되어 있어서, Windows PowerShell 5.1이 어떤 인코딩으로 읽어도 알림 제목이 깨지지 않아요.
- **한글 주석은 큰따옴표로 감쌌어요.** 인코딩이 맞지 않게 읽히면 한글 바로 뒤의 글자 하나가 함께 깨질 수 있어요. 그 자리에 닫는 따옴표가 있어서 줄바꿈이 지켜지고, 주석이 다음 줄 코드를 삼키지 않아요.
- **PowerShell 7에서 실행되면 Windows PowerShell 5.1로 넘겨요.** 토스트 알림은 5.1에서만 되기 때문이에요.
- **이벤트를 보고 알림 종류를 정해요.** `hook_event_name`과 `notification_type`을 보고 8가지 중 하나로 나눈 뒤, 설정 파일에서 꺼둔 종류면 조용히 끝내요.
- **걸린 시간을 재요.** 메시지를 보낼 때(`UserPromptSubmit`) 시작 시각을 임시 폴더에 적어두고, 응답이 끝날 때(`Stop`) 차이를 계산해요. 기준보다 짧으면 알림을 생략하고, 길면 제목에 걸린 시간을 붙여요.
- **알림이 쌓이지 않게 해요.** 알림마다 세션 단위 그룹과 종류별 태그를 달아요. 같은 세션에서 같은 태그의 알림이 오면 새 알림이 이전 것을 대신하고, 메시지를 다시 보내면 그 세션의 알림을 알림 센터에서 한꺼번에 지워요.
- **어떤 경우에도 Claude Code를 방해하지 않아요.** 표준 출력에는 아무것도 쓰지 않고 항상 `exit 0`으로 끝나요. 토스트 알림이 실패하면 트레이 풍선 알림으로 대신해요.
- **`-DryRun`으로 미리 볼 수 있어요.** 알림을 띄우지 않고, 어떤 알림을 띄울지(또는 왜 생략하는지)만 화면에 보여줘요.

## 3단계. 직접 실행해 보기

Hook에 걸기 전에 가짜 이벤트를 넣어서, 알림 종류마다 제대로 뜨는지 먼저 확인해요. Windows Terminal의 PowerShell 탭에 아래 함수를 붙여 넣어요. 이 창을 닫기 전까지 `Send-TestEvent`를 쓸 수 있어요.

```powershell
$ps1 = "$env:USERPROFILE\.claude\hooks\notify.ps1"
function Send-TestEvent([string]$Json, [switch]$DryRun) {
    $extra = @()
    if ($DryRun) { $extra += '-DryRun' }
    $Json | powershell.exe -NoProfile -ExecutionPolicy Bypass -File $ps1 @extra
}
```

### 종류별로 띄워 보기

한 줄씩 실행하면서 화면 오른쪽 아래를 봐요.

```powershell
# 작업 완료
Send-TestEvent '{"hook_event_name":"Stop","session_id":"test-0001","cwd":"C:/work/demo","last_assistant_message":"Refactoring done. 3 files changed."}'

# 승인 필요
Send-TestEvent '{"hook_event_name":"Notification","notification_type":"permission_prompt","message":"Claude needs your permission to use Bash","session_id":"test-0001","cwd":"C:/work/demo"}'

# 오류로 중단
Send-TestEvent '{"hook_event_name":"StopFailure","error_type":"authentication_failed","error_message":"401 Invalid API key","session_id":"test-0001","cwd":"C:/work/demo"}'

# 대화 압축
Send-TestEvent '{"hook_event_name":"PreCompact","trigger":"auto","session_id":"test-0001","cwd":"C:/work/demo"}'
```

| 실행한 것 | 알림 제목 | 알림 본문 | 소리 |
| --- | --- | --- | --- |
| 작업 완료 | 작업 완료 · demo | Refactoring done. 3 files changed. | 기본 소리 |
| 승인 필요 | 승인 필요 · demo | Claude needs your permission to use Bash | 알림 소리 |
| 오류로 중단 | 오류로 중단: 인증 실패 · demo | LiteLLM 토큰을 확인해 주세요. 401 Invalid API key | 기본 소리 |
| 대화 압축 | 대화 압축 중 · demo | 대화가 길어져서 자동으로 압축하고 있어요. | 없음 |

### 걸린 시간과 알림 정리 확인하기

```powershell
Send-TestEvent '{"hook_event_name":"UserPromptSubmit","session_id":"test-0001","cwd":"C:/work/demo"}'
Start-Sleep -Seconds 25
Send-TestEvent '{"hook_event_name":"Stop","session_id":"test-0001","cwd":"C:/work/demo"}'
```

1. 첫 줄을 실행하면 위에서 띄운 알림들이 알림 센터(`Win + N`)에서 사라져요. 메시지를 보낸 것처럼 시작 시각도 기록돼요.
2. 25초 뒤 **작업 완료 (25초) · demo** 알림이 떠요.
3. `Start-Sleep`을 5초로 줄여서 다시 해 보면, 기준(20초)보다 짧아서 알림이 뜨지 않아야 해요.

### 알림 없이 판단만 보기

`-DryRun`을 붙이면 알림을 띄우지 않고, 어떤 알림을 띄울지 또는 왜 생략하는지만 출력해요. 서브에이전트 알림은 기본으로 꺼져 있어서 이렇게 나와야 해요.

```powershell
Send-TestEvent '{"hook_event_name":"SubagentStop","agent_type":"Explore","session_id":"test-0001","cwd":"C:/work/demo"}' -DryRun
# [2026-10-28 10:52:31] skip subagent: turned off in config
```

## 4단계. Hook 등록하기

스크립트 하나를 이벤트 6개에 걸어요. `%USERPROFILE%\.claude\settings.json`을 열고, `env`와 같은 높이에 아래 `hooks` 블록을 넣어요. 경로를 `USERPROFILE` 환경변수로 적어서, 계정 이름과 상관없이 그대로 복사해 쓰면 돼요.

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          { "type": "command", "shell": "powershell", "async": true,
            "command": "& \"$env:USERPROFILE\\.claude\\hooks\\notify.ps1\"" }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          { "type": "command", "shell": "powershell", "async": true,
            "command": "& \"$env:USERPROFILE\\.claude\\hooks\\notify.ps1\"" }
        ]
      }
    ],
    "StopFailure": [
      {
        "hooks": [
          { "type": "command", "shell": "powershell", "async": true,
            "command": "& \"$env:USERPROFILE\\.claude\\hooks\\notify.ps1\"" }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "permission_prompt|idle_prompt|elicitation_dialog|elicitation_url_dialog|agent_needs_input|agent_completed",
        "hooks": [
          { "type": "command", "shell": "powershell", "async": true,
            "command": "& \"$env:USERPROFILE\\.claude\\hooks\\notify.ps1\"" }
        ]
      }
    ],
    "SubagentStop": [
      {
        "hooks": [
          { "type": "command", "shell": "powershell", "async": true,
            "command": "& \"$env:USERPROFILE\\.claude\\hooks\\notify.ps1\"" }
        ]
      }
    ],
    "PreCompact": [
      {
        "matcher": "auto",
        "hooks": [
          { "type": "command", "shell": "powershell", "async": true,
            "command": "& \"$env:USERPROFILE\\.claude\\hooks\\notify.ps1\"" }
        ]
      }
    ]
  }
}
```

- **경로는 `$env:USERPROFILE`로 적어요.** `"shell": "powershell"`이면 Claude Code가 `command`를 PowerShell로 실행해서, `$env:USERPROFILE`이 `C:\Users\홍길동` 같은 실제 경로로 바뀌어요. `%USERPROFILE%`은 CMD 문법이라 PowerShell에서는 풀리지 않아요.
- **경로 앞의 `&`를 빼지 마세요.** 따옴표로 감싼 경로를 실행하라는 뜻이에요. 빼면 PowerShell이 경로 글자만 출력하고 스크립트는 실행되지 않아요.
- **`"shell": "powershell"`도 꼭 적어요.** 빠지면 Git Bash가 깔린 PC에서는 Bash로 실행돼서 `$env:` 표기가 동작하지 않아요.
- **PowerShell 7이 깔려 있어도 괜찮아요.** Claude Code는 `pwsh`가 있으면 그걸로 Hook을 실행하는데, 토스트 알림은 Windows PowerShell 5.1에서만 돼요. 그래서 스크립트가 `pwsh`에서 실행되면 이벤트를 `powershell.exe`로 넘겨서 알림을 띄워요.
- **실행 정책은 따로 신경 쓰지 않아도 돼요.** Claude Code가 PowerShell을 띄울 때 `-ExecutionPolicy Bypass`를 붙여요. 단, 그룹 정책으로 막혀 있으면 풀리지 않아요.
- **선택 편의 기본 알림을 쓰고 있었다면** 기존 `Stop`, `Notification` 블록은 지우고 이걸로 바꿔요. 남겨두면 같은 순간에 알림이 두 번 떠요.
- **`async: true`** 는 알림을 띄우는 동안 Claude Code를 붙잡지 않게 해요. 메시지를 보낼 때마다 실행되는 `UserPromptSubmit`도 응답을 늦추지 않아요.
- **`Notification`의 matcher** 는 이 스크립트가 다루는 종류만 골라요. 로그인 완료 같은 다른 알림에는 스크립트가 아예 실행되지 않아요.
- **`PreCompact`의 matcher `auto`** 는 자동 압축만 잡아요. 내가 직접 `/compact`를 실행할 때는 알릴 필요가 없으니까요.
- 알림 종류를 끄고 싶을 때 여기서 블록을 지울 필요는 없어요. `notify-config.json`에서 끄면 돼요.

저장한 뒤 `claude doctor`를 돌려 설정 파일에 오류가 없는지 확인해요.

## 5단계. Claude Code에서 확인하기

1. Claude Code를 새로 실행하고 `/hooks`를 입력해요. `UserPromptSubmit`, `Stop`, `StopFailure`, `Notification`, `SubagentStop`, `PreCompact` 6곳에 Hook이 User settings 출처로 보이면 등록된 거예요.
2. 20초 넘게 걸릴 만한 일을 시켜요. 예를 들어 "이 폴더 구조를 분석해서 정리해 줘"라고 보내고 다른 창으로 넘어가면, 끝났을 때 **작업 완료 (1분 5초) · 프로젝트명** 같은 알림이 떠요.
3. 승인이 필요한 명령을 시키고 승인 창을 6초 넘게 그대로 두면 **승인 필요** 알림이 알림 소리와 함께 떠요.
4. 응답이 끝난 뒤 60초 동안 아무것도 입력하지 않으면 **입력 대기 중** 알림이 소리 없이 작업 완료 알림 자리를 대신해요.
5. 새 메시지를 보내면 그 세션에서 띄웠던 알림이 알림 센터(`Win + N`)에서 사라져요.

오류 알림까지 보고 싶다면, 전역 설정의 `ANTHROPIC_AUTH_TOKEN` 끝에 글자 하나를 덧붙여 저장한 뒤 아무 질문이나 해 보세요. **오류로 중단: 인증 실패** 알림이 뜨면 성공이에요. 확인이 끝나면 토큰을 꼭 원래대로 돌려놔요.

## 입맛대로 바꾸기

대부분은 `notify-config.json`만 고치면 돼요. 저장하면 다음 알림부터 바로 반영돼요.

### 알림이 너무 많을 때

```json
{
  "minDoneSeconds": 60,
  "events": { "idle": false, "compact": false }
}
```

- 1분보다 짧게 끝난 응답은 알리지 않고, 입력 대기와 대화 압축 알림을 꺼요.
- 설정 파일에 적지 않은 키는 기본값을 따라가서, 바꿀 키만 적어도 돼요.

### 터미널을 보고 있을 땐 알림이 필요 없을 때

```json
{
  "skipWhenFocused": true,
  "focusApps": ["WindowsTerminal", "Code"]
}
```

`focusApps`에 있는 앱이 맨 앞에 있으면 알림을 띄우지 않아요. 프로세스 이름은 작업 관리자의 **세부 정보** 탭에서 확장자(`.exe`)를 뺀 이름이에요. VS Code 터미널에서 Claude Code를 쓴다면 `Code`를 더해요.

### 소리 바꾸기

모든 소리를 끄려면 `"sound": false`면 충분해요. 종류별로 소리를 바꾸려면 스크립트에서 `$audio = 'ms-winsoundevent:Notification.Reminder'` 같은 줄의 값을 바꿔요. Windows가 기본으로 제공하는 소리는 이렇게 있어요.

| 값 | 느낌 |
| --- | --- |
| `ms-winsoundevent:Notification.Default` | Windows 기본 알림음 |
| `ms-winsoundevent:Notification.Reminder` | 일정 알림처럼 조금 더 눈에 띄는 소리 |
| `ms-winsoundevent:Notification.IM` | 메신저 메시지 소리 |
| `ms-winsoundevent:Notification.Mail` | 메일 도착 소리 |
| `ms-winsoundevent:Notification.SMS` | 문자 메시지 소리 |

### 알림 문구 바꾸기

문구는 스크립트 위쪽 `$T`(제목), `$B`(본문), `$E`(오류 제목과 대처 방법) 표에 모여 있어요. 코드에 한글을 그대로 적으면 다시 깨지니까, 아래 명령으로 문자 코드로 바꿔서 `K` 뒤에 붙여 넣어요.

```powershell
('작업 끝'.ToCharArray() | ForEach-Object { '0x{0:X}' -f [int]$_ }) -join ','
# 0xC791,0xC5C5,0x20,0xB05D
```

예를 들어 `done = K 0xC791,0xC5C5,0x20,0xB05D  # "작업 끝"`으로 바꾸면 작업 완료 알림 제목이 "작업 끝"으로 나와요. 주석에 원래 한글을 남길 때는 지금처럼 큰따옴표로 감싸고, 닫는 따옴표로 줄을 끝내요.

### 오래 띄워 둘 알림 바꾸기

승인 필요, 답변 필요, 오류 알림은 `$long = $true`라서 알림 센터로 넘어가기 전까지 25초쯤 화면에 머물러요. 다른 종류도 오래 두고 싶다면 그 종류의 분기에 `$long = $true`를 더하면 돼요.

## 알림이 안 뜰 때

먼저 3단계의 `Send-TestEvent`로 직접 실행해 봐요. 직접 실행해도 안 뜨면 Windows나 스크립트 문제, 직접 실행은 되는데 Claude Code에서만 안 뜨면 Hook 등록 문제예요.

### 로그 남기기

`notify-config.json`에서 `"log": true`로 바꾸면, 알림을 띄우거나 생략할 때마다 `%USERPROFILE%\.claude\hooks\notify.log`에 이유가 남아요.

```text
[2026-10-28 11:02:10] show done: 작업 완료 (1분 5초) · my-project | Refactoring done. 3 files changed.
[2026-10-28 11:03:40] skip done: 8s < minDoneSeconds
[2026-10-28 11:05:02] skip subagent: turned off in config
```

로그에 아무 줄도 없다면 스크립트가 실행조차 안 된 거예요. 이때는 `claude --debug`로 실행해서 `%USERPROFILE%\.claude\debug\` 아래 로그에 Hook 실행 결과가 남는지 봐요. 원인을 찾았다면 로그는 다시 꺼 두세요.

### 자주 만나는 문제

| 증상 | 원인과 해결 |
| --- | --- |
| 직접 실행해도 아무 알림이 없어요 | Windows 설정 > 시스템 > 알림에서 알림이 켜져 있는지, 보낸 사람 목록에서 Windows PowerShell이 허용돼 있는지, 방해 금지(Windows 10은 집중 지원)가 꺼져 있는지 확인해요 |
| 스크립트를 실행할 수 없다는 에러가 나요 | `Get-ExecutionPolicy -List`에서 `MachinePolicy`나 `UserPolicy`가 막혀 있으면 그룹 정책이 차단하는 거예요. `-ExecutionPolicy Bypass`로도 풀리지 않으니 IT 지원 창구에 문의해요 |
| 작업 완료 알림이 안 와요 | 응답이 `minDoneSeconds`보다 짧았을 가능성이 커요. 로그에 `skip done`이 있는지 보고, 필요하면 기준을 낮춰요 |
| 같은 알림이 두 번씩 떠요 | 선택 편의 기존 `Stop`, `Notification` Hook이 남아 있거나, 프로젝트 설정에도 같은 Hook이 있어요. `/hooks`에서 출처를 보고 하나만 남겨요 |
| 알림 제목의 한글이 깨져요 | 주석이 아닌 코드에 한글을 직접 적었거나, 한글 주석 끝의 닫는 따옴표가 빠졌어요. `K 0x...` 문자 코드로 바꾸고, 한글 주석은 큰따옴표로 감싸요 |
| 승인 필요 알림이 늦게 와요 | 정상이에요. Claude Code는 승인 창이 6초쯤 그대로 있을 때 알림 이벤트를 보내요 |
| 오류 알림이 늘 "알 수 없는 오류"로 나와요 | Claude Code 버전에 따라 오류 종류를 담는 필드가 다를 수 있어요. 본문 뒤에 붙은 게이트웨이 메시지로 원인을 판단하고, `claude update` 후 다시 확인해 봐요 |
| 메시지를 보내도 알림 센터에 알림이 남아요 | `clearOnPrompt`가 `true`인지 확인해요. 같은 세션에서 띄운 알림만 지우기 때문에, 다른 세션의 알림은 그대로 남아요 |
| `skipWhenFocused`가 동작하지 않아요 | 회사 보안 정책이 PowerShell의 `Add-Type`을 막으면 포커스를 확인할 수 없어요. 이때는 생략 기능만 꺼지고 알림은 정상적으로 떠요 |

## 참고한 문서

- [Claude Code Hooks 레퍼런스](https://code.claude.com/docs/en/hooks.md): 이벤트 목록, matcher 값, `async`와 `args` 설정
- [Claude Code Hooks 가이드](https://code.claude.com/docs/en/hooks-guide.md): Notification 종류별로 알림이 오는 시점, Hook 제한 사항
- [Claude Code 설정 파일과 우선순위](https://code.claude.com/docs/en/settings.md)
- [StopFailure Hook 정리 (agentpatterns.ai)](https://agentpatterns.ai/tool-engineering/stopfailure-hook/): 오류 이벤트의 입력 필드 예시
