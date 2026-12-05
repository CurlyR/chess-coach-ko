# 개발 소스 인수인계 (v1.3.18)

2026-12-06 한국 시간 기준. 전체 활성 사전의 남은 의미 검수를 마쳤다. 기준 미검수 34,394개 중 34,389개를 대조·교정했고 원문 오류·승패 모호성 5개를 별도 제외했다. 활성 고유 원문 63,509개 전체의 미검수는 0개이며 보류 0개, 전체 제외는 기존 720개를 포함해 725개다. 공개 배포 여부와 최종 커밋·해시는 배포 루트 HANDOFF-VERIFICATION.json 및 Drive 인수인계를 확인한다. 아래 v1.3.17 내용은 과거 기록이다.

## 이번 변경

review-v1318/families.json은 v1.3.17 미검수 고유 원문 34,394개를 묶은 고정 문장군이다. reviewed-families.txt와 parallel-a~f.txt는 영어 원문과 기물별 변형을 직접 대조한 한국어 교정 입력이며, exact JSON은 단어가 기물을 뜻하지 않는 관용구의 개별 교정이다. 원시 초안과 기존 검수 이력을 보존하고 명시적으로 교정한 원문에만 새 승인 번역을 적용한다. evidence.json에는 원문·번역·문장군·입력 파일·SHA-256을 기록한다.

검수 현황은 review-v1318/PROGRESS.json, ACTIVE-AUDIT.json과 complete-review/STATUS.json에 저장한다. 수치는 두 코치의 전체 활성 사전을 합친 고유 원문 기준이다. 기존 제외 720개와 새 원문 오류·승패 모호성 제외 5개를 EXCLUDED.json에 분리 기록한다. 제외 사유는 킹의 핀, Nbd7과 비숍 전개의 불일치, Bd3과 나이트 전개의 불일치, Black flagged의 단독 의미와 인접 시간승 문맥 충돌, supports the 뒤 목적어 누락이다. 의도한 기물·기보·승자를 추측하지 않고 원문으로 남긴다. 제외는 승인 번역으로 세지 않는다. 보류는 HELD.json에 별도 기록한다.

복합 말풍선에서 말줄임표 뒤 공백이 없는 원문을 문장별로 합칠 때 공백이 추가되어 사전 대조가 실패하던 문제를 고쳤다. 원문의 실제 구간을 그대로 사용한다. 기물 치환 시 받침·조사·서술격 어미를 교정한다. 기존 자동 업데이트 주소와 스크립트 식별자는 유지하므로 재설치는 필요하지 않다.

## 재현과 전체 완료 검사

```sh
npm run setup
node coach-corpus/translation/review-v1318/apply.cjs
node coach-corpus/translation/review-v1318/audit-progress.cjs
node coach-corpus/translation/review-v1318/update-queue.cjs
node coach-corpus/translation/review-v1318/check-notation.cjs
npm run build
npm run test:review
npm run test:release
```

전체 완료 전에는 test:release가 실패해야 한다. 새 검사는 모든 기준 사전 항목의 보존, 명시적 교정·제외만 허용, 두 코치와 미확인 코치의 새 번역 전수 조회, 문장 조합, 원문 보존 및 DOM 표시를 검증한다. 기보 검사와 자동 검사는 직접 의미 검수의 대체물이 아니다. SOURCE-MANIFEST.json 검증 및 별도 폴더의 ZIP 재빌드·배포 스크립트 해시 대조 결과는 배포 확인 기록을 따른다.

실제 사용자 브라우저의 실행 버전과 Chess.com 실시간 화면은 미확인이다. 동영상 음성·자막 번역은 구현하지 않았다. 새로운 미수집 대사가 생기면 추가 검수가 필요하다.

---

# 이전 배포 인수인계 (v1.3.17)

2026-12-06 한국 시간 기준. GitHub와 Drive의 기존 링크로 배포하는 v1.3.17 소스다. 실제 게시·동기화 결과와 배포 커밋은 배포 루트 HANDOFF-VERIFICATION.json 및 Drive 인수인계를 확인한다. 기존 자동 업데이트 URL을 유지한다. 자동 갱신 이후 Chess.com 새로고침이 필요하며 재설치는 기본 절차가 아니다. 사용자 브라우저에서 실제 실행 중인 버전은 미확인이다.

## 이번 교정 (v1.3.17)

111개 원문의 문장 번역과 867개 원문의 고유명사·용어만 교정했다. 이름만 고친 문장은 기존 검수 플래그를 유지했다. 루이 로페즈, 퀸스/킹스 갬빗, 카르포프, 웨슬리 소, 막심 바시어-라그라브 등과 카로칸의 미완성처럼 보이던 직역을 수정했다.

/game/coach/ 주소가 실행 허용 목록에서 빠진 문제를 수정했다. 캔버스 아바타는 해당 주소에서도 화면의 정확한 코치 이름으로 식별한다. 리뷰의 퀸 전개·동일 기물 재이동·Free pawn! 조각을 검수하여 다른 앞뒤 문장과 조합되도록 했다. 미검수 조각을 무조건 통과시키는 완화는 하지 않았다.

review-v1317/apply.cjs가 수동 교정 입력과 원문으로 제한한 이름 표기 교정을 생성한다. 기준 스냅샷은 v1.3.16이다. reviewed-names-v1317.json과 terminology-names-v1317.json을 기존 교정 다음에 적용한다. test-v1317.cjs는 새 교정 전체와 플래그 보존, 제보 문장 및 다른 앞뒤 문장 조합, 코치 대국 종료/리뷰 SPA 전환, 원문 보존, 미확인 및 다른 코치 처리를 검증한다.

## 이전 교정 (v1.3.16)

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

전체 수동 의미 검수 완료가 아니다. 미검수 고유 원문은 34,394개이며 complete-review/queue.json, groups.json, STATUS.json에 남겨두었다. 외국 문자나 패턴 검사를 통과한 초안을 일괄 승인하지 않았다. ASCII 영어 후보는 1,344개이며 정상 기보와 고유명사도 포함하므로 전부 오류라는 뜻이 아니다. full-audit-v1317-report.json과 review-v1317/remaining-latin-candidates.json을 후속 검수에 사용한다.

실제 Chess.com 화면과 사용자 브라우저 설치는 미검증이다. 동영상 음성·자막 번역은 구현하지 않았다. 실행 중인 백그라운드 검수나 자동 예약은 없다. v1.3.15의 최근 신고 원문 50종 검사는 유지하며, 새 신고를 추가 조회했다고 해석하지 않는다.

## 개인정보

원시 신고 시각·계정·대국 URL·시트 ID·토큰은 소스에 넣지 않는다. collector/receiver.gs는 개인 설정 없는 템플릿이며 실제 서버에 덮어쓰지 않는다.
