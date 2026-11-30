AgentUsage v0.2.9

Codex·Claude 잔여 한도와 Mac 상태를 함께 보여주는 메뉴 막대 앱입니다.

- **인증 다시 읽기 결과가 보입니다.** 버튼 옆에 진행 상태("키체인 허용 창을 확인하세요")와 마지막 시도 시각을 표시해, 같은 오류가 반복돼도 실제로 다시 읽었는지 알 수 있습니다.
- **만료된 로그인 안내.** 저장된 토큰이 만료돼 다시 읽어도 해결되지 않는 경우, `claude` 또는 `codex`를 한 번 실행해 로그인을 갱신하라고 안내합니다. AgentMeter는 토큰을 직접 갱신하지 않습니다.
- **Codex에도 인증 다시 읽기 버튼**을 추가했습니다.
- Claude 키체인 허용 창이 열려 있는 동안에도 Codex 한도 조회가 멈추지 않습니다.

Apple Silicon / macOS 14 이상을 지원합니다. 설치되는 앱 이름은 AgentMeter입니다. 이 빌드는 ad-hoc 서명이며 Apple 공증이 없습니다. 업데이트 후 Claude 연결 시 키체인 허용 창이 다시 나타날 수 있습니다.

설치:

```sh
curl -fL https://github.com/HyeonjinBack/AgentUsage/releases/latest/download/install.sh -o /tmp/agentusage-install.sh
bash /tmp/agentusage-install.sh
open "$HOME/Applications/AgentMeter.app"
```

개인정보 검사에서 개인 홈 경로·인증 토큰·개인 키가 발견되지 않았습니다. 실제 로그인 파일·계정 데이터·로컬 설정은 배포 파일에 포함하지 않습니다.
