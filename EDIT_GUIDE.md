# README 수정 가이드

> 이 포트폴리오는 프로필 첫 화면에 보이지 않도록 PORTFOLIO.md에 따로 두었어요. 프로필 첫 화면에 다시 보이게 하려면 파일 이름을 README.md로 바꾸면 돼요.

GitHub 웹에서 바로 고칠 수 있어요. 파일을 열고 오른쪽 위 연필(✏️) 버튼 → 고치기 → 아래 초록 **Commit changes** 버튼을 누르면 끝이에요.

PORTFOLIO.md 안에 ①~⑨ 번호 메모를 달아 두었어요. 메모는 GitHub 화면에는 보이지 않아요.

## 자주 고치는 것

| 하고 싶은 것 | 고치는 곳 |
|---|---|
| 소개 문구 바꾸기 | PORTFOLIO.md의 ② 아래 글자를 고치기. `<br />`는 줄바꿈 |
| 버튼 링크 바꾸기 | ③ 아래 `href="..."` 따옴표 안 주소만 바꾸기 |
| 카드 링크 바꾸기 | 각 카드의 `<a href="...">` 주소 바꾸기 |
| 카드 이미지 바꾸기 | assets 폴더에 **같은 이름**으로 새 이미지 올리기 (Add file → Upload files) |
| 카드 하나 더 넣기 | 기존 `<td ...>...</td>` 한 줄을 복사해서 붙여넣고, 이미지·링크만 바꾸기. 한 `<tr>` 줄에 `<td>`는 2개까지 |
| 카드 빼기 | 그 카드의 `<td ...>...</td>` 한 줄 지우기 |
| 경력·활동·학력·수상 고치기 | ⑦-2 아래 표의 글자를 고치기. 한 줄 추가는 <tr>…</tr> 한 줄 복사 |
| 도구 목록 바꾸기 | ⑦ 아래 글자 고치기 |
| AI 활용능력 표 고치기 | ⑦-1 아래 표의 글자·링크 고치기. 스킬 파일은 ai-skills 폴더에 있어요 |
| GitHub 통계 빼기 | ⑧의 `<details>`부터 `</details>`까지 지우기 |

## assets 폴더 파일

| 파일 | 어디에 쓰이나 |
|---|---|
| banner.gif | 맨 위 움직이는 폴더 배너 |
| btn-instagram.png / btn-game.png / btn-company.png / btn-brunch.png | 바로가기 버튼 4개 |
| section-ai / section-video / section-brand / section-skills / section-career (.png) | 섹션 제목 폴더 탭 01~05 |
| nav-ip / nav-video / nav-brand / nav-ai / nav-career (.png) | 맨 위 목차 폴더 탭 |
| footer.png | 맨 아래 닫힌 폴더 마무리 |
| seedi-game.gif | 씨앗이 뉴스 게임 (움직이는 카드) |
| seedi-company.png | 씨앗이 컴퍼니 상황판 카드 |
| pet-plush-goods.png | 동기 반려동물 플러시 키링 카드 (자세한 내용은 character-goods 폴더) |
| seedi-animation.gif | 씨앗이 애니메이션 카드 (폴더 안에서 클립이 움직여요, 누르면 구글 드라이브 영상) |
| gift-film.png | 단편영화 〈선물〉 카드 (영상은 구글 드라이브 링크) |
| (구글 드라이브 링크) | 달빛 아래 군포 안에 카드를 눌렀을 때 영상 |
| chungchun.png / campus-news.png / bizflix.png / daejeon.png | 영상·스토리 카드 |
| aviation / saemaeul / kvca / gunpo (.png) | 브랜드·SNS 카드 |
| popup-radar.png / popup-radar-deck.png / medicube-mvp.png / wellcare.png | AI 활용능력의 팝업 레이더·발표·메디큐브 MVP·CJ웰케어 카드 |
| 같은 이름-full.webp | 카드를 눌렀을 때 열리는 큰 작업 화면 |

## 주의

- 카드 이미지 안의 제목·설명 글자는 그림이라서 README에서 못 고쳐요. 바꾸려면 이미지 파일을 새로 만들어 같은 이름으로 올리세요.
- 수정 전 상태로 되돌리고 싶으면 레포의 **History(커밋 기록)**에서 이전 버전을 볼 수 있어요.
