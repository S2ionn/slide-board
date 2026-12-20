# 판서 보드 (board.js)

수업용 HTML 슬라이드에 붙여 쓰는 판서 기능입니다. 파일 하나(`board.js`)에 모든 기능이 들어 있습니다.

- 칠판 페이지: https://s2ionn.github.io/slide-board/
- 코드: https://s2ionn.github.io/slide-board/board.js

## 슬라이드에 붙이기

`</body>` 바로 앞에 한 줄을 넣습니다.

```html
<script src="https://s2ionn.github.io/slide-board/board.js"></script>
```

페이지에 있어야 하는 것은 다음과 같습니다.

| 이름 | 설명 |
|---|---|
| `stage` | 슬라이드를 담는 1280×720 div, `transform`으로 화면에 맞춤 |
| `slides` | `<section class="slide">` 요소 배열 |
| `cur` | 지금 보는 슬라이드 번호 (`let`) |
| `go(i)`, `tg(cls)` | 슬라이드 이동, body 클래스 토글 |
| `SS` 또는 `S` | 슬라이드 데이터 배열 (`slides`와 같은 순서) |
| `#ui` | 버튼 막대 자리 |

가장 작은 예시는 이 저장소의 `index.html`입니다.

## 기능

- 펜, 색연필, 형광펜, 암기펜, 지우개(문지르기, 획 지우개), 레이저 포인터, 도형
- 글자 넣기: 넣은 글자를 다시 눌러 고치기, 칸 오른쪽 위 ×로 지우기, 색·크기·굵기·글꼴
- 골라서 옮기기, 필기 숨기기, 가리개, 타이머
- 되돌리기와 다시 실행, 빈 칠판 추가, 확대
- 필기 자동 저장, 필기 PDF 저장
- 같이 쓰기: 방 이름 링크 하나로 두 기기의 판서와 슬라이드를 맞춤

사용법은 화면 오른쪽 위 `?` 버튼에 있습니다.
