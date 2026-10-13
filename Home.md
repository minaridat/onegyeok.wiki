Welcome to the onegyeok wiki!


Windows 빌드 지시서를 docs/WINDOWS_BUILD.md로 만들어 minaridat/QA-mac, minaridat/integration, main에 병합하고 푸시했습니다. 문서 작성과 병합만 했고, Windows 빌드는 실행하지 않았습니다. 이 맥에서는 Windows 빌드를 검증할 수 없습니다. main은 fa6fbf6입니다.

Windows PC의 AI 에이전트에게는 이렇게 시키면 됩니다.

▎ docs/WINDOWS_BUILD.md를 읽고 그대로 Windows x64 설치 파일을 만들어줘.

문서에는 다음이 들어 있습니다.
- 현황: JS 코드는 그대로 쓰고, 막혀 있는 것은 RDP·VNC 네이티브 헬퍼와 win 빌드 설정이라고 정리했습니다.
- 빌드 작업:
  - FreeRDP 정적 빌드: 채널 구성, update.c 패치
  - 헬퍼 C 코드 포팅: pthread 교체, stdin/stdout 바이너리 모드
  - package.json의 win/nsis 설정과 extraResources
- RDP 크기 조절 필수 사항: 지금까지 겪은 함정을 정리했습니다. LoadChannels 훅, 첫 프레임 후 SendMonitorLayout, gdi_resize 직접 호출, RefreshRect가 들어 있습니다.
- QA 수정 내역: Windows에서 다시 확인해야 할 QA 항목 10개를 적었습니다.
- 완료 기준: 실제 Windows Server RDP 검증과 DLL 의존성 점검을 넣었습니다. 결과는 docs/QA.md에 기록하라고 적어 두었습니다.
- 작업 규칙: 브랜치는 minaridat/win-build이고, 병합과 릴리스 절차, macOS 설정을 건드리지 않는다는 규칙을 적었습니다.

Windows 설치 파일은 코드 서명 인증서가 없으면 SmartScreen 경고가 뜹니다. 인증서를 쓸지는 사내 정책으로 정해야 해서, 문서에는 에이전트가 임의로 발급하지 말라고 적어 두었습니다.