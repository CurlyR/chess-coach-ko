# 개발 소스 인수인계 (v1.3.16)

2026-12-06 한국 시간 기준. GitHub와 Drive의 기존 링크로 배포하는 v1.3.16 소스다. 실제 게시·동기화 결과와 배포 커밋은 배포 루트 HANDOFF-VERIFICATION.json 및 Drive 인수인계를 확인한다. 사용자 브라우저 설치는 별도다.

## 이번 교정

전체 활성 사전 63,514개 고유 원문을 대상으로 외국 문자·한영 혼합·체스 용어·기물/칸 혼동·승패/공격 주체 등 위험 패턴을 검색하고 후보를 영어 원문과 대조했다. 1,757개 고유 원문을 문장 전체 또는 정확히 일치하는 기물별 문장군으로 교정했다. 별도로 137개 원문의 명확한 용어 오타만 수정했다. 용어만 수정한 문장의 기존 검수 상태는 유지한다.

- best by test: 실전에서 검증된 최고의 수. Bobby Fischer: 바비 피셔.
- square를 폰·제곱으로, knight의 별칭 pony를 폰·룩으로 옮긴 오류, 비숍 색깔·공격 주체·기물 손익의 반전 수정.
- 핀·갬빗·전개·엔드게임·언더프로모션·오포지션 용어와 과도한 직역 수정.
- 러시아어 등 비ASCII 외국 문자 검사 0건. ASCII에는 기보·고유명사와 잔여 영어가 섞여 있다.

reviewed-full-audit-v1316.json은 최종 문장 교정이다. terminology-full-audit-v1316.json은 정확한 원문과 기존 번역이 모두 일치할 때만 적용하는 용어 교정이다. 원시 JSONL과 이전 교정은 이력으로 보존하며 빌드에서 최신 교정을 우선한다. review-v1316/에는 기준 사전 스냅샷, 후보, 대조한 교정 입력과 생성 스크립트를 둔다. apply.cjs 후 lexical.cjs로 교정 입력을 재생성할 수 있다. scan.cjs는 번호 기반 교정의 기준 findings.json을 만들었던 초기 스캔이므로 기존 파일 위에 다시 실행하지 않는다.

## 재현과 검사

Node.js/npm을 준비하고 빈 폴더에서 소스 ZIP을 해제한다.

```powershell
npm run setup
npm run build
npm run test:reported
```

출력은 coach-corpus/translation/release/에 있다. SOURCE-MANIFEST.json은 소스 파일별 SHA-256이다. package-source.cjs로 새 준비 폴더를 만든 다음 그 내용물을 ZIP으로 압축한다. node_modules와 개인 오류 로그·토큰·계정·개인 설정을 배포하지 않는다.

test-full-audit-v1316.cjs는 모든 새 교정, 용어 교정, 전체 외국 문자, 스크린샷 문장·칸/폰·나이트 별칭·비숍 색·언더프로모션의 동적 DOM 표시를 검사한다. 기존 원문 보존·미확인 코치·신고·문장 조합·화면 경로 검사를 유지한다. 기존 승인 번역 보존 검사는 audit-v1316-expected.cjs를 통해 이번에 명시적으로 교정한 원문만 새 기대값을 적용한다. 실제 Chess.com 화면 확인과 DOM 재현 검사는 다르다.

## 검수 범위와 남은 작업

전체 수동 의미 검수 완료가 아니다. 미검수 고유 원문은 34,505개이며 complete-review/queue.json, groups.json, STATUS.json에 남겨두었다. 외국 문자나 패턴 검사를 통과한 초안을 일괄 승인하지 않았다. ASCII 영어 후보는 1,347개이며 정상 기보와 고유명사도 포함하므로 전부 오류라는 뜻이 아니다. full-audit-v1316-report.json과 review-v1316/remaining-latin-candidates.json을 후속 검수에 사용한다.

실제 Chess.com 화면과 사용자 브라우저 설치는 미검증이다. 동영상 음성·자막 번역은 구현하지 않았다. 실행 중인 백그라운드 검수나 자동 예약은 없다. v1.3.15의 최근 신고 원문 50종 검사는 유지하며, 새 신고를 추가 조회했다고 해석하지 않는다.

## 개인정보

원시 신고 시각·계정·대국 URL·시트 ID·토큰은 소스에 넣지 않는다. collector/receiver.gs는 개인 설정 없는 템플릿이며 실제 서버에 덮어쓰지 않는다.
