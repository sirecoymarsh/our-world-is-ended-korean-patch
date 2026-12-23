# 우리들의 세계는 끝나 있다. (Our World Is Ended.) 한국어 패치 & Switch→PC 포팅 도구

Steam판 **「Our World Is Ended.」** (Steam 빌드 `3863335`)를 위한 비공식 한국어 패치(본편 전용 / 플러스 통합)와, **Steam판 없이 보유한 일본 Switch판 「JUDGEMENT 7」 원본만으로 독립 실행되는 한국어 Windows x64 PC판을 만드는 오프라인 포팅 도구**를 함께 제공합니다.

![우리들의 세계는 끝나 있다. 한국어 타이틀 화면](docs/screenshots/01_plus_title_start_ko.jpg)

## 어떤 파일을 받으면 되나요?

사용 환경에 맞춰 하나를 선택하세요. 플러스 한국어 통합 패치 1.0을 이미 설치했다면 **업데이트만** 받으세요.

| 사용 환경 | 다운로드 (Transfer.it) | 크기 | 필요한 것 |
| --- | --- | ---: | --- |
| Steam 플러스 1.0 설치 완료 | [플러스 1.0 수정판 업데이트](https://transfer.it/t/NCVnSaozGR7J) | 115 KB | 기존 플러스 한국어 통합 패치 |
| Steam 플러스 신규 설치 | [플러스 1.0 수정판 전체](https://transfer.it/t/c5DDvLhT0JhB) | 2.31 GB | Steam판과 보유한 Switch판 「JUDGEMENT 7」 |
| Steam 본편만 설치 | [Steam 본편 한국어 패치 1.0](https://transfer.it/t/mYcv3b4VEDCT) | 1.39 GB | Steam판 (스위치 롬 불필요) |
| **Switch → PC 단독 포팅** | **[JUDGEMENT 7 PC 포팅 도구 (오프라인)](https://transfer.it/t/WYI5jChxlJAT)** | **1.33 GiB** | **Steam 불필요 · 보유한 Switch 일본판 v0 (`01007D600CE9C000`)** |


> 이미 본편 패치를 넣었던 폴더에 플러스 통합 패치를 적용하려면(또는 그 반대), 먼저 기존 폴더의 제거 배치 파일로 지운 뒤 새 ZIP을 풀어 주세요.

---

## 1. Steam 본편 한국어 패치 (`OurWorldIsEnded_Korean_1.0.zip`)

스위치 롬이 없어도 Steam판 본편만 있으면 바로 설치해 플레이할 수 있습니다. 원래 게임 파일은 하나도 바꾸지 않으며 기존 Steam 세이브와 도전 과제를 그대로 유지합니다.

### 설치 및 실행
1. Steam 라이브러리에서 **Our World Is Ended.** 오른쪽 클릭 → **관리 → 로컬 파일 보기**로 게임 폴더(`OurWorldIsEnded.exe`가 있는 곳)를 엽니다.
2. ZIP의 내용을 그 폴더에 그대로 풉니다(`OurWorldIsEnded.exe` 옆에 `winhttp.dll`, `BepInEx`, `Localization` 폴더가 오도록).
3. Steam에서 평소대로 게임을 실행합니다.
   - 처음 실행할 때 언어 선택 창이 나오면 **「한국어」**를 고릅니다.
   - 영어나 일본어 세이브가 있어도 패치를 넣고 처음 켤 때 자동으로 한국어로 전환됩니다. 이후에는 설정 화면의 언어 칸(`English → 한국어 → 日本語`)에서 고른 언어가 유지됩니다.

### 수록 내용
- **시나리오·UI**: 본편·엔딩 8종·인물별 총집편 6편 39,941행(2026-12-17 말투 교정 반영)과 시스템 UI 1,321항목 한국어화
- **그래픽·영상**: 아틀라스 299장(인물별 총집편 6편 가로 읽기 제목 카드 및 단축키 표기 포함)과 오프닝·엔딩 영상 3편(`OP`, `ED`, `ED_true`) 한국어 자막
- **조작 편의 기능**: 플레이·메뉴 단축키(`S`/`L`/`C`/`Esc`/`Q`/`R`/`A`/`Shift`/`B`/`E`) 및 감상실·도움말 마우스 휠 이동

### 제거
- 게임 폴더의 `한국어 패치 제거.bat`을 실행하고 `Y`를 누릅니다(Windows 보안 경고가 뜨면 **실행**). 패치가 넣은 파일만 검증 후 삭제하며 세이브와 설정(`BepInEx\config`)은 남깁니다.

[본편 한국어 패치 상세 안내](docs/본편_한국어_패치_안내.txt)

---

## 2. 플러스 한국어 통합 패치 1.0 수정판

처음 실행할 때 시스템 설정을 저장할 폴더를 미리 만듭니다. 종료 확인창과 잠긴 저장 파일 경고에 빠져 있던 본문도 한국어로 표시됩니다.

### 이미 플러스 한국어 통합 패치 1.0을 설치했다면

게임을 종료한 뒤 [업데이트 ZIP](https://transfer.it/t/NCVnSaozGR7J)만 `OurWorldIsEnded.exe`가 있는 폴더에 풀어 같은 이름의 파일을 덮어쓰세요. 기존 세이브는 유지되며 스위치 데이터를 다시 변환할 필요가 없습니다.

### 플러스를 처음 설치한다면

[전체 설치 ZIP](https://transfer.it/t/c5DDvLhT0JhB)에 이번 수정이 포함되어 있습니다. 업데이트를 따로 적용할 필요가 없습니다.

Steam판에 Switch 국내판 「JUDGEMENT 7」의 플러스 요소(**추가 이야기 8화·타티아나 국내판 음성·플러스 오프닝/엔딩·용어집·플로 차트**)를 이식(`J7 Plus 1.0.1`)하고 전체를 한국어로 바꾸는 통합 패치입니다. 추가 이야기의 대본과 음성은 보유한 스위치 롬에서 한 번 변환해 생성하며, 패치 ZIP에는 원본 롬·키 파일이 들어 있지 않습니다.

### 필요한 것
- Steam판 *Our World Is Ended.* (Steam 빌드 `3863335` 확인)
- 자기 스위치에서 추출한 **JUDGEMENT 7** 본편 롬(`.nsp` 또는 `.xci`, 압축 롬 `.nsz`/`.xcz` 불가)과 `prod.keys` *(미리 추출한 `romfs` 폴더가 있으면 키 없이 바로 사용 가능)*
- 게임 드라이브 여유 공간 약 6GB

### 설치 및 실행
1. ZIP을 Steam 게임 폴더(`OurWorldIsEnded.exe`가 있는 곳)에 그대로 풉니다.
2. `플러스 한국어 패치 적용.bat` 위로 스위치 롬 파일(또는 `romfs` 폴더)을 끌어다 놓습니다(`prod.keys`도 함께 끌어다 놓거나, 그냥 실행해 경로를 입력할 수 있습니다). Windows 보안 경고가 뜨면 **실행**을 누릅니다.
3. 변환(보통 1~3분) 후 **「완료」**가 나오면 Steam에서 평소대로 게임을 실행합니다.
   - 처음 실행 시 자동으로 한국어로 켜집니다. `Plus 에피소드`(추가 이야기 8화)는 본편 클리어 후 타이틀에 나타납니다.
   - 세이브는 `J7Plus\UserData`에 별도 저장되므로 기존 Steam 본편 세이브와 섞이지 않습니다.

### 수록 내용
- **본편 + 추가 이야기 8화 완역**: 총 51,096행(본편 39,941행 + 플러스 추가 8화 11,105행 등, 2026-12-17 말투 교정 134행 포함)
- **플러스 UI·그래픽·영상**: 용어집 102항목·플로 차트·감상실·메뉴 한국어화, 플러스 8화 및 인물별 총집편 6편 가로 읽기 제목 카드(관련 그래픽 51종), 영상 8편 한국어 자막
- **J7 Plus 1.0.1 개선 포함**: 타티아나 국내판 음성 27줄 복원, 추가 이야기 진입에 따른 오프닝 자동 전환
- **조작 편의 기능**: 플레이·메뉴 단축키, 감상실·도움말 마우스 휠 이동, **플로 차트 휠 좌우 이동 및 Ctrl+휠 확대·축소**

### 제거
- 게임 폴더의 `플러스 한국어 패치 제거.bat`을 실행하고 `Y`를 누릅니다. 패치 파일과 롬에서 변환된 파일만 삭제하고 세이브(`J7Plus\UserData`)와 설정(`BepInEx\config`)은 남깁니다.

[플러스 한국어 패치 상세 안내](docs/플러스_한국어_패치_안내.txt)

---

## 3. Switch → Windows x64 단독 오프라인 포팅 도구 (`JUDGEMENT7-PC-Port-Tool-KR.zip`)

Steam판이나 별도의 Switch 에뮬레이터 없이, 본인이 직접 보유한 일본 Switch판 **「JUDGEMENT 7 俺達の世界わ終っている。」** 본편 v0 (`01007D600CE9C000`)에서 바로 실행되는 한국어 Windows x64 PC판을 오프라인으로 생성합니다. ZIP 안에는 원본 게임 실행 코드, 원본 RomFS, `prod.keys`가 전혀 포함되지 않습니다.

### 필요한 것
- Windows 10/11 64비트 + Vulkan 지원 그래픽 카드
- 본인 소유 일본 Switch판 **JUDGEMENT 7** 본편 v0 (`.nsp`/`.xci` + `prod.keys`, 또는 미리 추출한 `exefs`+`romfs` 폴더)
- 작업 드라이브 여유 공간: 추출 폴더 입력 시 8 GB 이상 / NSP·XCI 입력 시 13 GB 이상

### 사용 방법
1. [JUDGEMENT7-PC-Port-Tool-KR.zip](https://transfer.it/t/WYI5jChxlJAT)을 새 폴더에 모두 풉니다.
2. `JUDGEMENT 7 PC 포팅 도구.exe`를 실행하고 원본 파일(또는 폴더), 키 파일(NSP/XCI일 때만), 완성 폴더를 선택한 뒤 **「PC판 만들기」**를 누릅니다.
3. 변환이 끝나면 **「게임 시작」**을 누르거나 완성 폴더의 `JUDGEMENT7.exe`를 실행합니다. 완성 후에는 이 도구와 원본 파일 없이 완성 폴더만으로 실행할 수 있습니다.

### 주요 기능
- **최신 한국어 오버레이 206개 + FFmpeg 영상 런타임 내장**: 본편·플러스 8화·엔딩 크레딧 소품/배경 교정, 글자 조각남·글자 누락 수정(`j7_glyph_atlas`) 반영
- **편의 기능**: `F1` 조작 도움말, `F6` 감상 기록 설정(전체 개방/개방 취소/초기화/초기화 취소), `F8`/`F9` 순간 저장·불러오기, `F11` 전체 화면, 마우스 클릭·휠 조작 (`settings.txt`에서 개별 켜기/끄기 가능)

[Switch → PC 포팅 도구 상세 안내](docs/스위치_PC_포팅_도구_안내.txt)

---

## 주요 화면 및 조작 단축키

| 플레이 화면 및 하단 단축키 표기 | 메뉴 화면 단축키 |
| :---: | :---: |
| ![플레이 화면 및 단축키](docs/screenshots/02_play_hud_shortcuts_ko.jpg) | ![메뉴 화면 단축키](docs/screenshots/03_menu_shortcuts_ko.jpg) |

| 플러스 1화 가로 읽기 제목 카드 | 플로 차트 마우스 휠 조작 (플러스 통합판) |
| :---: | :---: |
| ![플러스 1화 제목 카드](docs/screenshots/04_plus01_title_card_ko.jpg) | ![플로 차트 한국어 화면](docs/screenshots/06_plus_flowchart_ko.jpg) |

- **플레이 중 단축키**: `S` 저장 화면 · `L` 불러오기 · `C` 설정 · `Esc` 메뉴 · `Q` 퀵 세이브 · `R` 퀵 로드 · `A` 자동 진행 · `Shift` 스킵 · `B` 대화 기록 *(기존 `F1`~`F7` 유지)*
- **메뉴 단축키**: `S` 저장하기 · `C` 설정 · `L` 불러오기 · `Q` 퀵 세이브 · `B` 대화 기록 · `R` 퀵 로드 · `E` 게임 종료 확인
- **마우스 휠**: 감상실·도움말에서 휠 위/아래로 이전/다음 이동 *(플러스 통합판의 플로 차트는 휠 위/아래로 좌우 장면 이동, `Ctrl`+휠로 확대·축소)*

---

## 파일 무결성 (SHA-256)

| 파일 이름 | 바이트 | SHA-256 |
| --- | ---: | --- |
| `OurWorldIsEnded_Korean_1.0.zip` | 1,390,542,752 | `b0489a1763c129762195e2bbd18c01d9ef95c0b2f6980dca95dcd9311a17ebe0` |
| `OurWorldIsEnded_PlusKorean_1.0_fix1_update.zip` | 115,484 | `486a33e7ac9a0122f3fdcd693e6451ff4d7b81da8aa90d68d1315623395599b4` |
| `OurWorldIsEnded_PlusKorean_1.0_fix1.zip` | 2,308,686,334 | `608256400c946f27fc5de8458c5e248de290df5d4d40603d53ebd79506fc9e33` |
| `JUDGEMENT7-PC-Port-Tool-KR.zip` | 1,423,233,759 | `bb5b264e27d9e518dc294e7e7284aacb25c9da9aed04e6d34bb27902e6e9778c` |

## 권리 고지 및 참고

- 게임 본편 파일, Nintendo Switch 롬, 원본 게임 실행 코드, 복호화 키(`prod.keys`), 개인 세이브 데이터는 배포 파일에 포함되지 않습니다. 원작의 모든 권리는 각 권리자에게 있습니다.
- 함께 포함된 BepInEx 5.4.21, Kirikae(MIT/Apache-2.0), FFmpeg, LLVM `rust-lld`, Python 3.11 Embeddable, `nsromexefs` 등 제3자 구성 요소의 라이선스는 각 ZIP 안의 `THIRD-PARTY-NOTICES.txt` 또는 `payload/licenses`에서 확인할 수 있습니다.
- [Steam 공식 상점 (Our World Is Ended.)](https://store.steampowered.com/app/940650/) · [GitHub 릴리즈 페이지](https://github.com/sirecoymarsh/our-world-is-ended-korean-patch/releases)
