# 비영리·공익법인 실무 교육 자료

비영리법인·공익법인·사회적협동조합의 회계와 세무 실무 교육 자료 사이트입니다.

**사이트 주소**: https://tax7942.github.io/nonprofit-edu/

## 구조

```
├─ mkdocs.yml                 # 사이트 설정 + 메뉴(nav)
├─ docs/
│  ├─ index.md                # 홈 (교육 자료 목록)
│  ├─ includes/               # 공통조각 — 여기 수정하면 전 페이지 반영
│  │  ├─ contact.md           #   문의처
│  │  └─ disclaimer.md        #   면책 안내
│  └─ 사회적협동조합/
│     └─ 회계세무-기초교육.md   # 교안
└─ .github/workflows/deploy.yml  # push 시 자동 배포
```

## 새 교안 추가 방법

1. `docs/` 아래에 폴더/md 파일 생성 (예: `docs/사단재단법인/설립절차.md`)
2. `mkdocs.yml`의 `nav:`에 한 줄 등록
3. `docs/index.md` 목록에 링크 추가
4. commit & push → 1~2분 뒤 사이트 자동 갱신

## 공통조각 사용법

문서 안에서 아래 한 줄로 `docs/includes/`의 파일을 삽입합니다.

```
--8<-- "contact.md"
```

## 로컬 미리보기

```
pip install -r requirements.txt
mkdocs serve
```

브라우저에서 http://127.0.0.1:8000 접속.
