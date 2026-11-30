# 봉봉 대시보드 🏠

봉봉님의 하루를 한 화면에 담은 인터랙티브 대시보드입니다.
iPhone 홈 화면에 추가하면 앱처럼 열리는 정적 웹앱(PWA)이고, 빌드 도구나 프레임워크 없이
`index.html` 하나로 동작합니다.

## 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 전체 (스타일 · 아이소메트릭 방 SVG · 스크립트 내장) |
| `data.json` | 화면에 뿌리는 데이터. 매일 아침 갱신되는 파일 |
| `manifest.webmanifest` | PWA 매니페스트 (이름, 아이콘, 테마) |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | 홈 화면 아이콘 |
| `README.md` | 이 문서 |

외부 CDN, 외부 이미지, 웹폰트를 쓰지 않습니다. 오프라인에서도 화면이 그대로 뜹니다.

## 배포 (GitHub → Netlify)

1. 이 폴더의 파일을 GitHub 저장소 루트에 그대로 올립니다.
2. Netlify에서 **Add new site → Import an existing project → GitHub** 로 저장소를 고릅니다.
3. 설정은 비워 둡니다.
   - Build command: *(없음)*
   - Publish directory: `/` (저장소 루트)
4. 배포가 끝나면 나오는 주소를 iPhone Safari로 엽니다.
5. **공유 → 홈 화면에 추가** 를 누르면 `봉봉 대시보드` 아이콘으로 설치됩니다.

> `index.html`을 루트에 두면 `https://<사이트주소>/` 만으로 열립니다.

## data.json 갱신

화면은 항상 `data.json`을 먼저 읽고, 읽지 못하면 `index.html` 안에 들어 있는 같은 내용의
fallback 데이터로 그립니다. 그래서 **`data.json`만 새로 써서 올리면** 화면이 바뀝니다.

```jsonc
{
  "version": 1,
  "updated": "2026-11-30T07:54:00+09:00",   // 마지막 갱신 시각 (화면 하단에 표시)
  "owner": { "name": "봉봉", "assistant": "구름이" },
  "gumi": {
    "line": "방에서 구름이를 눌렀을 때 나오는 한마디",
    "briefing": ["브리핑 1", "브리핑 2", "브리핑 3"]
  },
  "sections": [
    {
      "id": "today",              // 섹션 id (HTML 앵커: #sec-today)
      "cat": "today",             // 필터 카테고리: today | twins | prize | life | system
      "emoji": "☀️",
      "title": "오늘",
      "subtitle": "브리핑 · 캘린더 · 루틴",
      "cards": [
        {
          "id": "calendar",       // 카드 id (앵커: #card-calendar)
          "cat": "today",
          "icon": "📅",
          "tone": "crimson",      // gumi | crimson | gold | mint | sky | sand | system
          "title": "캘린더",
          "subtitle": "11/30 ~ 12/14",
          "badge": { "text": "비어 있음", "tone": "calm" },   // tone: live | wait | on | calm | attention
          "rows": [ { "k": "다음 일정", "v": "12/15" } ],
          "bullets": ["자유 문장 목록"],
          "note": "카드 아래 회색 설명 박스"
        }
      ]
    }
  ]
}
```

- `badge.dday` 또는 `rows[].dday` 에 `"2026-12-11"` 같은 날짜를 넣으면 `D-11` / `오늘` 로 자동 계산됩니다.
- 카드에서 쓰는 키는 모두 선택입니다. `rows`·`bullets`·`note` 중 있는 것만 그려집니다.
- 방 안의 오브젝트는 `cat` 값으로 필터됩니다.
  `⚾ 트윈스 → twins`, `🎁 럭키 → prize`, `📅 캘린더 → today`, `📦 택배 → life`.
- 값이 길면 자동으로 줄바꿈 배치로 바뀝니다(18자 초과).

## 손보는 곳

- 방 illustration: `index.html` 안의 `<svg class="room-svg">` 블록 (순수 인라인 SVG, 외부 이미지 없음)
- 색·타이포: `:root` 의 CSS 변수
- 카드 문구: `data.json` 만 고치면 됩니다.

## 개인정보

이 저장소는 공개됩니다. 실제 이름·전화번호·주소·이메일·계정 아이디·볼트 정보는 넣지 않았고,
일정·응모·리뷰 정보는 개인을 특정할 수 없는 요약으로만 담았습니다.
`data.json`을 갱신할 때도 같은 기준을 지켜 주세요.
