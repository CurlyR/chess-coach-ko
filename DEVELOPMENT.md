# 개발 소스 인수인계 (v1.3.14)

집에서 수정할 수 있는 소스 ZIP입니다. 압축을 빈 폴더에 풀고 Node.js와 npm을 준비한 뒤 실행하세요.

```powershell
npm run setup
npm run build
npm run test:reported
python coach-corpus/translation/followup-preview-server.py
```

미리보기 주소: http://127.0.0.1:8880/analysis/game/live/demo/review
Python 3은 기존 검수 배치 및 미리보기에 사용합니다. 의존성은 잠금 파일로 설치합니다.

## 이번 수정

수집된 히카루 원문의 UnnecessaryPawnMove-OpposingPersonal-1이 사전에 반영되지 않아 v1.3.13에서도 영어로 표시됐습니다. reviewed-nov30-followup.json에서 해당 폰 이동 해설과 기존 미해결 신고 18개에 필요한 원문·문장 조각을 직접 검수해 번역했습니다. test-nov30-followup.cjs는 전체 신고와 두 코치/미확인 코치, 따옴표·줄바꿈, 동적 교체, 원문·외부 텍스트 보존을 검사합니다.

## 남은 작업

전체 미검수 고유 원문은 36,506개이며 완료되지 않았습니다. complete-review/queue.json에 원문·기존 초안이 있습니다. STATUS.json은 현재 완료 범위입니다. drive-open-cases.json은 이전 미해결 신고 18개를 그대로 보존한 회귀 검사 입력이며, v1.3.14에서는 모두 번역됩니다. 이 결과는 이후 들어올 새 신고까지 해결했다는 뜻이 아닙니다. 홈·레슨 화면을 지원하지만 모든 레슨 내용과 동영상 음성/자막의 번역 완료는 아닙니다.

## 주요 파일과 수정

build-userscript.cjs는 사전 병합·검사·배포 파일을 생성합니다. userscript-runtime.js, reporter-runtime.js, context-runtime.js는 표시·기록·화면 문맥을 담당합니다. Magnus_coach.ko.jsonl, Hikaru_coach.ko.jsonl과 reviewed-*.json이 번역 입력입니다. common-review는 이전 고정 목록이며 완료 숫자를 전체 검수 완료로 해석하지 않습니다. 해당 배치를 수정할 때만 common-review/apply.py로 재생성하세요.

## 매 배포의 필수 절차

루트 AGENTS.md를 따릅니다. 버전과 안내를 맞추고 검사한 뒤 GitHub에 사용자 스크립트·메타·README·개발 안내·소스 ZIP을 게시합니다. Google Drive의 최신 소스·설치 파일·안내·검증 기록은 기존 ID로 교체하며 인수인계 Google Doc도 함께 갱신합니다. ZIP 파일별 해시는 SOURCE-MANIFEST.json으로 확인합니다. 별도 폴더에서 재빌드한 스크립트와 배포본의 일치, GitHub 커밋 고정 다운로드 및 Drive 재다운로드를 확인합니다. Drive 확인 전에는 전체 배포 완료라고 보고하지 않습니다.

## 제외 자료

개인 사건 시각·계정·대국 주소·시트 ID·연결 토큰·자격 증명·로컬 모델·작업 DB·node_modules·가상환경은 제외했습니다. received-*.json과 observations.json은 원문만 남긴 검사 입력입니다. collector/receiver.gs는 개인 값이 없는 템플릿이므로 실제 서버에 그대로 덮어쓰지 마세요. 개인 연결은 기존 비공개 시트를 이용합니다.
