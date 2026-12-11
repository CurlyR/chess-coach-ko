# 개발 소스 인수인계 (v1.3.21)

2026-12-11. 수집333건/고유260개를 최신 사전과 대조하여 누락 영어25개와 관련 대사91개, 총116개를 직접 번역·검수했다. 집에서 완료한 기존 검수 결과를 보존했다. 전체 활성 고유64,342개, 활성 미검수0, 실행 제외26개(검수된 원문 오류8개와 파생18개), 보류0이다. 이미 한국어인 제목1개는 원문을 유지한다.

일일 퍼즐의 별도 번들 대사130개와 히카루 최신 원천의 관련3개 대사군을 대조했다. review-v1321/INVESTIGATION.txt와 provenance.json에 출처/한계, evidence.json에 문장별 직접 대조 근거가 있다. check-upstream.cjs는 최신 일일 퍼즐 번들 목록 변경을 실패로 드러낸다.

검사 명령: npm run setup, npm run build, npm run test:release, npm run test:upstream:daily. 원문259개 조회/한국어1개 보존, 신규 정확348/복합339/합성DOM348 검사를 포함한다. 최종 ZIP 재빌드·배포 해시·커밋·Drive 동기화 상태는 배포 루트 HANDOFF-VERIFICATION.json을 확인한다.

남은 조사: 서버 daily config 응답과 퍼즐 제목 공급 경로, 두 리뷰 완성문의 조합 경로, 최신 코치 원천의 다른 변경 문구. 실제 로그인 화면 검증과 영상 음성/자막은 미완료다. 전체 사이트 미번역0으로 보고하지 않는다.

---
아래는 과거 기록이다.

# 개발 소스 인수인계 (v1.3.20)

v1.3.20: 실제 사이트 공통 인사 20개를 원문 대조하고 관련 누락 17개를 추가했다. 전체 활성 고유 원문 64,226개, 활성 미검수 0개. 제외 원문 725개 검수 잔여 0개이며, 원문 오류 8개(실행 제외 26개)는 검수 근거와 함께 별도 보존한다. review-v1320/translations.json, provenance.json, test-v1320.cjs와 check-upstream.cjs가 새 근거/검사다. `npm run test:upstream`은 현재 사이트 HTML에서 play-computer 번들 URL을 찾아 인사 목록 변경·사전 누락을 검사한다. 접근·추출 실패는 성공 또는 0개로 처리하지 않는다. 실제 게시 및 ZIP 재빌드 결과는 외부 최신 HANDOFF-VERIFICATION.json을 확인한다.

2026-12-06 한국 시간. 이전에 제외된 고유 원문 725개도 전부 원문과 대조했다. 717개 색상 변수 문장 틀은 변수 명칭·횟수를 보존하여 승인했다. 백·흑 각각 대문자/소문자/한국어 이름으로 확장했고, 원래 변수 문장 자체도 번역할 수 있도록 복원했다. 동적 변수라는 이유만으로 의미 검수를 생략하지 않는다.

원문 오류 8개는 재검수 완료 상태로 원문 표시를 유지한다. 기존5개 외에 폰이 승격 칸에 머물러 봉쇄한다는 문장2개와 폰의 후퇴를 올바른 수라고 하는 문장1개를 확인했다. 이미 활성화돼 있던 해당 원문의 색상 표기 변형18개도 제거했다. 원문 기준 오류8개와 실행 사전 제외26개(원문8+파생표기18)는 다른 집계다. 미검수나 보류를 제외 숫자로 숨기지 않는다.

v1.3.19 활성 고유 원문64,209개, 활성 미검수0, 제외 원문725개 검수 잔여0이다. 변수 문장717개와 사용자 스크린샷의 미수집 문구1개가 활성 목록에 추가됐고, 기존 활성 번역4,776개는 새로 대조한 색상 문장에 맞춰 교정됐다. 상세 오류 및 문장별 근거는 review-v1319/evidence.json, source-errors.json, RUNTIME-EXCLUDED.json, ACTIVE-AUDIT.json을 확인한다. 725개 전부 승인했다는 뜻은 아니다.

