# MOA — One Page Site

Static site. No build step.

## Structure
```
index.html          메인 페이지 (PC ≥1100px / MO <1100px 반응형)
MoaScreen.dc.html   PC 왼쪽 플로팅 스크린 컴포넌트
support.js          런타임 (수정 불필요)
assets/             이미지 (WebP q92, 원본 해상도) + SVG 아이콘
```

## GitHub Pages
1. 이 폴더 내용을 저장소 루트에 업로드
2. Settings → Pages → Branch: `main` / `(root)` → Save

## Local preview
파일을 직접 열면(file://) 컴포넌트 로딩이 막힐 수 있어요. 로컬 서버로 확인하세요.
```
npx serve .
# 또는
python3 -m http.server
```

## Notes
- 폰트: Pretendard (jsDelivr CDN)
- 인트로 영상: `introVideoSrc` 값에 영상 URL을 넣으면 재생됩니다.
