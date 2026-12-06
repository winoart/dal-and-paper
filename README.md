# DAL & PAPER — 쇼케이스 사이트

`index.html` 하나와 `assets/` 폴더로 된 정적 페이지다. 외부 CDN·폰트·스크립트 의존이 없어
GitHub Pages, Netlify, Cloudflare Pages 어디에 올려도 그대로 동작한다.

## 올리기 전에 바꿀 것 (2곳)

1. **Gumroad 상품 주소** — `index.html` 안에서 `https://dalpaper.gumroad.com/l/quiet-korea` 를
   실제 상품 URL로 바꾼다. 세 곳에 있다.
   ```
   grep -n "gumroad.com/l/quiet-korea" index.html
   ```
   - 상단 내비게이션 버튼
   - 히어로 CTA
   - 하단 초록 배너 CTA
   - (JSON-LD 구조화 데이터의 `offers.url`에도 있다)

2. **사이트 주소** — `dalpaper.github.io` 를 실제 주소로 바꾼다 (canonical, og:url, og:image).
   ```
   grep -n "dalpaper.github.io" index.html
   ```

## GitHub Pages로 공개

```bash
# 새 저장소(예: dalpaper.github.io)를 만들고 이 폴더의 내용을 올린다
cd site
git init
git add .
git commit -m "DAL & PAPER — Quiet Korea"
git branch -M main
git remote add origin git@github.com:<USERNAME>/<USERNAME>.github.io.git
git push -u origin main
```

- 저장소 이름이 `<USERNAME>.github.io` 면 `https://<USERNAME>.github.io/` 로 바로 뜬다.
- 다른 이름이면 Settings → Pages → Branch: `main` / root 로 지정하면
  `https://<USERNAME>.github.io/<REPO>/` 로 뜬다. 이 경우 위 주소들도 그에 맞춰 고친다.
- 공개까지 1~2분 걸린다.

## 구성

| 파일 | 쓰임 |
|---|---|
| `index.html` | 랜딩 전체 (CSS·구조화 데이터 포함, JS 없음) |
| `assets/hero.jpg` | 산수 원화 와이드 (예비 히어로) |
| `assets/art-01…06.jpg` | 작품 6종 (900×1200) |
| `assets/interior.jpg` | 달항아리 액자 목업 |
| `assets/gallery.jpg` | 세 점 나란히 목업 |
| `assets/devices.jpg` | 데스크탑+폰 목업 |
| `assets/grid.jpg` | 6종 그리드 (og:image) |

## 확인한 것

- 1440px·390px 두 폭에서 가로 스크롤 없음 (`scrollWidth == innerWidth`)
- 이미지 `width/height` 지정 + `height:auto` 로 레이아웃 흔들림 없음
- 외부 요청 0건 (폰트는 시스템 폰트 스택, 아이콘은 인라인 SVG, 파비콘은 data URI)
