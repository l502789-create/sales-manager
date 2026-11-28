# 영업관리 V3

매장·업무·특이사항을 기록하는 단일 페이지 웹앱입니다. 빌드 없이 `index.html` 단일 파일로 동작합니다.

- 웹 주소: <https://l502789-create.github.io/sales-manager/>
- 안드로이드 크롬에서 주소를 연 뒤 메뉴 → **홈 화면에 추가**를 누르면 앱처럼 쓸 수 있습니다.

## 데이터

- 모든 내용은 **사용하는 기기의 브라우저(localStorage)에만** 저장됩니다. 서버로 보내는 기능은 없습니다.
- 저장 키: `msStores`, `msTasks`, `msNotes` — 예전 버전과 동일합니다.
- **JSON 백업 (내려받기)** 버튼으로 `sales_backup_YYYYMMDD.json` 파일을 받아 두면, 폰을 바꾸거나 브라우저 기록을 지워도 복원할 수 있습니다.
- 복원은 새 형식(`msStores`/`msTasks`/`msNotes`)과 예전 형식(`stores`/`tasks`/`notes`) 백업 파일을 모두 읽습니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 본체 (HTML + CSS + JS 한 파일) |
| `manifest.json` | 홈 화면 추가용 매니페스트 |
| `icon.svg` | 앱 아이콘 |
