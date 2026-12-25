# Korean IP Skills (`abciplaw/korean-ip-skills`)

**한국 특허·상표 실무에서 AI 에이전트의 근거 검증과 수정 범위 통제를 돕는 오픈소스 스킬 모음**  
Open, auditable AI-agent skills for Korean patent and trademark workflows — maintained by **[ABC특허법률사무소 (ABC IP LAW)](https://abcip.co.kr/?utm_source=github&utm_medium=readme&utm_campaign=korean_ip_skills)**. [English](#english)

> **스타트업·개발팀이신가요?** 자기 코드베이스에서 특허 후보를 찾고 선행상표를 검색하는 스킬은 **[abciplaw/startup-ip-skills](https://github.com/abciplaw/startup-ip-skills)**에 있습니다.  
> **지식재산처(MOIP, 구 KIPO) 45종 공식 심사기준·규정을 조회하시려면** **[abciplaw/kipo-guides-mcp](https://github.com/abciplaw/kipo-guides-mcp)**를 사용하세요.

---

## 바로 쓸 수 있는 검수 완료(`Reviewed`) 스킬

설치 경로(`korean-ip/skills/`)에는 **검수를 통과한 핵심 안전·검증 스킬 2종만** 배포합니다. 아직 검수 중인 초안(Draft 7종)은 사용자가 실수로 설치하지 않도록 별도 참고 폴더([`drafts/`](drafts/))로 분리했습니다.

| 스킬 | 상태 | 핵심 역할 |
|---|---|---|
| [`change-control`](korean-ip/skills/change-control/SKILL.md) | **Reviewed** | 요청한 수정 범위만 정확히 바꾸고 관련 없는 문장·서식·청구항이 임의로 바뀌지 않도록 diff 전후 검증 |
| [`source-verification`](korean-ip/skills/source-verification/SKILL.md) | **Reviewed** | 확인되지 않은 법령·판례·사실의 임의 보완(할루시네이션)을 차단하고 근거 출처와 검증 상태를 분리 표기 |

### 설치 (Claude Code)

```text
/plugin marketplace add abciplaw/korean-ip-skills
/plugin install korean-ip@korean-ip-skills
```

### 참고용 초안 (`drafts/`)

특허 실무 워크플로 초안 7종(`invention-intake`, `claim-strategy`, `claim-drafting`, `specification-drafting`, `oa-analysis`, `fto-claim-chart`, `skill-auditor`)과 출처 레지스터는 [`drafts/`](drafts/) 폴더에 분리 보관되어 있습니다. 각 항목의 검수 상태와 공개 기준은 [CATALOG.md](CATALOG.md)에서 확인할 수 있습니다.

---

## 저장소 구조

```text
.claude-plugin/          Marketplace metadata
korean-ip/               Installable Claude Code plugin (Reviewed skills only)
  .claude-plugin/
  skills/                change-control, source-verification
drafts/                  Unreviewed draft skills, source registers, and workflow notes (not installed)
  skills/                7 draft skills (invention-intake, claim-*, specification-*, oa-*, fto-*, skill-auditor)
  references/            Korean patent legal-source registers
tests/                   Synthetic acceptance tests
research/                External skill/library reviews
CATALOG.md               Skill roadmap and review status
SECURITY.md              Trust, novelty-protection, and reporting policy
```

---

## ABC IP LAW 오픈소스 IP 툴킷 & 원격 커넥터

| 저장소 / 서비스 | 대상 | 핵심 기능 |
|---|---|---|
| **[abciplaw/startup-ip-skills](https://github.com/abciplaw/startup-ip-skills)** | 스타트업·개발팀 | 코드 0·네트워크 0 특허 포트폴리오 발굴 + 선행상표 검색(키프리스 검색식) 스킬 |
| **[abciplaw/kipo-guides-mcp](https://github.com/abciplaw/kipo-guides-mcp)** | 변리사·IP팀·개발자 | 지식재산처(MOIP, 구 특허청 KIPO)·특허심판원 5대 영역 45종 공식 심사기준·로카르노·니스 로컬 MCP 서버 & CLI |
| **[abciplaw/korean-ip-skills](https://github.com/abciplaw/korean-ip-skills)** *(현재 저장소)* | IP 실무자·연구자 | 근거 검증(`source-verification`)·수정 범위 통제(`change-control`) 및 한국 IP 실무 설계 아카이브 |
| **[abcip.co.kr AI 커넥터 (원격 MCP)](https://abcip.co.kr/ai-connector?utm_source=github&utm_medium=readme&utm_campaign=korean_ip_skills)** | Claude·ChatGPT·Codex 사용자 | 설치 없이 `https://abcip.co.kr/mcp` 연결로 사무소 정보 확인 및 변리사 상담 접수 |

## 기밀 유지 및 신규성 보호 안내

- **공개 Issues·PR 제한 안내**: 출원 전 발명이나 고객 사건 자료가 공개 게시판에 올라가면 공지로 간주되어 **특허 신규성을 상실할 위험**이 있습니다. 이용자 보호를 위해 공개 Issues·PR 작성을 제한하며, 모든 보안 제보·문의·개선 의견은 비공개 이메일(`abcip@abcip.co.kr`)로만 받습니다.
- 본 저장소에는 고객 문서, 미공개 발명, 사건 사실관계, 인증 키 등 기밀 자료를 절대 포함하지 않습니다.

---

## English

**Korean IP Skills** (`abciplaw/korean-ip-skills`) provides auditable AI-agent safety and verification skills maintained by **ABC IP LAW**.

- **Installable plugin (`korean-ip/skills/`)**: Contains **Reviewed** skills only — `change-control` (narrowly scoped edits + diff verification) and `source-verification` (source-grounded provenance and anti-hallucination gates).
- **Separated drafts (`drafts/skills/`)**: Seven unreviewed Korean patent workflow drafts (`invention-intake`, `claim-strategy`, `claim-drafting`, `specification-drafting`, `oa-analysis`, `fto-claim-chart`, `skill-auditor`) and their source registers are isolated outside the installable plugin path. See [CATALOG.md](CATALOG.md).
- **Client-facing startup skills**: See [abciplaw/startup-ip-skills](https://github.com/abciplaw/startup-ip-skills).
- **45 official MOIP (formerly KIPO)/IPTAB guidelines local MCP**: See [abciplaw/kipo-guides-mcp](https://github.com/abciplaw/kipo-guides-mcp).
- **Novelty Protection & Contact**: Public GitHub issues and PRs are restricted to prevent accidental disclosure of unpublished inventions. Contact privately at `abcip@abcip.co.kr`.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Redistributions must carry the NOTICE file (Section 4). The names "ABC IP LAW" and "ABC특허법률사무소" and the firm's logo are not licensed (Section 6).
