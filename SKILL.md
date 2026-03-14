# secret-input Skill

비밀 키나 민감한 값을 Discord를 거치지 않고 안전하게 입력받는 스킬.

로컬 HTTP 서버 + Cloudflare Tunnel을 통해 HTTPS 폼 페이지를 제공하고,
입력받은 값을 `openclaw config set`으로 저장한다.

## 언제 사용하나

- API 키, 토큰, 패스워드 등 민감한 값을 등록할 때
- GW님이 Discord에 키값을 직접 입력하지 않아도 되도록 할 때
- 예: FAL_KEY, Notion API key, OpenAI key 등

## 현재 활성 터널

→ `workspace/TUNNELS.md` 참조 (에이전트가 자동 관리)

## 실행 방법

```bash
python3 <skill_dir>/scripts/secret_server.py \
  --config-key "env.FAL_KEY" \
  --label "FAL_KEY"
```

### 파라미터
- `--config-key`: openclaw config 저장 경로 (dot notation)
  - 예: `env.FAL_KEY`, `env.OPENAI_KEY`, `channels.discord.token`
- `--label`: 폼에 표시될 사람이 읽을 수 있는 이름
- `--service`: TUNNELS.md에 기록될 서비스명 (기본값: `secret-input`)

## 에이전트 실행 절차

1. 아래 명령을 background exec으로 실행
2. stdout에서 `SECRET_URL:` 접두사 라인 추출 → GW님께 URL 전달
3. `SECRET_SAVED:` 라인이 나오면 저장 완료
4. 게이트웨이 재시작 필요 여부 확인 (일부 키는 재시작 필요)

```python
# 예시 background exec
python3 /opt/homebrew/lib/node_modules/openclaw/skills/secret-input/scripts/secret_server.py \
  --config-key "env.FAL_KEY" \
  --label "FAL_KEY"
```

## TUNNELS.md 구조

`workspace/TUNNELS.md`에 현재 활성 터널 목록이 기록된다.
에이전트는 이 파일을 읽어 현재 열려있는 터널 URL을 확인할 수 있다.
서버 종료 시 자동으로 해당 항목이 제거된다.

## 보안 특성

- Discord에 키값이 전혀 남지 않음
- HTTPS (Cloudflare TLS) 전송
- URL에 일회용 토큰 포함 (추측 불가)
- 제출 즉시 서버 종료
- Cloudflare 무계정 Quick Tunnel 사용 (재부팅 시 URL 변경됨 — TUNNELS.md가 이를 추적)

## 주의사항

- 컴퓨터 재부팅 시 서버가 종료되고 Cloudflare URL이 변경됨
- 재입력 필요 시 스킬을 다시 실행하면 새 URL이 생성됨
- TUNNELS.md는 현재 살아있는 터널만 기록 (과거 URL 아님)
