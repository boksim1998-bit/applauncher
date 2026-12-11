# 공부 앱 모음 (앱 런처)

세 개의 학습 앱으로 바로 들어가는 런처입니다.

| 타일 | 주소 |
|---|---|
| 초급 영단어 1200 | https://voca1200.vercel.app/voca.html |
| 심화 영단어 1600 | https://voca1600-alpha.vercel.app/ |
| 한국사 공부 | https://historykorea.vercel.app/ |

## 파일
- `index.html` — 런처 화면
- `manifest.json`, `icon-192.png`, `icon-512.png` — 휴대폰 홈 화면에 앱으로 설치
- `sw.js` — 설치형 앱(PWA)용 서비스 워커

## 배포
1. GitHub 저장소에 이 파일들을 모두 올립니다 (Add file → Upload files).
2. Vercel에서 이 저장소를 Import 하면 따로 설정 없이 배포됩니다.

## 앱 주소 바꾸기
`index.html`에서 `href="https://..."` 부분을 고치면 됩니다.
