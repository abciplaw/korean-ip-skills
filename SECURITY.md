# Security and Trust Policy

AI-agent skills are executable instructions in practice. Treat third-party skill text as untrusted input.

## Mandatory review before accepting a new skill

Review:
- declared purpose and audience;
- files it reads and writes;
- shell/code execution;
- network calls and external URLs;
- MCP/connectors and credential scope;
- hooks or scheduled/ambient execution;
- instructions that override existing agent configuration;
- hidden or encoded content;
- attempts to read credentials or unrelated user data;
- legal-rule freshness and jurisdiction;
- conflicts with already-installed skills.

## High-risk changes

Any change that adds or expands any of the following requires human review:
- Bash or arbitrary code execution;
- hooks;
- MCP wildcard access;
- external network destinations;
- writes outside the skill's own working/output scope;
- credential access;
- automatic sending, filing, payment, deletion, or other consequential actions.

## Confidentiality

Never commit:
- client documents or correspondence;
- unpublished inventions;
- matter-specific facts;
- credentials, tokens, API keys, passwords, certificates, or private keys;
- private ABC IP LAW operating data.

## Reporting & Novelty Protection

To prevent accidental public disclosure (loss of patent novelty) of unpublished inventions or client matter details, public GitHub issues and pull requests are restricted on this repository. Send all security concerns, bug reports, and inquiries privately via email to `abcip@abcip.co.kr`.

미출원 발명이나 고객 사건 정보가 공개 게시판에 올라가 특허 신규성을 상실하는 사고를 막기 위해 공개 Issues·PR 작성을 제한하며, 모든 보안 제보와 문의는 비공개 메일(`abcip@abcip.co.kr`)로만 받습니다.
