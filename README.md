# TOMICA LAB GP — 미니카 연구소 & 월드 그랑프리

Three.js 기반 3D 미니카 커스터마이징 연구소 및 월드 그랑프리 웹 게임입니다.

## 실행 방법

- GitHub Pages: https://wonsai.github.io/tomica-lab-gp/
- 로컬 실행: `index.html` 파일을 브라우저에서 열거나 간단한 정적 서버로 실행합니다.

## 게임 시스템

- **3D 레이스**: 조립한 3D 미니카가 입체 서킷을 달리는 추적 카메라 화면 (시점 3종, 설정에서 2D 탑뷰로 전환 가능)
- **레이스 조작**: 로켓 스타트(초록불 순간 부스트), 충전식 부스트 게이지, 주행 모드(표준/어택/세이브), 슬립스트림
- **날씨**: 첫 우승 이후 일정 확률로 빗길 레이스 — 타이어 그립이 중요해집니다
- **서킷 별**: 서킷마다 우승 / 무슬립 우승 / 압승 3개의 별과 첫 획득 보너스
- **시즌**: 해가 바뀌면 시즌 포인트로 등급 결산 보너스를 받고, 다음 시즌 라이벌이 강해집니다
- **팀 미션**: 18개 미션과 보상 (본부 탭, 차고 화면의 목표 칩)
- **세이브**: 자동 저장 + 설정에서 세이브 파일 내보내기/불러오기

키보드(레이스): `Space` 부스트 · `M` 주행 모드 · `C` 카메라 시점

## 경영·성장 시스템

- **팬**: 레이스 성적에 따라 팬이 늘고, 팬이 많을수록 굿즈샵 수익과 계약 가능한 스폰서가 늘어납니다.
- **굿즈샵(방치 수익)**: 실제 시간 기준으로 골드가 쌓이며, 게임을 꺼 둔 동안에도 창고 한도까지 쌓입니다. 매장·창고를 확장할 수 있습니다.
- **스폰서 계약**: 계약금을 받고, 정해진 레이스 수 안에 목표(완주·입상·우승·무사고 우승)를 달성하면 보상을 받습니다.
- **출석·일일 퀘스트**: 7일 주기 출석 보상과 매일 바뀌는 퀘스트 3개.
- **캡슐 뽑기·스티커 도감**: 티켓이나 골드로 뽑고, 스티커 24종을 모으면 수익 보너스. 20회마다 SR 확정.
- **리그 승급**: 현 리그에서 10개 서킷을 모두 우승하면 승급. 보상과 라이벌 전력이 함께 오릅니다(루키 → 월드 챔피언십 5단계).
- **차종 12대**: 기존 6대에 짐니, AE86, G 63, 아이오닉 5 N, GT-R NISMO, 911 GT3 RS 추가.

## 안드로이드 APK 만들기

[Capacitor](https://capacitorjs.com/)로 웹 게임을 그대로 앱으로 감쌉니다. 오프라인에서도 돌도록 Three.js 사본을 `vendor/`에 넣어 두었습니다.

**GitHub에서 빌드(권장)**: 저장소의 Actions 탭에서 "Build Android APK" 워크플로를 수동 실행하면 `tomica-lab-gp.apk`와 `www-bundle.zip`이 아티팩트로 올라옵니다.

**앱 내 자동 업데이트 배포 방법**:
1. `index.html`의 `APP_VERSION`, `package.json`의 `version`, `version.json`의 `version`을 새 버전(예: `1.0.1`)으로 올리고 커밋합니다.
2. 태그를 푸시하면 GitHub Actions가 자동으로 APK와 OTA 번들(`www-bundle.zip`)을 빌드해 GitHub Release로 배포합니다.
   ```bash
   git tag v1.0.1
   git push origin v1.0.1
   ```
3. 설치된 안드로이드 앱은 실행 시 자동으로 새 버전을 확인하고(`@capgo/capacitor-updater`), 세이브 데이터를 유지한 채 앱 내에서 바로 업데이트를 적용합니다. 설정 메뉴에서 자동 업데이트 켜기/끄기 및 수동 확인도 가능합니다.

**PC에서 빌드**: Node 20, JDK 17, Android SDK가 필요합니다.

```bash
npm install
npm run android:init   # 최초 1회: android/ 프로젝트 생성
npm run android:apk    # android/app/build/outputs/apk/debug/app-debug.apk
```

스토어 배포용 서명 APK/AAB는 Android Studio에서 `android/` 폴더를 열어 서명 키로 빌드하세요. 앱 ID는 `capacitor.config.json`의 `appId`에서 바꿉니다.

## 스타일(Tailwind) 다시 빌드하기

로딩 속도를 위해 Tailwind CSS는 CDN 대신 `index.html` 안의 `<style id="tailwind-static">` 블록에
**사용 중인 클래스만** 빌드해 넣어 두었습니다. `index.html`에 새 Tailwind 클래스를 추가했다면 다시 빌드해야 적용됩니다.

```bash
npm i -D tailwindcss@3.4.17
printf '@tailwind base;\n@tailwind components;\n@tailwind utilities;\n' > in.css
npx tailwindcss --content ./index.html -i in.css -o tw-built.css --minify
```

생성된 `tw-built.css` 내용을 `<style id="tailwind-static">` 블록에 붙여 넣으면 됩니다.
빌드가 번거로우면 그 블록을 지우고 `<head>`에 `<script src="https://cdn.tailwindcss.com/3.4.17"></script>`를 넣어도 동작합니다(로딩은 느려집니다).
