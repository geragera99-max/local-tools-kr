# 무설치 무료 웹툴 12종 (local-tools-kr)

회원가입·설치·서버 없이 브라우저에서 바로 쓰는 **무료 로컬 툴킷 12종**입니다.
사진과 텍스트를 외부 서버로 보내지 않고 전부 내 기기 브라우저 안에서만 처리합니다.

- 배포 주소: https://geragera99-max.github.io/local-tools-kr/
- 저장소: https://github.com/geragera99-max/local-tools-kr
- 구성 파일: `index.html` (앱 전체), `robots.txt`, `sitemap.xml`, `README.md`

## 1. 들어 있는 12종 기능

| # | 도구 | 하는 일 |
|---|---|---|
| 1 | 이미지 압축·리사이즈 | 사진 품질·최대 가로폭 조절, 절감률 표시 후 JPG 저장 |
| 2 | 개인정보 모자이크 | 얼굴·번호판·연락처 위를 손가락/마우스로 문질러 가리기 |
| 3 | EXIF 위치·기기정보 삭제 | GPS 좌표·촬영 기기 메타데이터를 뺀 새 사진 저장 |
| 4 | 이미지 포맷 변환 | PNG · JPG · WebP 상호 변환 |
| 5 | 회전·반전·비율 자르기 | 90° 회전, 좌우 반전, 1:1 · 16:9 · 3:4 자르기 |
| 6 | QR 코드 생성 | URL·텍스트를 QR 이미지(PNG)로 저장 |
| 7 | 글자수 계산기 | 공백 포함/제외 글자수, UTF-8 바이트, 200자 원고지 매수 |
| 8 | 중복 줄 제거·정렬 | 중복 줄 제거, 가나다 정렬, 빈 줄 삭제 |
| 9 | 부가세·할인 계산기 | 부가세 포함 금액, 공급가액, 할인 금액·최종 할인가 |
| 10 | 날짜·디데이·만 나이 | 날짜 차이, 주 환산, 만 나이, 연 나이 |
| 11 | 비밀번호·랜덤 추첨 | Web Crypto 난수 비밀번호 생성, 제비뽑기 |
| 12 | 색상·대비율 체크 | HEX 색상 비교, WCAG 대비율과 등급(AAA/AA/미달) |

## 2. 서버비 0원 구조

| 항목 | 방식 | 비용 |
|---|---|---|
| 호스팅 | GitHub Pages (정적 파일) | 0원 |
| 서버/DB | 없음. 이미지·텍스트 처리는 전부 브라우저에서 처리 | 0원 |
| 데이터 저장 | 서버 저장 없음. 파일은 브라우저 밖으로 나가지 않음 | 0원 |
| 도메인 | `*.github.io` 기본 주소 사용 (커스텀 도메인은 선택) | 0원 |
| 수익 | 화면 광고(Google AdSense / 카카오 애드핏) | – |

모든 기능이 `index.html` 한 파일에 들어 있어, 파일을 고쳐 `main` 브랜치에 푸시하면 1~2분 안에 자동 배포됩니다.
폰트(Pretendard)만 jsDelivr CDN을 쓰고, 실패해도 `system-ui`로 자연스럽게 대체됩니다.
하단에는 자매 사이트인 **60초 견적서·명세표**(https://geragera99-max.github.io/quick-invoice-kr/)로 가는 상호 링크 1줄이 들어 있습니다.

## 3. 광고 코드 넣는 법 (AdSense / 카카오 애드핏)

`index.html` 본문에 광고 자리 두 곳이 주석으로 표시되어 있습니다.

```html
<div class="ad-slot" id="adTop"><!-- AD_SLOT_TOP --></div>
...
<div class="ad-slot" id="adBottom"><!-- AD_SLOT_BOTTOM --></div>
```

1. Google AdSense 승인 후, 해당 주석 자리에 애드센스 광고 단위 코드를 붙여넣습니다.

   ```html
   <div class="ad-slot" id="adTop">
     <ins class="adsbygoogle"
          style="display:block"
          data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
          data-ad-slot="1234567890"
          data-ad-format="auto"
          data-full-width-responsive="true"></ins>
     <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
   </div>
   ```

2. AdSense 사이트 확인용 스크립트는 `<head>`에 한 번 넣습니다.

   ```html
   <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
   ```

3. 카카오 애드핏을 쓸 경우에도 같은 자리에 애드핏에서 발급받은 코드를 그대로 넣으면 됩니다.
4. 광고 영역(`.ad-slot`)은 **비어 있으면 자동으로 숨겨지고**, 광고 코드를 넣으면 나타납니다.
5. (선택) AdSense `ads.txt`가 필요하면 저장소 루트에 `ads.txt` 파일을 추가하세요.
   예: `google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0`

## 4. 그 밖의 커스터마이즈 포인트

- **SEO 메타태그**: `<head>`의 `title`·`description`·`keywords`·OpenGraph·`canonical`·JSON-LD.
  커스텀 도메인을 연결하면 `canonical`·`og:url`·`sitemap.xml`·`robots.txt`의 주소도 새 주소로 바꾸세요.
- **상호 링크**: `<footer>`의 `.cross-link` 한 줄.
- **안내 · FAQ 문구**: `<section class="card" aria-label="무료 웹툴 소개와 자주 묻는 질문">` 안의 내용
  (검색 노출·애드센스 심사에 도움이 되는 콘텐츠입니다).
- **기본 예시값**: QR 탭의 기본 주소(`qrText`), 날짜 계산의 기본 생년월일(`dStart`) 등.

## 5. 로컬에서 미리 보기 · 배포

```bash
# 로컬 확인: index.html을 브라우저로 열면 끝 (서버 불필요)

# 배포: 이 저장소의 GitHub Pages는 `gh-pages` 브랜치를 게시 소스로 사용합니다.
git add index.html README.md robots.txt sitemap.xml
git commit -m "update"
git push origin main
git push origin main:gh-pages   # 실제 웹사이트(gh-pages 브랜치)에 반영 → 1~2분 뒤 자동 배포
```

- `main`: 작업 원본 / `gh-pages`: 실제로 배포되는 브랜치 (내용 동일)
- 저장소 **Settings → Pages**에서 게시 소스를 `main` 브랜치로 바꿀 수도 있습니다. 그 경우 `git push origin main`만으로 배포됩니다.

## 6. 참고

- 이미지 압축·EXIF 삭제·포맷 변환 등은 캔버스(canvas)로 다시 그려 저장하므로, EXIF 위치정보가 제거됩니다.
- 입력 데이터는 서버로 전송되지 않으며 브라우저를 떠나지 않습니다.
- 검색엔진 등록: Google Search Console에 `https://geragera99-max.github.io/local-tools-kr/`과
  `sitemap.xml`을 제출하면 빠르게 수집됩니다.
