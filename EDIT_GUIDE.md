# README 수정 가이드

GitHub 웹에서 바로 고칠 수 있어요. 파일을 열고 오른쪽 위 연필(✏️) 버튼 → 고치기 → 아래 초록 **Commit changes** 버튼을 누르면 끝이에요.
README.md 안의 회색 메모(`<!-- -->`)는 GitHub 화면에는 보이지 않아요.

## 구조

| 순서 | 내용 | 고치는 곳 |
|---|---|---|
| ① | 어두운 이름 헤더 | `assets/cl-header.png` 이미지를 같은 이름으로 교체 |
| ② | 타이핑 문구 | 이미지 주소의 `lines=` 뒤 문장 (문장 사이는 `;`) |
| ③ | 소개 · 목차 | 글자를 그대로 고치기 |
| 01–06 | 프로젝트 | 아래 "프로젝트 한 개의 구성" 참고 |
| More Works | 영상·스토리 카드 7개 (접기) | 카드 한 장 = `<td>…</td>` 한 줄 |
| AI 활용능력 | 배지 표 + 스킬 표 (접기) | 표 안 글자와 링크 |
| 이력 | 경력·활동·학력·수상 표 | 표 안 글자. 한 줄 추가는 `<tr>…</tr>` 복사 |

## 프로젝트 한 개의 구성

```
<img src="assets/cl-label-01.png" …>      ← 번호 라벨
### 제목                                   ← 글자 그대로 고치기
설명 문장 (**굵게** 가능)                   ← 글자 그대로 고치기
<a href="링크"><img src="assets/cl-shot-…">  ← 큰 화면 이미지
<img src="assets/cl-metrics-….png">        ← 숫자 카드 (없는 프로젝트도 있음)
<a href="링크"><img src="assets/cl-btn-….png"></a>  ← 검정 버튼
---                                         ← 구분선
```

- **순서 바꾸기:** `<!-- 프로젝트 0N -->`부터 다음 `---`까지 통째로 잘라서 옮기면 돼요. 번호 라벨은 그림이라 번호를 바꾸려면 알려주세요.
- **프로젝트 빼기:** 같은 범위를 지우면 돼요.
- **버튼 링크 바꾸기:** 버튼의 `href="..."`만 바꾸면 돼요.

## 이미지 파일

| 파일 | 쓰이는 곳 |
|---|---|
| cl-header.png | 맨 위 헤더 |
| cl-label-01 ~ 06.png | 프로젝트 번호 라벨 |
| cl-shot-*.png / cl-shot-game.gif | 프로젝트 큰 화면 (game은 움직이는 GIF) |
| cl-metrics-*.png | 숫자 카드 |
| cl-btn-*.png | 검정 버튼 |
| chungchun · campus-news · bizflix · daejeon · gift-film · gunpo · wellcare (.png) | More Works 카드 |
| btn-daejeon-video · btn-daejeon-cardnews (.png) | 대전여지도 카드 아래 버튼 |
| aviation · saemaeul · kvca -full.webp | 제안서 버튼을 눌렀을 때 열리는 큰 화면 |
| seedi-animation.mp4 | 애니메이션 보기 버튼 |

## 주의

- 헤더·숫자 카드·버튼은 글자가 그림이라 README에서 못 고쳐요. 바꾸고 싶으면 말씀해 주세요.
- 수정 전으로 되돌리고 싶으면 레포의 **History(커밋 기록)**에서 이전 버전을 볼 수 있어요.
