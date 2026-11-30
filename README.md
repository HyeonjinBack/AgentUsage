# AgentUsage

**Codex랑 Claude Code, 오늘 얼마나 더 쓸 수 있지?**
메뉴 막대에서 남은 한도와 초기화까지 남은 시간을 바로 보여주는 Mac 앱입니다.

- 5시간 한도와 주간 한도를 한눈에 볼 수 있어요.
- 이미 로그인한 계정을 그대로 씁니다. 따로 설정할 게 없어요.
- CPU, 메모리, 배터리도 같이 보여줘요.

> Apple Silicon Mac, macOS 14 이상에서 동작합니다.

## 설치

터미널에 아래 세 줄을 붙여 넣으세요.

```sh
curl -fL https://github.com/HyeonjinBack/AgentUsage/releases/latest/download/install.sh -o /tmp/agentusage-install.sh
bash /tmp/agentusage-install.sh
open "$HOME/Applications/AgentMeter.app"
```

처음 실행할 때 macOS가 앱을 막으면 **시스템 설정 → 개인정보 보호 및 보안**에서 **그래도 열기**를 눌러 주세요.

## 사용법

1. 메뉴 막대의 AgentMeter 아이콘을 누릅니다.
2. **한도 확인 시작**을 누릅니다.
3. Claude 쪽에서 키체인 허용 창이 뜨면 **허용**을 누릅니다.

끝입니다. 이후에는 3분마다 알아서 새로 확인해요.

메뉴 막대 숫자는 **위가 5시간 한도, 아래가 주간 한도**의 남은 양입니다. `—`가 보이면 아직 확인하지 못했거나 오래된 값이에요.

## 자주 묻는 질문

**"로그인이 만료됐습니다"가 계속 떠요.**
터미널에서 `claude`나 `codex`를 한 번 실행한 다음, 앱에서 **인증 다시 읽기**를 눌러 주세요. AgentMeter는 로그인을 직접 갱신하지 않아서 원래 도구가 먼저 갱신해 줘야 합니다.

**앱을 껐다 켜면 Claude가 다시 연결해 달래요.**
정상이에요. 자동 확인 중에는 키체인에 접근하지 않도록 만들어서, 앱을 켤 때마다 **Claude 연결 / 인증 다시 읽기**를 한 번 눌러야 합니다.

**업데이트했더니 키체인 허용 창이 또 떠요.**
정상이에요. 새 버전은 다른 앱으로 인식돼서 한 번 더 허용해 주시면 됩니다.

**제 로그인 정보는 안전한가요?**
로그인 정보는 한도를 확인하는 데만 쓰고 어디에도 저장하거나 보내지 않습니다. 원래 로그인 파일이나 키체인도 건드리지 않아요. 자세한 내용은 [개인정보 안내](docs/privacy.md)에 있습니다.

<details>
<summary><b>개발자용 정보</b> (동작 방식, 직접 빌드)</summary>

### 동작 방식

| 서비스 | 읽는 로그인 정보 | 조회 주소 |
|---|---|---|
| Codex | `~/.codex/auth.json` | `chatgpt.com/backend-api/wham/usage` |
| Claude | macOS 키체인 `Claude Code-credentials` | `api.anthropic.com/api/oauth/usage` |

두 주소 모두 공개 API가 아니라서 서비스가 바뀌면 동작하지 않을 수 있습니다. Codex는 파일 기반 ChatGPT 로그인만 지원합니다.

### 직접 빌드

```sh
swift test
bash Scripts/build-app.sh
open dist/AgentMeter.app
```

릴리스 절차는 [docs/releasing.md](docs/releasing.md)를 참고하세요.

</details>

## 라이선스

MIT License. 아이콘은 [Lobe Icons](https://github.com/lobehub/lobe-icons)(MIT)를 사용하며, 서비스를 구분하기 위한 것으로 제휴를 의미하지 않습니다.
