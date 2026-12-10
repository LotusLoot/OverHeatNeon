# OVERCLOCK 네온 러너

네온 사이버 도시 옥상을 달리는 3D 파쿠르 FPS. 벽타기·대시·슬라이드로 빌딩을 건너고, 총과 카타나로 적을 쓰러뜨리며, 가속(슬로모)으로 세상보다 빠르게 움직여요.

- **스테이지 모드**: 스테이지마다 적을 모두 처치하고 출구로. 기록 시간으로 랭킹.
- **로그라이크 모드**: 매번 새로 만들어지는 층을 끝없이 올라가요. 층마다 업그레이드 3개 중 1개 선택. 도달한 층으로 랭킹.
- PC(키보드·마우스)와 모바일(터치, 조작 보조) 모두 지원.

플레이: https://lotusloot.github.io/OverHeatNeon/

## 조작 (PC)

| 키 | 동작 |
|---|---|
| WASD | 이동 |
| 마우스 | 조준 |
| 좌클릭 | 사격 |
| Space | 점프 (공중에서 한 번 더) |
| Shift | 대시 |
| C | 슬라이드 |
| F / 우클릭 | 칼 베기 (적을 조준하면 돌진 베기) |
| Q | 가속 |
| Esc | 일시정지 |

## 랭킹 서버 (Firebase) 설정

랭킹은 Firebase Firestore에 저장돼요. 로그인은 필요 없고 닉네임만 써요.

1. [Firebase 콘솔](https://console.firebase.google.com) → `overheatneon` 프로젝트 → **빌드 → Firestore Database → 데이터베이스 만들기**
   - 위치: `asia-northeast3 (서울)`
   - **프로덕션 모드**로 시작
2. 만들어지면 **규칙** 탭을 열고, 원래 내용을 모두 지운 뒤 이 저장소의 `firestore.rules` 내용을 통째로 붙여 넣고 **게시**.

색인(인덱스)은 따로 만들 필요 없어요.

## GitHub Pages 켜기

저장소 **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main**, 폴더 **/ (root)** → **Save**.
1~2분 뒤 https://lotusloot.github.io/OverHeatNeon/ 에서 열려요.

## 알아 둘 점

게임 계산은 각자 브라우저에서 해서, 개발자 도구를 쓰면 기록을 조작할 수 있어요. 보안 규칙이 말도 안 되는 숫자(너무 빠른 기록, 층보다 너무 많은 처치 수 등)와 기록 수정·삭제는 막아 줘요. 이상한 기록은 Firebase 콘솔 → Firestore에서 그 문서를 직접 지우면 돼요.

`보조` 표시는 모바일 조작 보조(조준 보정·자동 점프)를 켜고 세운 기록이에요.