사용자 스크린샷의 “You know what they say: a chess game a day keeps the blunders away.”는 기존 활성/제외 사전 및 양 코치 수집자료에 없던 신규 원문이었다. “하루 한 판의 체스가 큰 실수를 막아준다는 말이 있죠.”로 직접 대조해 추가했다. Challenging 난이도 표시는 코치 설정 화면의 확인 가능한 카드 조건에 한정해 원문을 보존하며 교정한다. test-screenshot-v1319.cjs의 DOM 재현 검사와 실제 사용자 DOM/화면 검증은 구분한다.

## 다른 환경에서 이어가기 — 현재 작업 상태

이 문서는 v1.3.20 소스의 검수·수정 및 재개 기록이다. 실제 공개 버전과 게시 결과는 배포 루트 HANDOFF-VERIFICATION.json을 따른다. 제외725개 전체 검수와 신고 문구1개·난이도 표시 수정은 저장했고, 기존/전수/화면 합성 검사를 통과했다. 최종 별도 ZIP 검사와 게시 상태는 HANDOFF-VERIFICATION.json 및 Drive 인수인계의 최신 상태를 확인한다.

사용자 요청으로 AGENTS.md에 원천 리소스·수집 누락 원인·같은 대사군·재발 방지 검사 규칙을 추가했다. 후속 조사에서 User-Agent: Mozilla/5.0 헤더로 초기 HTTP403을 해소하고 공개 play-computer/2026.11.10 번들의 BK()에서 시작 인사20개(첫 방문1/재방문19)를 확인했다. 번역 키는 영어 원문 자체이며 코치 언어와 사이트 언어가 다르면 원문을 반환하는 경로도 확인했다. 이20개 중 v1.3.18은2개, v1.3.19는3개만 수록했다. v1.3.20 작업은20개 전체 직접 검수·수록과 원천 목록 대비 누락 검사다. 실제 브라우저 화면은 도구 초기화 오류로 아직 미확인이다. 코치 API 서비스·메서드·경로는 정적 코드로 확인했으나 API를 실제 요청하지 않았다. 공개 URL·해시·코드 위치·재개 절차는 coach-corpus/translation/review-v1319/SOURCE-INVESTIGATION.md를 먼저 읽는다. v1.3.20의 최종 버전·검사·게시 결과는 최신 배포 기록을 따른다.

이 환경의 작업 경로는 /workspace/chess, 배포 체크아웃은 /workspace/chess-github지만 다른 환경에서 존재한다고 가정하지 않는다. Drive 이어하기 ZIP을 빈 폴더에 풀고 npm run setup 후 위 재현 명령을 실행한다. review-v1319/review-a~f.json, review-parent.json, reported.json이 직접 검수 입력이다. apply.cjs→audit.cjs→build→test:release 순서를 따른다. 개인 로그/토큰은 ZIP에 넣지 않는다.

v1.3.20 후속 조사에서 난이도 UI도 별도 확인했다. shared의 R4e는 Casual/Balanced/Challenging 원문 키를 K로 번역하고 z4e는 설명 키를 제공한다. 실제 번들 컴포넌트 이름은 coach-simple-skill-tier-list-component/container다. 이 UI 경로를 인사의 locale 조건과 혼동하지 않으며, 정적 컴포넌트 확인을 실제 사용자 화면 검증으로 보고하지 않는다.

## 재현

```sh
npm run setup
node coach-corpus/translation/review-v1319/apply.cjs
node coach-corpus/translation/review-v1319/audit.cjs
npm run build
npm run test:release
```

원시 초안과 v1.3.18 검수 근거는 과거 상태로 보존한다. review-v1319 이후 review-v1320의 확인된 공통 인사 20개를 적용하며, 명시적으로 대조한 원문과 색상 변형만 변경/제외한다. 과거 회귀 검사도 이 명시적 새 교정만 허용한다. test-v1319.cjs는 원문/변수/색상 확장,전체 기존사전 보존,정확조회,복합문장,미지문장·DOM원문보존을 검사한다. 최종 ZIP manifest·별도 재빌드·해시·GitHub/Drive 확인 결과는 배포 루트 HANDOFF-VERIFICATION.json을 따른다.

기존 자동 업데이트 URL과 이름·namespace를 유지하며 재설치가 필요 없다. 실제 사용자 브라우저의 실행 버전·실시간 Chess.com 화면은 미확인이고 동영상 음성·자막은 미구현이다. 새 미수집 문구는 추가 검수가 필요하다.

---
아래는 과거 배포 기록이다.

# 이전 개발 소스 인수인계 (v1.3.18)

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
