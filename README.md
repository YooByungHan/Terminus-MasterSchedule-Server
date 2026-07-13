# Terminus MasterSchedule Server — 릴리스 저장소

이 저장소는 **Terminus MasterSchedule Server** (사내 LAN 서버 트레이 앱)의
GitHub Release 배포 및 electron-updater 자동 업데이트 전용 저장소입니다.

- 소스 코드는 여기 없습니다. 실제 소스 코드는
  [`master-schedule`](https://github.com/YooByungHan/master-schedule) 저장소의
  `server-app/` 디렉터리에 있습니다.
- `.github/workflows/build-server.yml` (master-schedule 저장소)이
  electron-builder로 빌드한 뒤 이 저장소에 Release(설치 파일 + `latest.yml`)를
  업로드합니다.
- Pro 앱(Terminus MasterSchedule Pro)은 이 저장소를 사용하지 않고
  `master-schedule` 저장소 자체의 Release를 그대로 사용합니다.
  두 앱이 릴리스 저장소를 공유하면 GitHub이 "최신 릴리스"를 앱 구분 없이
  판단해 electron-updater가 서로 다른 앱의 업데이트 파일을 잘못 집어가는
  문제가 있어(2026-07-13), Server만 이 전용 저장소로 분리했습니다.
