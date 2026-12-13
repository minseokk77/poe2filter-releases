# POE2 AutoFilter v1.8.1 핫픽스 릴리즈 노트

## 🔧 주요 수정 내역
- **Windows 자동 업데이트 실행 오류 완전 해결**:
  - 기존 인앱 업데이트 실행 시 Rust Win32 명령줄 인자 이스케이프로 인해 발생하던 `'\"...setup.exe\"' is not recognized` 오류를 임시 배치 파일(`.cmd`) + 무창(`CREATE_NO_WINDOW`) 실행 방식으로 근본 수정했습니다.
  - 설치 완료 후 새 버전 앱이 자동으로 깔끔하게 재기동되며 임시 실행 파일은 자동 정리됩니다.

## 🌟 포함된 v1.8.0 주요 기능
- **POE2 1.0 정식 출시(Conquerors of Wraeclast) 완벽 대응**: NeverSink 1.0.0a 4단계 필터, 분할 방패 4종(`Tower/Crest/Targes/Bucklers`), 신규 클래스(듀얼리스트·섀도우), 블러드비알 및 1.0 리그 재화 지원.
- **게슈탈트 모던 UI 전면 개편 & 신규 미니멀 앱 아이콘** 적용.
