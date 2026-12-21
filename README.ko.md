# FlasHelper (V103c)

[English README](https://github.com/flashelper-official/FlasHelper/blob/main/README.md)

- **릴리스 페이지:** [v1.0.3c 릴리스 보기](https://github.com/flashelper-official/FlasHelper/blob/main/RELEASE_NOTES.ko.md)
- **다운로드 (x64 기본):** [FlasHelperV103c.zip](https://github.com/flashelper-official/FlasHelper/releases/download/v1.0.3c/FlasHelperV103c.zip)
- **다운로드 (x86 보조):** [FlasHelperV103c_x86.zip](https://github.com/flashelper-official/FlasHelper/releases/download/v1.0.3c/FlasHelperV103c_x86.zip)

단순 반복 작업의 효율을 높이기 위한 범용 Windows 업무 자동화 유틸리티입니다.

🛡️ 보안 검증 (VirusTotal)

- VirusTotal Scan Result: Clean (0 detections — 악성으로 분류한 보안 업체 없음)
- SHA-256 (`FlasHelperV103c.zip`): `fc1c47958ad5103185ffd331170cd9d9fb179f9754357b84d3dd9619ff70a136`
- **바이러스토탈 리포트:** [바이러스토탈 리포트 보기](https://www.virustotal.com/gui/file/fc1c47958ad5103185ffd331170cd9d9fb179f9754357b84d3dd9619ff70a136)
- 본 소프트웨어는 전역 단축키 및 입력 자동화 기능을 포함하고 있으나, 모든 주요 백신 엔진에서 안전성을 검증받았습니다.

## 📋 필수 실행 환경

- 운영체제: Windows 10 / Windows 11 (64-bit / x64 환경 지원)
- 필수 런타임: **.NET Desktop Runtime 10.0 (LTS)** 이상 (**x64** 버전 설치)
  - 64비트(x64) 네이티브 빌드로 배포되므로 **x64**용 .NET Desktop Runtime이 설치되어 있어야 실행됩니다.
  - 이미 PC에 `.NET 10.0 / 11.0 (x64)` Desktop Runtime 중 하나라도 설치되어 있다면 추가 설치 없이 바로 실행됩니다.
  - 미설치 환경에서 실행하면 **.NET 런타임 다운로드 안내 창이 자동으로 표시**되며, **예**를 눌러 **x64 Desktop Runtime**을 바로 내려받아 설치할 수 있습니다.
- 👉 다운로드: https://dotnet.microsoft.com/ko-kr/download/dotnet/10.0

## 🚀 설치 및 실행 방법

1. `https://github.com/flashelper-official/FlasHelper/` 저장소의 Releases에서 다운로드한 압축 파일(`.zip`)의 압축을 원하는 폴더에 모두 해제합니다.
   *(중요: 실행 파일인 `FlasHelper.exe`만 단독으로 빼내지 마시고, 동봉된 `.dll`, `.json` 파일 및 실행 중 생성되는 `Config` 폴더가 같은 경로에 유지되어야 합니다.)*
2. `FlasHelper.exe`를 더블클릭하여 실행합니다.
3. 첫 실행 시 OS 언어를 자동으로 감지하고 기본 테마/설정을 `Config` 폴더에 초기화하며, 고급 설정 팝업에서 언어를 변경할 수 있습니다.

## ✨ 주요 기능

- **다중 슬롯 자동화**: 동시 실행(병렬), 순차 실행(1→2→3 순으로 1회씩 번갈아 반복), 연속 실행(슬롯별 설정된 반복 횟수를 모두 마친 뒤 다음 슬롯 실행) 모드 지원
- **타임라인 매크로 에디터**: 키보드/마우스 녹화, 조건 분기(`If`, `While`, `Until`, `Goto`, `Loop`), 배타적 실행 구간(`Exclusive Zone`) 제어, 스텝 찾기 및 일괄 바꾸기(`Ctrl+F` / `Ctrl+H`)
- **화면 인식 및 검색**: 이미지·색상 검색(중앙 좌표 자동 추적 및 마우스 이동/클릭 연동), 특정 좌표 RGB 색상 일치/불일치 및 화면 영역 이미지 유사도 매칭
- **웹·앱 실행/종료 연동**: `OPEN_URL`/`CLOSE_URL`(브라우저 지정 독립 창 지원) 및 프로그램·문서·PowerShell(`.ps1`) 실행/종료(`OPEN_FILE`/`CLOSE_FILE`)
- **편의 기능 및 안전 장치**: 비상 정지 단축키(기본값 F7), 화면 모서리 오류 방지(4모서리 선택 가능), 미니 모드(Ctrl + 2), 클릭 투명 모드(Ctrl + 3), 스톱워치 OSD(클릭통과 시 회피 선택 가능), 검색 가능한 내장 도움말(`?`), 12가지 테마 지원
- **유연한 화면 레이아웃 배치**: 8종 프리셋 및 직접 배치 편집기(36종 조합), 패널별 표시/숨김, 창 크기·위치 동반 저장/복원
- **시스템 트레이 및 외부 `.json` 연동**: 트레이 빠른 제어·알림 말풍선, 탐색기 `.json` 더블클릭 실행, 폴더별 격리 및 다중 창(중복 실행) 제어
- **실시간 상태 추적 및 프로세스명 동기화**: 실행/입력 상태 창 실시간 모니터링, 사용자 지정 프로그램명 작업 관리자 반영
- **다국어 지원(기본 15개 언어 + 사용자 정의 언어 확장)**: 한국어, 영어, 일본어, 중국어 간체, 인도네시아어, 프랑스어, 중국어 번체, 독일어, 스페인어, 포르투갈어(브라질), 러시아어, 베트남어, 튀르키예어, 폴란드어, 이탈리아어
  - **미지원 언어 직접 추가 방법**: `FlasHelper.exe`와 같은 폴더의 `Languages` 경로에서 기존 언어 파일(예: `Languages/en/en.json`)을 복사해 번역한 뒤 `Languages/{언어코드}.json` 또는 `Languages/{언어코드}/{언어코드}.json`(예: `Languages/th.json`)으로 저장하면 언어 목록에 자동 등록됩니다. JSON 내부에 `"_lang_name"` 키를 넣으면 드롭다운 표시 이름도 지정할 수 있습니다. *(아랍어·히브리어 등 RTL 언어 제외)*

### 🖼️ 화면 예시

- **Timeline Macro Editor** (조건 매칭·테스트 및 타임라인 편집)

<img width="1091" height="690" alt="macroeditor" src="https://github.com/user-attachments/assets/1093e896-7784-407c-8345-ea22f3a313f5" />

- **Main Panel & Condition Setup** (매크로 추가, 조건 분기 설정 및 영역 오버레이)

<img width="853" height="698" alt="macropaneladd" src="https://github.com/user-attachments/assets/7a0f418b-3ca6-462d-92c4-94edcfe0776c" />

- **Language & Advanced Settings** (안전 가드, 화면 레이아웃 배치·다중 창 설정, 언어 변경 및 업데이트 확인)

<img width="771" height="700" alt="advanced" src="https://github.com/user-attachments/assets/3c083188-582e-4c46-bede-fc5c2049cb4d" />

## ⚠️ 이용 안내 및 면책 조항

본 소프트웨어는 단순 반복 작업의 효율을 높이기 위한 범용 업무 자동화 도구입니다. 본 프로그램을 사용하여 발생하는 모든 결과에 대한 책임은 사용자 본인에게 있으며, 온라인 게임이나 특정 웹사이트의 이용약관(ToS)을 위반하는 용도로 사용하는 것을 엄격히 금지합니다. 개발자는 사용자의 약관 위반 및 이로 인한 계정 제재, 법적 분쟁, 데이터 손실 등에 대해 어떠한 책임도 지지 않습니다.

## 💖 후원 안내

본 프로그램은 모든 기능을 100% 무료로 제한 없이 사용하실 수 있습니다. 개발에 도움이 되었다면 아래 링크를 통해 자유롭게 후원해 주실 수 있습니다.

👉 buymeacoffee Support: https://buymeacoffee.com/flashelper

## 저작권 및 오픈소스 고지

Copyright (c) 2026 FlasHelper. All rights reserved.

본 소프트웨어의 저작권은 개발자에게 있으며, 무료 사용을 허용하되 개발자의 허가 없는 무단 수정, 역공학(디컴파일) 및 재배포(후원 링크 변조 등)를 금지합니다.
