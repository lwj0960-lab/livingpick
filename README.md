# 오늘의 생활픽 — 공개 링크 페이지

자취·살림에 바로 써먹는 가성비 생활 꿀템을 매일 한 개씩 모아두는 링크 페이지입니다.

- **라이브 주소**: https://lwj0960-lab.github.io/livingpick/
- **호스팅**: GitHub Pages (브랜치 `main`, 폴더 `/` — 저장소 루트 그대로 서빙)
- **빌드 과정 없음**: 정적 HTML + JSON. `main`에 푸시하면 1~2분 안에 자동 반영됩니다.

## 파일 구조

```
.
├── index.html       # 페이지 본체 (HTML/CSS/JS 한 파일)
├── items.json       # 채널 정보 + 카테고리 + 상품 목록 (여기만 고치면 목록이 바뀝니다)
├── profile.png      # 프로필 이미지 (파비콘·OG 이미지로도 사용)
├── assets/
│   └── ep01.jpg     # 상품 썸네일 (assets/epNN.jpg)
└── README.md
```

## 상품 추가하는 법

### 1) 썸네일 이미지 올리기

`assets/` 폴더에 `epNN.jpg` 형식으로 넣습니다. (예: 2번째 상품 → `assets/ep02.jpg`)

- 정사각형(1:1) 1000px 이상 권장, 300KB 이하
- 파일명은 반드시 **소문자** `ep` + 두 자리 번호 (`ep01`, `ep02`, … `ep10`)

### 2) `items.json`의 `items` 배열에 한 항목 추가

```json
{
  "id": "ep02",
  "ep": 2,
  "category": "kitchen",
  "title": "상품명 (쿠팡 노출 상품명 그대로)",
  "model": "모델명",
  "summary": "한 줄 핵심 특징 · 리뷰 수 등",
  "price": 12900,
  "originalPrice": 19900,
  "discount": 35,
  "shipping": "로켓배송",
  "rating": 4.7,
  "reviews": 1520,
  "thumb": "assets/ep02.jpg",
  "url": "https://link.coupang.com/a/XXXXXXXX",
  "tags": ["검색어", "동의어", "카테고리키워드"],
  "addedAt": "2026-12-01"
}
```

| 필드 | 설명 |
| --- | --- |
| `id` | 고유 ID. `epNN` 형식 권장 |
| `ep` | 회차 번호(숫자). **목록 정렬 기준** — 클수록 위에 표시 |
| `category` | 아래 `categories`의 `id` 중 하나 |
| `title` / `model` / `summary` | 카드에 표시되는 상품명 / 모델명 / 한 줄 설명 |
| `price` | 판매가(숫자, 원). 없으면 가격 영역이 숨겨집니다 |
| `originalPrice` | 정가. `price`보다 클 때만 취소선으로 표시 |
| `discount` | 할인율(숫자). `35` → `35%` |
| `shipping` | `로켓배송`, `무료배송` 등 (선택) |
| `rating` / `reviews` | 평점 / 리뷰 수 (선택) |
| `thumb` | 썸네일 경로 (`assets/epNN.jpg`) |
| `url` | **쿠팡 파트너스 링크**. 카드 전체·제목·버튼이 이 주소로 연결됩니다 |
| `tags` | 검색에 쓰이는 추가 키워드 배열 (제목·요약에 없는 동의어를 넣으면 좋습니다) |
| `addedAt` | 등록일 `YYYY-MM-DD` |

### 3) `updatedAt` 갱신

`items.json` 맨 위의 `"updatedAt"`을 수정 시각으로 바꿔 둡니다.

### 4) 커밋 & 푸시

```bash
git add .
git commit -m "add ep02: 상품명"
git push origin main
```

푸시 후 1~2분이면 https://lwj0960-lab.github.io/livingpick/ 에 반영됩니다.

## 카테고리 추가

`items.json`의 `categories`에 항목을 넣으면 상단 칩이 자동으로 생깁니다.

```json
{ "id": "pet", "label": "반려동물" }
```

상품이 0개인 카테고리는 화면에 표시되지 않으므로 미리 넣어두어도 됩니다.

## 로컬에서 미리 보기

`items.json`을 `fetch`로 읽기 때문에 파일을 더블클릭(`file://`)하면 목록이 뜨지 않습니다.
간단한 서버로 확인하세요.

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## 운영 메모

- **수수료 고지**: 페이지 상단과 푸터에 쿠팡 파트너스 활동 고지가 들어 있습니다. 문구를 지우지 마세요.
- **링크 속성**: 모든 상품 링크에 `rel="nofollow sponsored noopener"`, `target="_blank"`가 적용되어 있습니다.
- **가격·재고**: 표시 가격은 등록 시점 기준입니다. 쿠팡 페이지에서 바뀔 수 있으므로 주기적으로 확인해 주세요.
- **캐시**: `items.json`은 `cache: "no-cache"`로 요청합니다. 그래도 예전 목록이 보이면 새로고침하거나 GitHub Pages 배포가 끝났는지 확인하세요.
- **검색 노출**: 공개 저장소·공개 Pages이므로 검색엔진에 노출될 수 있습니다.
