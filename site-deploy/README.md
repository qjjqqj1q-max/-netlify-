# 배송 한 번의 지연, 멤버십 하나의 이탈 — 최종 프로젝트 사이트

정적 사이트입니다. 빌드 과정 없이 이 폴더의 내용물을 그대로 올리면 됩니다.

## 구조
- `index.html` 메인 (데이터 시각화 · BGM/볼륨 · 모션 영상 · 전자책 · 슬라이드 · AI 활용 방식)
- `motion.html` 모션 영상 페이지
- `ebook/` 전자책 (StPageFlip 기반, 내용은 `ebook/content.js`에서 수정)
- `assets/` 보고서 PDF·DOCX, 슬라이드 PPTX, MP4, 그래프, BGM
- `VERIFICATION.md` 원본 CSV 재계산 검증 기록

## GitHub → Netlify 배포
1. GitHub에서 새 저장소를 만들고, 이 폴더 안의 항목(`index.html`, `assets`, `ebook` 등)을 저장소 최상위에 올립니다.
2. Netlify → Add new site → Import an existing project → GitHub 저장소 선택.
3. Build command는 비우고, Publish directory는 `.`(또는 비움)으로 둡니다. (`netlify.toml`에 이미 지정되어 있습니다.)
4. 배포가 끝나면 `https://사이트이름.netlify.app/` 로 접속합니다. 이후 GitHub에 올릴 때마다 자동으로 다시 배포됩니다.

## 로컬 확인
`python3 -m http.server 8000` 후 http://localhost:8000
