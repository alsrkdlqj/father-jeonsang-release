# 피클 중계 앱 배포용

피클 중계 앱(Android)의 배포 전용 저장소입니다. 소스는 없고, 서명된 APK만 올라갑니다.

## 설치·업데이트 (Obtainium, 하루 1회 자동 확인)

1. 폰에서 Obtainium을 설치합니다: https://github.com/ImranR98/Obtainium/releases (가장 최근 `Obtainium-*.apk`를 받아 설치)
2. Obtainium에서 **Add App** → 주소 칸에 아래를 넣습니다.
   ```
   https://github.com/alsrkdlqj/father-jeonsang-release
   ```
3. 목록에 나타난 **피클 중계**를 눌러 설치합니다.
   - 처음 한 번은 기존에 설치된 앱과 서명이 달라 "앱이 설치되지 않음"이 나올 수 있습니다. 그때만 기존 앱을 지우고 설치하면 되고, 이후부터는 덮어쓰기로 업데이트됩니다.
4. Obtainium 설정에서 확인 주기를 **매일 1회**로 둡니다(앱 설정 → 업데이트 확인 주기).
5. 새 버전이 올라오면 Obtainium이 알려 주고, 알림을 눌러 설치하면 설정·권한을 다시 잡을 필요가 없습니다.

## 파일

- `pickle-relay.apk` — 항상 최신 버전 (고정 주소: https://github.com/alsrkdlqj/father-jeonsang-release/releases/latest/download/pickle-relay.apk)
- `version.json` — 버전 정보
