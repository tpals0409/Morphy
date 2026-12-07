# 웹 배포 (DMG)

Morphy는 App Store가 아니라 웹에서 DMG로 배포한다. 문서 변환 엔진을 처음 쓸 때 내려받는 방식(D4)을 택했기 때문에 App Store 심사 기준과 맞지 않는다.

이 방식으로 배포하면 다른 Mac에서도 경고 없이 열린다. 이를 위해 세 가지가 필요하다.

1. **Developer ID Application** 인증서로 서명
2. 강화 런타임(hardened runtime)과 서명 시각(timestamp)
3. Apple 공증(notarization)과 공증 확인서 첨부(stapling)

2번은 이미 모든 빌드에 적용돼 있다. 1번과 3번은 아래 처음 한 번 준비를 마치면 `./build.sh --release`가 처리한다.

## 처음 한 번 준비

### 1. Developer ID Application 인증서

- 유료 Apple Developer Program(연 $99)에 가입해야 한다. 인증서는 계정 소유자(Account Holder)만 만들 수 있다.
- 지금 키체인에는 개발용 `Apple Development` 인증서만 있다. 이 인증서로는 다른 Mac에서 Gatekeeper를 통과할 수 없다.
- 만드는 방법:
  1. developer.apple.com → Certificates → **+** → "Developer ID Application"을 고른다.
  2. CSR 파일은 키체인 접근 → 인증서 지원 → "인증 기관에서 인증서 요청"으로 만든다.
  3. 내려받은 `.cer` 파일을 더블클릭해 키체인에 설치한다.
- 확인: 아래 명령을 실행하면 `Developer ID Application: …` 줄이 보여야 한다.

```bash
security find-identity -v -p codesigning
```

### 2. 공증용 App Store Connect API 키를 키체인에 저장

1. App Store Connect → 사용자 및 액세스 → 통합 → App Store Connect API → **팀 키**에서 키를 만든다. 액세스는 "제품 개발"(예전 이름 Developer)이면 된다.
2. `.p8` 파일을 내려받는다. 한 번만 받을 수 있으니 바로 `~/.morphy-signing/`에 옮기고 권한을 600으로 둔다. 키 ID와, 같은 화면 위쪽의 Issuer ID를 적어 둔다.
3. 다음 명령을 한 번 실행한다. 키체인에 `morphy-notary`라는 이름으로 저장된다.

```bash
xcrun notarytool store-credentials morphy-notary --key ~/.morphy-signing/AuthKey_<키 ID>.p8 --key-id "<키 ID>" --issuer "<Issuer ID>"
```

- 확인: `xcrun notarytool history --keychain-profile morphy-notary`가 오류 없이 끝나야 한다.
- `.p8` 파일은 저장소에 넣지 않는다. 잃어버리면 그 키를 무효화하고 새로 만든다.

## 배포할 때마다

1. `Info.plist`의 `CFBundleShortVersionString`(예: 0.1.0 → 0.2.0)과 `CFBundleVersion`(빌드 번호)을 올린다.
2. 실행한다.

```bash
./build.sh --release
```

`--release`가 하는 일:

1. self-test를 돌린다. 실패하면 중단한다.
2. Developer ID로 서명한다. 강화 런타임, 서명 시각, `Morphy.entitlements`를 함께 적용한다.
3. `build/Morphy-<버전>.dmg`를 만들고 DMG도 서명한다.
4. `notarytool submit --wait`로 공증을 받는다. 보통 몇 분 걸린다.
5. 공증 확인서를 DMG에 붙인다(`stapler staple`). 그러면 인터넷이 없어도 Gatekeeper를 통과한다.
6. `spctl`로 Gatekeeper 통과 여부를 확인하고, 웹 페이지에 올릴 SHA-256을 출력한다.

### 웹 페이지에 올리기

