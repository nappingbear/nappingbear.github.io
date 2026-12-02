# 나만의 비서실

감씨와 호두가 있는 3D 비서실 대시보드와 아침메뉴 레시피북을 담은 정적 웹앱입니다.

- `index.html` — 비서실 대시보드. 레이아웃·스타일·잠금·메모 위젯·`data/daily.json` 렌더 로직만 들어 있습니다.
- `data/daily.json` — 매일 바뀌는 내용. 기준 시각, 감씨 한마디, 오늘 정보 칩, 진행 중인 일, 정기 루틴, 날씨·미세먼지, 쿠팡 배송·주문 현황. **이 파일만 고쳐서 올리면 화면이 바뀝니다.**
- `assets/office-3d.jpg` — 히어로 3D 비서실 그림.
- `recipes.html` — 아침메뉴 레시피북.
- 두 페이지 모두 첫 화면에 비밀번호 잠금이 있습니다(비밀번호는 SHA-256 해시로만 저장).

`index.html`은 열릴 때 `./data/daily.json`을 `cache: 'no-store'`로 읽어 화면을 그립니다.
디자인 원본(`dashboard/감씨-비서실.html`)과 빌드 스크립트(`webapp-src/build.py`)는 저장소 밖에서 관리합니다.

GitHub Pages: https://nappingbear.github.io/
