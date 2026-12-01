# skill-error-test

Cstar 커스텀 스킬 'GitHub에서 가져오기'의 시스템 오류(INTERNAL / 500) 재현 시도용 저장소입니다.
저장소 URL과 브랜치(main)는 그대로 두고, 하위 경로만 바꿔 가며 가져오기를 실행합니다.

| 하위 경로 | 내용 |
|---|---|
| skills/case00-normal | 정상 대조군 (성공해야 함) |
| skills/case01-name-date | name 값이 YAML 날짜로 해석됨 |
| skills/case02-name-list | name 값이 목록 |
| skills/case03-desc-map | description 값이 객체 |
| skills/case04-frontmatter-list | 머리말 전체가 목록 |
| skills/case05-unknown-tag | 알 수 없는 YAML 태그 |
| skills/case06-euc-kr | SKILL.md가 EUC-KR 인코딩 |
| skills/case07-utf16 | SKILL.md가 UTF-16 인코딩 |
| skills/case08-binary | SKILL.md가 바이너리 |
| skills/case09-null-byte | 본문에 NUL 문자 |
| skills/case10-unclosed | 머리말이 닫히지 않음 |
| skills/case11-weird-filenames | NFD 한글·이모지·200자 파일명 |
| skills/case12-deep-nesting | 40단계 깊이 폴더 |
