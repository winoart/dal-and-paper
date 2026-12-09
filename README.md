# DAL & PAPER — 쇼케이스 사이트

`index.html` 하나와 `assets/` 폴더로 된 정적 페이지다. 외부 CDN·폰트·스크립트 의존이 없어
GitHub Pages, Netlify, Cloudflare Pages 어디에 올려도 그대로 동작한다.

## 공개 주소 (2026-12-06 배포)

- 사이트: <https://winoart.github.io/dal-and-paper/>
- 저장소: <https://github.com/winoart/dal-and-paper> (public, `main` 브랜치 / root)
- canonical·og:url·og:image 는 이 주소로 이미 반영되어 있다.

## 2호(Vol.02)·번들 반영 (2026-12-10)

Vol.02 〈Four Seasons of Korea〉($9, 런칭 $7 코드 `SEASONS5`)와 Vol.01+02 번들($12), 무료 4K 샘플
($0+)을 한 페이지에 올리면서 사이트를 "두 권 체제"로 정리했다.

- **히어로** — 문구를 두 권 소개로 바꾸고 히어로 이미지를 Vol.02 봄 벚꽃 목업
  (`assets/vol02-interior.jpg`)으로 교체. 가격은 `from $5`, 아래에 `Vol.01 $5 · Vol.02 $7 · both $12`.
- **`#shop` 신설** — 세 상품을 한 줄씩 비교하는 가격 목록. Vol.01 `$5($7)`·Vol.02 `$7($9)`·번들 `$12`,
  각 행 전체가 검로드 링크이고, 아래에 무료 샘플($0+) 링크 한 줄.
- **`#vol02` 신설** — 사계절 4점 배너(`assets/vol02-seasons.jpg`), 6종 목록, "같은 벽" 목업
  (`assets/vol02-gallery.jpg`), $7/$9 구매 박스(24 December까지 런칭가).
- **`#bundle` 신설** — 12점을 한 장에 담은 `assets/bundle-grid.jpg`(번들 썸네일 재사용) + $12
  ("$16 대비 $4 절약, 코드 불필요") CTA.
- **하단 밴드** — Vol.01 단품 $5 CTA를 번들 $12 + 무료 샘플 링크로 교체.
- **FAQ** — "What's the difference between Vol.01 and Vol.02?", "Should I get the bundle?",
  "Can I try before I buy?" 3건 추가, "What exactly do I get?"는 권별 기준으로 수정.
- **JSON-LD/메타** — title·description·og를 Vol.01 & Vol.02로 갱신, Product 하나에 Offer 3건
  (`5.00` Vol.01 / `7.00` Vol.02 / `12.00` 번들).
- 추가 애셋 4개(합 490KB): `vol02-interior.jpg` 1400×933, `vol02-seasons.jpg` 1800×750,
  `vol02-gallery.jpg` 1400×1050, `bundle-grid.jpg` 1100×1100.

```
grep -n "dalpaper.gumroad.com" index.html
```

| 상품 | 링크 | 표기 |
|---|---|---|
| Vol.01 | `/l/quiet-korea?code=QUIET5` | $5 (정가 $7) |
| Vol.02 | `/l/quiet-korea-vol02?code=SEASONS5` | $7 (정가 $9, 2026-12-24까지) |
| 번들 | `/l/quiet-korea-bundle` | $12 |
| 무료 샘플 | `/l/quiet-korea-free` | $0+ |

> `SEASONS5`가 끝나면(2026-12-24 08:08) Vol.02 링크에서 `?code=SEASONS5`를 떼고 `$7` 표기를 `$9`로,
> JSON-LD 두 번째 Offer의 `price`를 `9.00`으로 바꾼다. 번들 $12는 그대로 둔다.

### 확인한 것 (2026-12-10)

- 네 상품 URL 모두 HTTP 200, 상품 페이지 표기 가격 $5/$9/$12/$0+ 일치.
- 태그 짝·CSS 중괄호 균형, 내부 앵커(`#shop` `#vol02` `#bundle` `#pieces` `#print` `#faq`) 전부 존재.
- 본명·매장명·연락처·주소 등 개인 정체성 문구 없음(금지어 검색).

## 출시 반영 (2026-12-07)

Gumroad 상품이 공개되어(`https://dalpaper.gumroad.com/l/quiet-korea`) 버튼 3곳을 실제 판매
URL로 바꾸고 JSON-LD를 `InStock`으로 갱신했다. 런칭 할인가 $5(코드 `QUIET5`)가 자동 적용되도록
모든 구매 링크에 `?code=QUIET5`를 붙였다 — 검로드 체크아웃 화면에는 코드 입력칸이 없어서,
링크에 실어야 $5가 적용된다.

```
grep -n "dalpaper.gumroad.com" index.html
```

- 상단 내비게이션 버튼 → `Get the set · $5`
- 히어로 CTA → `Get the set on Gumroad`, 가격 표시 $5 / 정가 $7
- 하단 배너 CTA → `Get the set on Gumroad · $5`
- JSON-LD `offers` → `price 5.00`, `availability InStock`, `url` 상품 주소

> 할인 코드 `QUIET5`는 검로드에서 종료일 없이 Live 상태다. 정가 $7로 돌아갈 때는 버튼의
> `?code=QUIET5`를 떼고 금액 표기를 $7로 되돌린다.

<details>
<summary>처음 배포할 때 쓴 메모 (반영 완료)</summary>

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

</details>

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
