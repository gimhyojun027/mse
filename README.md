# 맛모음

인스타그램과 유튜브에서 추천한 맛집을 분류별로 모아 보여 주는 홈페이지 시안입니다.
가게, 메뉴, 가격, 평점, 추천한 사람은 모두 지어낸 예시입니다.

[![컴퓨터에서 본 맛모음 화면](docs/pc.webp)](https://claude.ai/artifact/XropcjosCnpi4nQLqsAiWS)

그림을 누르면 직접 눌러 볼 수 있는 시안이 열립니다. 초대받은 사람만 볼 수 있습니다.

<details><summary>휴대폰 화면 보기</summary><br><img src="docs/mobile.webp" width="300" alt="휴대폰에서 본 맛모음 화면"></details>

## 보는 법
저장소를 내려받아 `index.html`을 브라우저로 엽니다. 설치할 것은 없습니다.

## 메뉴 넣기
가게를 누르고 메뉴판 옆의 메뉴 넣기를 누릅니다. 메뉴 글을 붙여 넣으면 이름과 가격으로 나뉩니다.
파일로 연 화면에서는 그 기기에만 저장됩니다.

## 파일
- `index.html` 화면, 가게 목록, 메뉴판
- `map.js` 서울 지도 자료
- `photo/번호.webp` 가게 사진. 번호는 가게 순서
- `credits.js` 사진 출처

## 같이 고치는 순서
1. 시작 전에 최신 내용을 받는다.
2. 새 브랜치에서 고친다.
3. 풀 리퀘스트를 올리고 상대가 확인한 뒤 합친다.

## 출처
- 지도: OpenStreetMap, Overture Maps (ODbL)
- 지하철역: github.com/kyckang/SeoulTransitMap_data
- 사진: Open Images (CC BY 2.0), 저작자는 `credits.js`
