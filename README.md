# 아이폰에 테스트 버전 설치하기 (무료 Apple ID, 7일짜리)

Mac 없이, 연 99달러 개발자 가입 없이 아이폰에 게임을 깔아 보는 방법입니다.

| 단계 | 하는 곳 | 하는 일 |
|---|---|---|
| ① | 내 PC의 Unity | Xcode 프로젝트를 만들어 zip으로 묶는다 |
| ② | GitHub 클라우드 Mac | zip을 서명 없는 앱 파일(.ipa)로 빌드한다 |
| ③ | 내 PC의 Sideloadly | 무료 Apple ID로 서명해서 USB로 아이폰에 설치한다 |

## 처음 한 번만 할 일

### GitHub

1. https://github.com 에 가입합니다.
2. 오른쪽 위 **+ > New repository**를 누릅니다.
   - 이름은 예를 들어 `offroad-ios-build`로 짓고 **Private**을 고릅니다.
3. 저장소 화면에서 **Add file > Create new file**을 누릅니다.
   - 파일 이름 칸에 `.github/workflows/build-ipa.yml`을 그대로 입력합니다.
   - 이 폴더의 `.github\workflows\build-ipa.yml` 내용을 전부 복사해 붙여 넣고 **Commit changes**를 누릅니다.
   - Claude에게 저장소 주소를 알려 주면 이 단계는 Claude가 git으로 올릴 수도 있어요.

### 윈도우 PC

1. https://sideloadly.io 에서 Sideloadly를 내려받아 설치합니다.
2. Sideloadly 사이트 안내에 따라 iTunes와 iCloud를 설치합니다.
   - 보통은 Microsoft Store 버전이 아닌 Apple 웹사이트 버전을 쓰라고 안내해요.

### Apple ID

- 이중 인증이 켜진 Apple ID가 필요합니다.
- Sideloadly에 비밀번호를 넣어야 하므로, **개발 테스트 전용 Apple ID를 새로 만들어 쓰는 것**을 권합니다.

## 새 버전을 깔 때마다

1. **Unity**: 메뉴 **Offroad > 아이폰용 Xcode 프로젝트 만들기**를 누릅니다.
   - 몇 분 뒤 `E:\OFFROAD_ios\Builds\ios-xcode.zip`이 생깁니다.
2. **GitHub에 올리기**
   1. 저장소 오른쪽의 **Releases > Draft a new release**(또는 **Create a new release**)를 누릅니다.
   2. **Choose a tag**에 `v0.1.0`처럼 매번 다른 이름을 넣고 **Create new tag**를 누릅니다.
   3. 아래 첨부 칸에 `ios-xcode.zip`을 끌어다 놓고, 업로드가 끝나면 **Publish release**를 누릅니다.
3. **기다리기**: 저장소의 **Actions** 탭에서 진행 상황을 볼 수 있어요.
   - 보통 15~25분 걸립니다.
   - 초록 체크가 뜨면 끝난 거예요.
4. **앱 파일 받기**: 방금 만든 Release 페이지에 `OffroadGame-unsigned.ipa`가 붙어 있으니 내려받습니다.
5. **아이폰에 설치**
   1. 아이폰을 USB로 PC에 연결하고 잠금을 풉니다. "이 컴퓨터를 신뢰" 창이 뜨면 신뢰를 누릅니다.
   2. Sideloadly를 열고 ipa 파일을 창에 끌어다 놓습니다.
   3. Apple ID를 입력하고 **Start**를 누릅니다. 비밀번호와 인증 코드는 직접 입력하세요.
6. **아이폰 설정 (처음 한 번)**
   1. **설정 > 개인정보 보호 및 보안 > 개발자 모드**를 켜고 재시작합니다. iOS 16 이상에서 필요하고, 이 메뉴는 앱을 한 번 설치한 뒤에 나타나요.
   2. **설정 > 일반 > VPN 및 기기 관리**에서 내 Apple ID를 눌러 **신뢰**합니다.
7. 홈 화면에서 **OffroadGame**을 실행합니다.
   - 화면 위쪽에 FPS(초당 프레임)가 보입니다.
   - 60에 가까우면 부드러운 것이고, 30 아래로 자주 떨어지면 그래픽을 줄여야 해요.

## 알아 둘 점

- **7일 제한**: 무료 서명은 7일 뒤 만료돼 앱이 안 열립니다. 같은 ipa를 Sideloadly로 다시 설치하면 되고, 게임 데이터는 남아요.
- **설치 개수 제한**: 무료 Apple ID로는 이렇게 설치한 앱을 동시에 3개까지만 쓸 수 있습니다.
- **클라우드 Mac 사용량**: GitHub 무료 요금제의 비공개 저장소는 Mac 사용 시간이 한 달에 대략 200분이라, 빌드를 열 번 안팎 할 수 있어요.
  - 정확한 남은 양은 GitHub **Settings > Billing**에서 확인하세요.
- **App Store 출시**: 연 99달러 Apple Developer Program 가입이 꼭 필요합니다. 이 방법은 내 폰에서 테스트하는 용도예요.
