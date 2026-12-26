# RUNBOOK — 문제가 생겼을 때 하는 순서

사이트나 자동 실행이 이상할 때 따라 하는 세 가지 대응 순서이며, 항목마다 실제로 한 것은 「해 봄 (날짜 · 링크)」, 하지 않은 것은 「아직 안 해 봄」으로 표시합니다(2026-12-26 기준 · 낯선 말은 [README.md 의 용어 풀이](README.md#용어-풀이)).

어디로 갈지: 화면에 「데이터 없음」이나 「데이터 오래됨」이 보이면 1번, Actions 에 빨간 실행이 있거나 토요일 저녁이 지났는데 기준일이 그대로면 2번, 병합한 변경을 빼고 싶거나 그 주 자료가 틀려 보이면 3번입니다.

## 1. 빈 입력·잘못된 자료

**증상**
- 그 파일을 읽는 절이 「데이터 없음 — 파일 이름과 이유」로 바뀌고(예: 「데이터 없음 — data/weekly.json HTTP 404」) 다른 절은 계속 보입니다. 다른 절에서도 그 파일에서 오는 칸은 빌 수 있습니다(예: `rules.json` 이 없으면 종목 표의 점수 칸이 「—」). 이유는 넷 중 하나입니다: `HTTP 404`(파일 없음 — 다른 숫자가 나오면 그 HTTP 상태 코드) · `형식 오류(JSON 을 읽을 수 없음)` · `불러오기 실패(네트워크)` · `표시 오류`(JSON 은 맞지만 필요한 칸이 없음 — 이때는 파일 이름이 나오지 않습니다).
- 예외 한 가지: `track_record.json` 이 없고(404) `picks.json` 도 읽지 못하거나 그 안에 직전 선정(`previous`)이 없으면, 복기·기록 절은 「데이터 없음」이 아니라 첫 주 문구(예: 「기록 없음 — 첫 선정입니다」)로 보입니다.
- `weekly.json` 과 `picks.json` 을 둘 다 읽지 못하면 맨 위 줄이 「기준일: 데이터 없음」이 됩니다. 「투자 조언이 아닙니다」 고지는 자료와 상관없이 보입니다.
- `weekly.json` 이 JSON 으로는 맞는데 `universe` 칸이 빠지면 화면 전체가 「불러오는 중…」에 멈춥니다. 이런 파일은 「데이터 파일 검사」에서 실패하므로(2026-12-09 사본에서 확인) 검사를 거치면 배포되지 않습니다.
- 기준일이 10일 넘게 지나면 「데이터 오래됨」 표시가 붙고 이번 주 선정 목록이 숨겨집니다. 합성 예시 화면(`?data=fixtures`)은 기준일이 2026-11-06 으로 고정돼 있어 이 표시가 붙은 채로 보입니다 — 고장이 아닙니다.
- 자료를 바꾼 PR 이나 커밋의 check-deploy 실행이 빨간불입니다.

**먼저 확인**
- 「데이터 없음」 줄에 적힌 파일을 [docs/data/](docs/data/) 에서 엽니다. 파일 이름이 없으면 그 절이 읽는 파일을 엽니다. 화면이 읽는 파일: `weekly.json`(전체 30종목 표) · `picks.json`(이번 주 종목) · `track_record.json` 과 `results/{선정 기준일}.json`(지난주 복기·기록) · `rules.json`(규칙 설명) · `source_policy.json`(데이터·출처).
- 그 변경의 check-deploy 실행에서 어느 검사 단계가 빨간불인지 봅니다(읽는 법은 아래 「2. 자동 검사·배포 실패」의 먼저 확인 3).

**조치**
- 고친 파일을 main 에 바로 커밋하지 않고 PR 로 올립니다. PR 에서는 검사만 돌고 배포는 하지 않습니다. 초록불을 본 뒤 병합하면 check-deploy 가 검사 → 배포 → 배포 확인을 합니다.
  - 웹 화면에서 하는 순서(GitHub 문서의 표기): 파일 화면 오른쪽 위 연필(Edit file) → 고침 → **Commit changes...** → 커밋 메시지 칸 아래에서 main 에 바로 넣는 쪽이 아니라 새 브랜치를 만드는 쪽을 고름 → **Propose changes**(문서 표기는 「**Commit changes** or **Propose changes**」) → **Create pull request**. 검사가 초록불이면 **Merge pull request** → **Confirm merge**.
  - fork 에서 할 때는 PR 을 여는 화면에서 받는 쪽(base) 저장소가 내 fork 인지 먼저 봅니다. 원본 저장소로 잡혀 있으면 PR 이 원본에 열립니다(fork 에서는 아직 안 해 봄 · 기본으로 어느 쪽이 잡히는지는 GitHub 문서에서 확인하지 못했습니다).
- 사람이 고치는 파일은 `universe.json` · `nyse_holidays.json` · `rules.json` · `source_policy.json` 네 개이고, `weekly.json` · `picks.json` · `picks/` · `results/` · `track_record.json` 은 fetch-prices 가 만듭니다([docs/data/README.md](docs/data/README.md)).
- fetch-prices 가 만드는 파일이 틀려졌으면 fetch-prices 를 다시 실행해도 고쳐지지 않습니다(`weekly.json` 이 깨진 JSON 이면 「실행 계획」 단계에서 멈추고, 그 주가 이미 동결됐으면 `weekly.json` · `picks.json` 을 새로 쓰지 않습니다). 그 파일을 바꾼 커밋을 찾아 아래 「3. 이전 판으로 돌아가기」로 갑니다.
- 검사가 하는 일: 깨진 JSON 과 빠진 필수 칸은 검사 단계에서 실패하고(아래 기록 두 건), 검사가 실패하면 배포 job 이 건너뛰어져 사이트는 직전 판 그대로입니다. 검사가 막지 않는 경우도 있습니다 — `weekly.json` 과 `picks.json` 이 둘 다 없으면 검사를 통과하므로(2026-12-09 로컬 사본에서 확인) 「데이터 없음」 화면이 그대로 배포될 수 있습니다.

**기록**
- 해 봄 (2026-11-29 · [실행 46244179598](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/46244179598)): `universe.json` 을 PR 없이 main 에 바로 고치다 192번째 줄 끝에 쉼표가 남아 JSON 이 깨졌습니다. 「정적 자료 검사」 단계가 실패해 배포가 건너뛰어졌고 사이트는 그대로였습니다. [PR #9](https://github.com/dongkyuchoikr-hue/fde-lab/pull/9) 로 고쳐 PR 검사([실행 46244380019](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/46244380019))와 병합 뒤 검사·배포([실행 46244523669](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/46244523669))가 통과했습니다.
- 해 봄 (2026-11-22 · [PR #8](https://github.com/dongkyuchoikr-hue/fde-lab/pull/8) · [실행 44972783089](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/44972783089)): 연습으로 `weekly.json` 의 필수 칸 `as_of` 를 지운 커밋을 PR 에 올렸고, 「데이터 파일 검사」 단계가 실패했습니다. PR 이라 배포는 없었고, 병합하지 않고 닫았습니다.
- 아직 안 해 봄: 실제 사이트에서 「데이터 없음」 화면을 일부러 만들어 확인하는 연습. 위 화면 문구는 [docs/index.html](docs/index.html) 의 코드와 로컬 사본 화면(2026-12-09)에서 옮겼습니다.

## 2. 자동 검사·배포 실패

**증상**
- Actions 탭에 빨간 실행이 있습니다.
- 토요일 저녁(KST)이 지났는데 사이트의 기준일이 지난주 그대로입니다.
- 실행은 초록불인데 태그 `data/{기준일}` 에 대한 경고나 오류 표시가 남았습니다.

**먼저 확인**
1. 실행이 있었는지 봅니다. Actions 탭 → 왼쪽 목록의 **fetch-prices** 의 맨 위 줄이 이번 주말 것인지 봅니다. 토요일 실행은 예약(12:17 KST)보다 늦게, 지금까지 여섯 번은 18:15~20:59 KST 에, 한 번(12/12)은 일요일 03:17 KST 에 시작했습니다(일·월 재시도는 14:38~23:45 KST). 일요일 저녁까지 토·일 실행이 하나도 없으면 아래 조치의 「실행이 하나도 없을 때」로 갑니다.
2. 사이트가 저장소보다 옛날인지 봅니다. 사이트 맨 위 줄 기준일의 (ET) 쪽 날짜(예: 「기준일 2026-12-04 16:00 (ET) · 2026-12-05 06:00 (KST)」에서 2026-12-04)와 main 의 [docs/data/weekly.json](docs/data/weekly.json) 에 있는 `as_of` 의 `date` 를 견줍니다((KST) 쪽은 하루 뒤 날짜라 견주지 않습니다). 저장소 쪽이 더 새 날짜면 자료는 커밋됐는데 배포가 안 된 것입니다.
3. 빨간 실행을 읽습니다(실행 내용은 GitHub 에 로그인해야 보입니다). Actions 탭 → 왼쪽 목록의 워크플로 → 실행 이름 → **Jobs** 에서 빨간 job 을 누르면 실패한 단계가 펼쳐져 있습니다. job 이름과 단계 이름, 빨간 줄의 문구를 그대로 적어 둡니다.
   - fetch-prices 의 job `fetch` 는 「실행 계획」 → 「이미 최신이면 종료」(이미 최신일 때만) → 「키 확인」 → 「시세 받기」 → 「주간 통계 → 지난주 결과 → 이번 주 선정」(계산) → 「검사」 → 「커밋·푸시」 → 「태그 data/{기준일}」 → 「요약」 순서입니다(화면의 이름은 이 말로 시작하고, 뒤에 설명이 더 붙는 것이 많습니다 · 저장소를 내려받는 준비 단계와 작업 폴더·캐시 단계는 뺐습니다). 그다음 job `deploy` 가 check-deploy 를 불러, 실행 화면에는 `fetch` · `deploy / check` · `deploy / deploy` 세 job 으로 보입니다(배포를 건너뛴 실행에는 `deploy` 하나만 보입니다).
   - 「커밋·푸시」와 「태그 data/{기준일}」 두 단계는 [PR #14](https://github.com/dongkyuchoikr-hue/fde-lab/pull/14)(2026-12-13 병합)에서 나뉜 것입니다. 그 전의 실행에는 「커밋·태그·푸시」 한 단계로 보입니다.
   - 같은 변경부터, `fetch` 가 빨간불이어도 「커밋·푸시」 단계가 끝난 뒤(자료가 main 에 올라간 뒤)의 실패면 `deploy` 를 건너뛰지 않게 조건을 바꿨습니다(`fetch-prices.yml` 의 `deploy` 와, 불려 가는 `check-deploy.yml` 의 `check` · `deploy` 두 job). 이때는 사이트가 새 기준일로 바뀌어 있을 수 있으니, 사이트는 먼저 확인 2로 보고 빨간 단계는 따로 읽습니다. 사이트가 옛 기준일 그대로면 아래 조치의 첫 항목대로 check-deploy 를 Run workflow 합니다. (워크플로 파일에서 읽은 것이며, 자료가 올라간 뒤 실패한 실행은 이 변경 뒤로 아직 없습니다)
   - check-deploy: job `check`(이름에 「검사」가 들어간 일곱 단계) → job `deploy`(Pages 배포 → 「배포 확인」).

**조치**
- 저장소가 사이트보다 새 날짜일 때: Actions → 왼쪽 목록의 **check-deploy** → **Run workflow**(Branch `main`) → 끝나면 사이트 기준일을 다시 봅니다. 기다려서는 고쳐지지 않습니다 — 일·월 재시도는 「이미 최신이면 종료」 단계에서 「할 일 없음」으로 끝나고 배포하지 않습니다.
- 실행은 초록불인데 기준일이 바뀌지 않았을 때: 그 실행 화면의 요약(Summary)을 읽습니다. 「아직 게시 안 됨」이면 공급자가 그 주 마지막 거래일 자료를 아직 올리지 않은 것이어서 일·월 재시도를 기다립니다. 「할 일 없음」이면 저장소의 자료는 이미 그 주 것으로 확정돼 있는 것이므로, 사이트만 옛날이면 바로 위 조치를 합니다.
- 실행이 하나도 없을 때(일요일 저녁까지 토·일 실행이 없음): 예약 실행이 꺼진 것으로 봅니다. Actions → 왼쪽 목록의 **fetch-prices** 화면에 **Enable workflow** 가 보이면 누르고, 같은 화면의 **Run workflow**(Branch `main` · 입력 칸 둘은 그대로)로 직접 돌립니다. 미국 다음 거래일 09:30 ET(보통 월요일 23:30 KST · 여름에는 22:30) 뒤에 처음 계산되면 그 주 선정은 「지각」 상태로 남습니다([docs/data/README.md](docs/data/README.md)). (직접 실행은 아직 안 해 봄)
- `fetch` 의 「키 확인」 단계가 빨간불이고 `EOD_API_KEY Secret 이 없습니다` 로 시작하는 메시지가 있을 때: Settings → Secrets and variables → Actions 에 `EOD_API_KEY` 를 넣고([README.md 의 B 3번](README.md#처음-보는-사람이-여는-법)), Actions → 왼쪽 목록의 **fetch-prices** → **Run workflow**(입력 칸은 그대로)로 새로 실행합니다. (아직 안 해 봄)
- `fetch` 의 「주간 통계 → 지난주 결과 → 이번 주 선정」 단계가 `벤치마크 SPY 자료가 없습니다` 로 빨간불일 때: 벤치마크 SPY 의 시세를 받지 못한 것입니다. 바로 위 「시세 받기」 단계를 펼쳐 `FAIL` · `STOP` 줄의 이유를 봅니다.
  - `HTTP Error 401` 이면 키가 틀린 것입니다(EODHD 문서: 토큰이 없거나 틀리면 401). EODHD 대시보드의 토큰을 다시 복사해 Settings → Secrets and variables → Actions 의 `EOD_API_KEY` 값을 바꿉니다(값을 바꾸는 단추의 이름은 GitHub 문서에서 찾지 못해 적지 않았습니다).
  - `한도 초과(HTTP 402)` 가 첫 종목부터 찍혔으면 그날 한도를 이미 다 쓴 것이니 다음 날 다시 실행합니다(EODHD 문서: 하루 한도는 GMT 자정에 새로 시작).
  - 다시 실행은 Actions → **fetch-prices** → **Run workflow**(입력 칸은 그대로)입니다. 그동안 사이트는 지난주 판 그대로입니다. (스크립트를 사본에서 돌려 본 것이며 실제 실행은 아직 안 해 봄)
- check-deploy 의 검사 단계(이름에 「검사」가 들어간 일곱 단계)나 fetch-prices 의 「검사」 단계가 빨간불일 때: 위 「1. 빈 입력·잘못된 자료」 절로 갑니다.
  - 그 가운데 `coverage_until(2027-12-31) 이 오늘(…)+60일 보다 앞섬` 으로 실패하는 것은 자료가 틀린 것이 아니라 휴장일 달력이 끝나 가는 것입니다(2027-11-02 부터 생깁니다 · 이때는 README 의 A 로 하는 배포도 막힙니다). `nyse_holidays.json` 에 다음 해 휴장일을 더하고 `coverage_until` 을 고치는 PR 을 올립니다. (2026-12-09 사본에서 날짜를 바꿔 확인)
- `fetch` 의 「실행 계획」 단계가 파이썬 오류(`JSONDecodeError`)로 빨간불일 때: main 의 `docs/data/` 파일 하나가 JSON 으로 읽히지 않는 것입니다. 오류 메시지의 줄 번호를 적어 두고 위 「1. 빈 입력·잘못된 자료」 절로 갑니다. (2026-12-09 사본에서 `weekly.json` · `universe.json` 을 깨뜨려 확인)
- `fetch` 의 「주간 통계 → 지난주 결과 → 이번 주 선정」 단계가 `기준일이 2일 넘게 지났는데도 자료가 없습니다` 로 빨간불일 때(보통 월요일 실행): 그 주 마지막 거래일로 잡힌 날(보통 금요일)이 미국 휴장일이었는지 [NYSE 달력](https://www.nyse.com/markets/hours-calendars)에서 봅니다. 휴장일인데 `nyse_holidays.json` 에 없으면 그 날짜를 PR 로 더하고, 휴장일이 아니면 공급자 쪽 지연이므로 하루 기다립니다. 어느 쪽이든 그 뒤 fetch-prices 를 **Run workflow**(입력 칸은 그대로)로 다시 돌리고, 그동안 사이트는 지난주 판 그대로입니다(미국 다음 거래일 09:30 ET 뒤에 계산되면 그 선정은 「지각」 상태로 남습니다). (아직 안 해 봄)
- check-deploy 의 `deploy` job(fetch-prices 실행에서는 `deploy / deploy`)이 `Run actions/configure-pages@v5` 단계에서 `Get Pages site failed` 로 빨간불일 때: Settings → Pages 의 Source 가 **GitHub Actions** 인지 확인하고([README.md 의 A 3번](README.md#처음-보는-사람이-여는-법)) check-deploy 를 다시 **Run workflow** 합니다. (이 문구는 그 액션의 코드에서 옮겼고 실제로 겪어 보지는 않았습니다)
- 실행은 초록불인데 태그 `data/{기준일}` 에 대한 경고·오류 표시가 있거나 [태그 목록](https://github.com/dongkyuchoikr-hue/fde-lab/tags)에 그 주 태그가 없을 때: 봇 커밋과 배포는 태그와 상관없이 진행되므로 사이트는 손댈 것이 없습니다. 표시에 적힌 문장이 다음에 할 일을 알려 줍니다.
  - 같은 기준일을 보는 다음 예약 실행(일·월)이 태그를 다시 확인해 없으면 붙이므로 월요일 실행까지 기다립니다. 태그를 확인하거나 만들거나 올리지 못했다는 표시는 토·일 실행에서는 경고, 더 기다릴 예약 실행이 없는 월요일 실행부터는 오류 표시로 남습니다. 어느 쪽이든 실행은 빨간불이 되지 않습니다.
  - 월요일 실행 뒤에도 없으면 다음 기준일이 생기기 전(보통 금요일 미국 장 마감 전)에 Actions → **fetch-prices** → **Run workflow**(입력 칸은 그대로)로 한 번 더 돌립니다. 그 뒤에는 자동으로 붙지 않으므로, 그래도 안 되면 아래 기록처럼 손으로 붙입니다.
  - 표시가 「원격 태그 … 가 동결 커밋 … 이 아닌 … 을 가리킵니다」이면 워크플로는 그 태그를 덮어쓰지 않습니다. 어느 커밋이 맞는지 [태그 목록](https://github.com/dongkyuchoikr-hue/fde-lab/tags)에서 직접 봅니다. 반대로 그 주 안에 지운 `data/{기준일}` 태그는 같은 기준일을 보는 다음 실행이 다시 붙입니다.
  - 태그는 어떤 스크립트도 읽지 않는 표지여서 빠져 있어도 사이트와 다음 주 실행은 그대로입니다. (워크플로 파일에서 읽은 순서이며, 태그가 빠진 실행은 이 변경 뒤로 아직 없습니다)

**기록**
- 해 봄 (2026-11-28~29 · 실패 [실행 46141652830](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/46141652830) → 복구 [실행 46242521397](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/46242521397)): 토요일 실행이 `fetch` 의 「커밋·태그·푸시」 단계에서 실패했습니다. 봇 커밋 357b543 은 main 에 올라갔지만 바로 뒤의 태그 푸시가 거절됐고(로그에 이유 없음), 단계가 거기서 멈춰 `deploy` 가 건너뛰어졌습니다. 일요일 재시도([실행 46240321230](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/46240321230))는 「할 일 없음」으로 끝나 사이트는 기준일 11-20 에 머물렀습니다. check-deploy 를 Run workflow 로 직접 실행하자 사이트가 11-27 로 바뀌었습니다. 이 일을 계기로 [PR #14](https://github.com/dongkyuchoikr-hue/fde-lab/pull/14) 에서 태그 단계를 커밋·푸시 단계와 떼어, 태그 실패가 배포를 막지 않게 했습니다.
- 해 봄 (2026-12-19 · [실행 50469642829](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/50469642829)): 태그 단계를 뗀 순서로 처음 돈 토요일 실행입니다. 커밋 b6d1199 → 태그 `data/2026-12-18` → 배포 → 「배포 확인」까지 성공했습니다. 12/26 실행도 같은 순서로 성공했습니다([실행 51931919878](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/51931919878)). 태그는 두 번 다 바로 붙어서, 태그가 실패하는 경우는 보지 못했습니다.
- 해 봄 (2026-11-29 · [이슈 #10](https://github.com/dongkyuchoikr-hue/fde-lab/issues/10) 회고 · [태그 목록](https://github.com/dongkyuchoikr-hue/fde-lab/tags)): 빠진 태그 `data/2026-11-27` 을 Releases 화면에서 커밋 357b543 에 만들고, 함께 생긴 릴리스는 지웠습니다(태그는 남아 있습니다). 처음에는 GitHub 이 제안한 이름으로 잘못 만들어 지우고 다시 만들었으므로, 태그 이름은 직접 입력합니다. GitHub 문서의 화면 이름: **Releases** → **Draft a new release** → **Choose a tag** 에 이름 입력 → **Create new tag** → **Target**(문서에는 브랜치를 고르는 설명만 있습니다) → **Publish release** → 릴리스 옆 휴지통 → **Delete this release**.
- 해 봄 (2026-11-22 · [이슈 #4](https://github.com/dongkyuchoikr-hue/fde-lab/issues/4) 기록): 토요일 예약 실행이 저녁에 시작한다는 것을 11/14 · 11/21 실행에서 확인했습니다.
- 아직 안 해 봄: 키가 없어 멈추는 실행(위 메시지는 [.github/workflows/fetch-prices.yml](.github/workflows/fetch-prices.yml) 에서 옮겼습니다) · 틀린 키나 한도 초과로 멈추는 실행 · fetch-prices 를 Run workflow 로 직접 돌리기 · 태그 푸시가 실패해도 배포가 이어지는 것과, 빠진 태그를 다음 실행이 다시 붙이는 것.

## 3. 이전 판으로 돌아가기

**main 되돌리기는 2026-12-26 에 한 번 해 봤습니다**(아래 기록). PR 화면의 **Revert** 버튼은 아직 눌러 보지 않았습니다. 아래에서 「계획」이라고 적은 것은 아무도 돌려 보지 않은 순서입니다.

**증상**
- 병합한 변경 때문에 화면이나 자료가 틀려졌고, 고치는 것보다 그 변경을 빼는 편이 빠릅니다.
- 주간 봇 커밋이 올린 그 주 자료가 틀려 보입니다(이때의 순서는 아직 정하지 않았습니다 — 아래 조치의 마지막 두 항목).

**먼저 확인**
- 되돌릴 대상이 무엇인지 커밋 목록에서 봅니다: 병합된 PR 인지, PR 없이 main 에 올라간 커밋인지, 주간 봇 커밋(`데이터 갱신: …`)인지.
- 그 변경이 `docs/data/picks/` · `docs/data/results/` · `docs/data/track_record.json` 을 건드리는지 봅니다. 이 셋은 추가만 하는 기록입니다.

**조치**
- 병합된 PR (버튼은 계획 · 같은 일을 `git revert -m 1` 로 해 봄): GitHub 문서의 방법대로 Pull requests 목록에서 그 PR 을 열고 아래쪽의 **Revert** 를 누릅니다. 원래 병합을 되돌리는 새 PR 이 만들어지고, 그 PR 을 병합합니다. 되돌리는 PR 도 `docs/` · `scripts/` · `README.md` 를 바꾸면 다른 PR 과 같은 길(검사 → 병합 → 배포)을 탑니다. 충돌이 나거나 GitHub 에서 병합한 PR 이 아니면 커밋을 하나씩 되돌려야 할 수 있습니다(GitHub 문서의 주의).
- PR 없이 main 에 올라간 커밋: Revert 를 누를 PR 이 없습니다. 2026-11-29 에는 되돌리지 않고 고치는 PR 을 새로 올렸습니다(1번 기록).
- 주간 봇 커밋: PR 이 아니어서 Revert 버튼이 없고, 되돌리지 않습니다. [scripts/check_frozen.py](scripts/check_frozen.py) 는 기준 커밋에 있던 `picks/` 파일이 바뀌거나 지워지면, `results/` 파일이 바뀌거나 지워지면(상태가 `보류` 인 파일만 다시 계산돼 바뀔 수 있음), `track_record.json` 의 행이 지워지거나 바뀌면(상태가 `보류` 인 행만 바뀔 수 있음) 실패합니다. 새 파일과 새 행을 더하는 것은 통과합니다. 봇 커밋은 그 주의 동결 사본·지난주 결과·기록 행을 더하는 커밋이라, 통째로 되돌리면 이 검사가 실패합니다. 그 주 자료가 틀렸을 때의 순서는 아직 정하지 않았습니다.
- 그 주 자료가 틀려 보이는데 물어볼 사람이 없을 때 (계획): 주간 봇 커밋은 건드리지 않습니다. 본 것(실행 링크 · job · 단계 이름 · 화면 문구)을 먼저 적어 둡니다(원본 저장소에서는 Issues 의 「고칠 것 (Bug)」 양식에 적습니다).
  - 틀린 화면을 그대로 두기 어려우면 사이트만 내립니다. Settings → Pages 화면의 「Your site is live at」 옆 ⋯ → **Unpublish site** 입니다(GitHub 문서: 현재 배포만 없어지고 저장소의 설정과 내용은 그대로).
  - 성공한 워크플로 실행이 새 배포를 만들기 때문에(GitHub 문서), 내린 채로 두려면 자동 실행도 멈춥니다. Actions → 왼쪽 목록의 **fetch-prices** → ⋯ 메뉴 → **Disable workflow** 입니다. 그동안 main 에 `docs/` · `scripts/` · `README.md` · `.github/workflows/check-deploy.yml` 가운데 하나라도 바꾸는 커밋이 올라가면 check-deploy 가 다시 배포하므로 병합도 미룹니다.
  - 다시 올릴 때는 같은 자리의 **Enable workflow** 로 켜고, Actions → **check-deploy** → **Run workflow** 를 합니다. (사이트 내리기와 워크플로 끄기 모두 아직 안 해 봄)

**기록**
- 해 봄 (2026-11-22 · [PR #8](https://github.com/dongkyuchoikr-hue/fde-lab/pull/8) · [실행 44972783089](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/44972783089)): 깨뜨린 커밋 17def20 다음에 되돌리는 커밋 a3f8f14 를 같은 PR 에 올렸습니다. 되돌린 뒤 PR 의 바뀐 파일이 0개가 되어 check-deploy 가 다시 돌지 않았고, PR 은 병합하지 않고 닫았습니다. main 과 사이트는 바뀌지 않았습니다.
- 해 봄 (2026-12-26 · AI 가 함 · [PR #17](https://github.com/dongkyuchoikr-hue/fde-lab/pull/17) → [PR #18](https://github.com/dongkyuchoikr-hue/fde-lab/pull/18)): main 에서 깨뜨리고 되살렸습니다. `weekly.json` 의 `as_of` 를 지운 PR 을 빨간불인 채로 병합하자 「데이터 파일 검사」가 실패하고 배포가 건너뛰어졌습니다([실행 51933031773](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/51933031773)). 사이트는 기준일 2026-12-24 그대로였습니다. `git revert -m 1` 로 만든 되돌리는 PR 을 병합하자 검사 · 배포 · 배포 확인이 통과했습니다([실행 51933124645](https://github.com/dongkyuchoikr-hue/fde-lab/actions/runs/51933124645)). main 이 깨져 있던 시간은 53초(19:12:44~19:13:37 KST), 초록불까지는 1분 49초입니다.
- 아직 안 해 봄: PR 화면의 **Revert** 버튼으로 되돌리기 · 이미 배포된 변경을 되돌려 사이트가 따라 바뀌는지 확인하기 · 봇 커밋을 되돌리기(로컬 사본에서만 확인 — 2026-12-09, 봇 커밋 b262454 를 되돌린 상태에서 `check_frozen.py` 가 「삭제됨 — 기록은 추가만 합니다」 세 건으로 실패) · 사이트 내리기(Unpublish site) · 워크플로 끄기(Disable workflow).
