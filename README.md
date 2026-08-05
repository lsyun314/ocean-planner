# Ocean Planner

활동을 선택하면 부산 해수욕장 mock 데이터를 비교해 가장 적합한 해변을 추천하는 모바일 우선 React 웹앱입니다.

## 실행

실시간 공공데이터 연동은 React/Vite 실행 버전에서 지원합니다. `.env.example`을 `.env`로 복사하고 기상청 공공데이터포털 서비스키를 입력하세요. 앱 시작 시 기상청 초단기실황 API에서 기온·풍속을 자동 갱신합니다. 국립해양조사원 해수욕장 API는 `KHOA_BEACH_API_URL` 환경변수로 연결할 수 있습니다.

설치 없이 바로 사용하려면 `index.html` 또는 `ocean-planner.html` 파일을 브라우저에서 더블클릭하세요. `index.html`은 독립 실행형 Ocean Planner로 자동 이동합니다.

```bash
npm install
npm run dev
```

## 구조

- `src/main.jsx` — App, 활동 선택, 추천 알고리즘, Metric/MapPanel 컴포넌트와 mock 데이터
- `src/styles.css` — 반응형 바다 테마 UI
- `tailwind.config.js` — Tailwind 도입을 위한 설정

## API 연결

`src/main.jsx`의 `fetchBeachData()`를 실제 날씨/해양 API 호출 함수로 교체하면 됩니다. 현재 추천 로직은 풍속·파고·수온·이안류·노을 적합 데이터를 조합합니다. `MapPanel`은 현재 지도 mock UI이며 Leaflet/Kakao Map 인스턴스를 연결할 수 있는 독립 컴포넌트입니다.