상세페이지는 Cloudflare Worker `morphy`(`wrangler.jsonc`)가 띄운다. DMG는 R2 버킷 `morphy-releases`에, 버전·SHA-256·크기는 D1 `morphy`의 `releases` 표에 넣는다. `/download`는 표에서 가장 최근 Mac 버전으로 넘겨주고, 페이지 푸터는 `/api/release`에서 버전과 SHA-256을 읽는다. Windows도 같은 방식이다(docs/windows-deployment.md).

```bash
python3 scripts/publish-release.py --dmg build/Morphy-<버전>.dmg --publish
```

- R2에 DMG를 먼저 올리고 마지막에 D1에 줄을 넣는다. 그 순간부터 `/download`가 새 DMG를 가리킨다.
- 이미 게시한 버전이면 아무것도 올리지 않고 멈춘다. 다시 내려면 버전을 올린다.
- 게시하면 설치된 Morphy가 메뉴바 메뉴에 "업데이트 설치"를 보여 준다(DECISIONS.md D9). 새 DMG도 지금 앱과 같은 팀 인증서로 서명해야 업데이트가 받아들여진다.
- 페이지나 Worker 코드는 main에 push하면 Cloudflare가 자동으로 배포한다. DMG는 git에 넣지 않는다.

### 문의 양식

상세페이지의 문의 양식은 `/api/feedback`으로 보내고, Worker가 `tpals0409/Morphy`에 공개 이슈를 만든다. 답장용 이메일은 이슈에 넣지 않고 D1 `feedback` 표에만 저장한다. 같은 IP에서 1분에 3번까지 받는다.

처음 한 번 준비:

1. GitHub → Settings → Developer settings → Fine-grained tokens에서 토큰을 만든다. Repository access는 `tpals0409/Morphy`만, 권한은 Issues: Read and write만 준다.
2. 토큰을 Worker 비밀값으로 넣는다. 토큰은 프롬프트에 직접 붙여 넣고, 채팅이나 파일에 적지 않는다.

```bash
npx wrangler secret put GITHUB_TOKEN
```

3. D1에 `feedback` 표를 만든다.

```bash
npx wrangler d1 migrations apply morphy --remote
```

이슈에 "답장 이메일: 있음"이라고 적혀 있으면 주소는 이렇게 본다.

```bash
npx wrangler d1 execute morphy --remote --command "SELECT email FROM feedback WHERE issue_number = <이슈 번호>"
```

공증이 거절되면 `xcrun notarytool log <제출 ID> --keychain-profile morphy-notary`로 이유를 본다.

## 권한(entitlements)

| 권한 | 이유 |
|---|---|
| `com.apple.security.automation.apple-events` | Finder에서 선택한 파일을 읽는다. 강화 런타임은 이 권한이 없으면 Apple Events를 막는다. |

LibreOffice, `cwebp`, `pdftotext`는 별도 프로세스로 실행하므로 추가 권한이 필요 없다. 샌드박스는 쓰지 않는다. 쓰려면 App Store 배포가 전제된다.

## 배포 전 확인

- [ ] 다른 Mac(또는 새 사용자 계정)에서 DMG를 웹으로 내려받아 연다. 경고 없이 열리는지 확인한다. 브라우저로 받은 파일에 붙는 격리 표시가 있는 상태로 시험해야 한다.
- [ ] 처음 실행할 때 손쉬운 사용 권한과 Finder 제어 권한 요청이 뜨는지 확인한다.
- [ ] 이미지 변환이 되는지, 문서 변환 기능 추가 흐름이 동작하는지 확인한다.
- [ ] 웹 페이지에 버전, SHA-256, 최소 macOS 14, Apple Silicon 전용을 표기한다.

## 아직 정하지 않은 것

- **cwebp, pdftotext:** 지금은 Homebrew에서 찾는다. 다른 Mac에서는 WEBP 저장이 메뉴에 나오지 않고, PDF → TXT는 PDFKit으로 대신한다(띄어쓰기 품질이 떨어질 수 있다). libwebp를 앱에 넣고 PDFium으로 바꾸는 일은 별도로 진행한다.
