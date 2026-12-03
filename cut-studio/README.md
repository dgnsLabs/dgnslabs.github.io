# 컷스튜디오 · 모바일 영상 편집기

폰 브라우저에서 바로 쓰는 영상 편집기입니다. 서버 업로드 없이 기기 안에서만 동작하고(오프라인), 내보내기는 WebCodecs + [Mediabunny](https://mediabunny.dev)로 MP4를 만듭니다.

**바로 열기 → https://dgnslabs.github.io/cut-studio/**

## 되는 일

- 영상·사진 클립을 타임라인에 놓고 자르기·순서 바꾸기·속도 조절
- 9:16 / 1:1 / 16:9 화면 비율 전환
- 자막(텍스트) 얹기, 위치·크기·색 지정
- 목소리 녹음(VO)과 배경음악(BGM) 볼륨 조절
- 밝기·대비·필터 프리셋, 클립 간 전환 효과
- 실행 취소 / 다시 실행
- MP4로 내보내기(WebCodecs 지원 브라우저)

## 요구 사항

- Chrome / Edge / Samsung Internet 등 WebCodecs를 지원하는 최신 브라우저
  (iOS Safari는 버전에 따라 WebCodecs 지원이 제한될 수 있습니다)
- 편집 중인 프로젝트는 브라우저 저장소(localStorage)에 자동 저장됩니다. 시크릿 모드에서는 저장되지 않습니다.

## 파일

- `index.html` — 앱 본체(HTML/CSS/JS 한 파일, 외부 CDN 의존 없음)
- `mediabunny.js` — MP4 먹싱/디코딩용 Mediabunny ESM 번들(상대 경로 `./mediabunny.js`로 로드)

## 참고

- 영상 파일은 어디에도 업로드되지 않고 브라우저 메모리에서만 처리됩니다.
- GitHub Pages 정적 호스팅이라 별도 서버·계정이 필요 없습니다.
