# 2026-07-13 Kanata macOS 동작 불량 해결 기록

## 최종 증상

Kanata 프로세스가 떠 있거나 config validation은 통과하지만 실제 키 매핑이 적용되지 않았다.

주요 로그:

```text
config file is valid
Init: catching only releases and sending immediately
connect_failed asio.system:2
IOHIDDeviceOpen error: (iokit/common) exclusive access and device already open Apple Internal Keyboard / Trackpad
Waiting for DriverKit virtual keyboard...
output backend unavailable — releasing input devices
```

## 결론

직접 원인은 **Karabiner VirtualHID daemon / IPC 상태가 꼬여 Kanata가 출력 백엔드에 연결하지 못한 것**이었다.

해결은 Kanata를 모두 끄고, Karabiner VirtualHID daemon을 재시작한 뒤 Kanata를 다시 실행하는 것이었다.

## 진단 순서

### 1. Kanata 설치와 실행 상태 확인

```bash
which kanata
ps aux | grep -i '[k]anata'
launchctl list | grep -i kanata
```

확인된 바이너리:

```text
/opt/homebrew/bin/kanata
```

### 2. launchd 중복 등록 확인

두 종류의 launchd 등록이 있었다.

- User LaunchAgent: `~/Library/LaunchAgents/com.example.kanata.plist`
- System LaunchDaemon: `/Library/LaunchDaemons/com.example.kanata.plist`

macOS에서 Kanata는 Karabiner VirtualHID의 root-only IPC를 쓰므로 일반 유저 LaunchAgent는 실패했다.

에러:

```text
Permission denied ["/Library/Application Support/org.pqrs/tmp/rootonly/vhidd_server"]
kanata is not running as root
```

조치:

```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.example.kanata.plist
rm ~/Library/LaunchAgents/com.example.kanata.plist
```

정상 실행 대상은 System LaunchDaemon이다.

```bash
launchctl print system/com.example.kanata | grep -E 'state =|pid =|runs =|last exit'
```

### 3. config 위치 확인

System LaunchDaemon은 이 config를 보고 있었다.

```text
/Users/devkade/.config/kanata/kanata.kbd
```

확인 명령:

```bash
launchctl print system/com.example.kanata | grep -A5 arguments
plutil -p /Library/LaunchDaemons/com.example.kanata.plist
```

### 4. 일반 유저로 직접 실행하면 실패함

아래처럼 실행하면 root-only IPC 접근 권한이 없어 실패한다.

```bash
kanata -c kanata.kbd
```

올바른 foreground 테스트:

```bash
sudo /opt/homebrew/bin/kanata -c /Users/devkade/.config/kanata/kanata.kbd
```

### 5. Karabiner 장치 목록 확인

```bash
/opt/homebrew/bin/kanata -l
```

확인된 장치:

```text
Apple Internal Keyboard / Trackpad
Karabiner DriverKit VirtualHIDKeyboard 1.8.0
```

Kanata가 Karabiner 가상 출력 장치를 입력 대상으로 잡지 않게 config에 실제 키보드만 include하도록 추가했다.

```lisp
(defcfg
  process-unmapped-keys yes
  ;; macOS: only grab the real keyboard, not Karabiner's virtual output device.
  macos-dev-names-include (
    "Apple Internal Keyboard / Trackpad"
  )
)
```

config 검증:

```bash
/opt/homebrew/bin/kanata --check -c /Users/devkade/.config/kanata/kanata.kbd
```

### 6. Karabiner-Elements Core 충돌 여부 확인

Karabiner-Elements Core Service가 실제 키보드를 잡을 수 있어 일단 종료했다.

```bash
sudo pkill -f 'Karabiner.*Core-Service'
pkill -f karabiner_console_user_server
pkill -f Karabiner-NotificationWindow
ps aux | grep -iE '[k]arabiner|[v]hid'
```

남아도 되는 프로세스:

```text
Karabiner-VirtualHIDDevice-Daemon
org.pqrs.Karabiner-DriverKit-VirtualHIDDevice
```

하지만 Core Service를 끈 뒤에도 `connect_failed asio.system:2`가 계속 났으므로 최종 원인은 Core 충돌만은 아니었다.

### 7. 최종 해결: VirtualHID daemon 재시작

Kanata 종료:

```bash
sudo pkill -x kanata
```

Karabiner VirtualHID daemon 재시작:

```bash
sudo launchctl kickstart -k system/org.pqrs.service.daemon.Karabiner-VirtualHIDDevice-Daemon
```

필요 시 드라이버 force activate:

```bash
sudo /Applications/.Karabiner-VirtualHIDDevice-Manager.app/Contents/MacOS/Karabiner-VirtualHIDDevice-Manager forceActivate
```

그 뒤 foreground 실행:

```bash
sudo /opt/homebrew/bin/kanata -c /Users/devkade/.config/kanata/kanata.kbd
```

이후 동작 확인됨.

## 정상화 후 daemon으로 복귀

foreground 테스트가 성공하면 `Ctrl-C`로 끄고 System LaunchDaemon을 다시 켠다.

```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/com.example.kanata.plist
```

이미 등록되어 있으면:

```bash
sudo launchctl kickstart -k system/com.example.kanata
```

확인:

```bash
launchctl print system/com.example.kanata | grep -E 'state =|pid =|runs =|last exit'
```

정상 기준:

```text
state = running
pid = ...
```

## 빠른 복구 절차

다음에 같은 증상이 나면 이 순서로 시도한다.

```bash
sudo pkill -x kanata
sudo launchctl kickstart -k system/org.pqrs.service.daemon.Karabiner-VirtualHIDDevice-Daemon
sudo /Applications/.Karabiner-VirtualHIDDevice-Manager.app/Contents/MacOS/Karabiner-VirtualHIDDevice-Manager forceActivate
sudo launchctl kickstart -k system/com.example.kanata
```

그래도 안 되면 foreground로 직접 확인한다.

```bash
sudo /opt/homebrew/bin/kanata --debug -c /Users/devkade/.config/kanata/kanata.kbd
```

## 주의 사항

- `kanata -c ...`를 일반 유저로 실행하면 macOS에서 실패할 수 있다. `sudo` 또는 System LaunchDaemon을 사용한다.
- `~/Library/LaunchAgents/com.example.kanata.plist`는 사용하지 않는다.
- 실제 사용 config는 `/Users/devkade/.config/kanata/kanata.kbd`다.
- Homebrew Kanata는 현재 `NOTE: kanata was compiled to never allow cmd`를 출력한다. `lmet`, `rmet`, `Cmd+C`류 매핑은 별도 `cmd` feature 빌드가 필요할 수 있다.
- `Karabiner DriverKit VirtualHIDKeyboard 1.8.0` 표시는 재설치 후에도 유지될 수 있으며, 이번 문제의 직접 원인으로 확정하지 않는다.
