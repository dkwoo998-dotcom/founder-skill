# Founder 스킬 설치 안내 (dkwoo998-dotcom 사본)

원본: https://github.com/Jakeschincariol/founder-skill (MIT 라이선스, 원저작자 Jake Schincariol)

## 1. Claude Code (다른 컴퓨터)

```
/plugin marketplace add dkwoo998-dotcom/founder-skill
/plugin install founder-skill@founder-skill
```

설치 후 `/founder-skill:founder-board` 형태로 사용합니다.

`/founder-board`처럼 짧게 쓰려면 아래 방식으로 설치합니다.

```bash
git clone https://github.com/dkwoo998-dotcom/founder-skill.git
mkdir -p ~/.claude/skills && cp -r founder-skill/skills/founder-* ~/.claude/skills/
```

## 2. 클라우드 환경 (claude.ai/code)

클라우드 세션은 매번 새 컴퓨터로 시작되므로, 환경 설정의 Setup script에 아래 내용을 넣어두면 세션마다 자동 설치됩니다.

```bash
git clone --depth 1 https://github.com/dkwoo998-dotcom/founder-skill.git /tmp/founder-skill
mkdir -p ~/.claude/skills && cp -r /tmp/founder-skill/skills/founder-* ~/.claude/skills/
```

## 사용 순서

board → competitors → consumer → pricing → offer → cfo → marketing → brand → ops → launch → plan
