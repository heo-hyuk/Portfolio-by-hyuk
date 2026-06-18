# 모바일 청첩장 메이커

실시간 미리보기로 직접 만드는 모바일 청첩장 서비스입니다.

---

## 기술 스택

| 구분 | 기술 |
|------|------|
| 프론트엔드 | React 19, TypeScript, Vite, TailwindCSS 4 |
| 백엔드 | Cloudflare Pages Functions (Edge) |
| 데이터 저장 | Cloudflare KV (청첩장·RSVP·방명록) |
| 파일 저장 | Cloudflare R2 (이미지·BGM) |
| 배포 | Cloudflare Pages |
| 장소 검색 | Kakao Local API |
| 카카오 공유 | Kakao JavaScript SDK |

---

## 폴더 구조

```
wedd/
├── src/
│   ├── pages/
│   │   ├── LandingPage.tsx       # 메인 랜딩 페이지
│   │   ├── MakePage.tsx          # 청첩장 제작 페이지
│   │   ├── ViewPage.tsx          # 청첩장 보기 페이지
│   │   ├── FullViewPage.tsx      # 전체 미리보기
│   │   ├── SamplePage.tsx        # 샘플 청첩장
│   │   ├── ManagePage.tsx        # 관리자 페이지
│   │   ├── PrivacyPage.tsx       # 개인정보처리방침
│   │   └── NotFoundPage.tsx      # 404
│   ├── components/
│   │   ├── Cover*.tsx            # 커버 스타일 컴포넌트 (7종)
│   │   ├── BGMPlayer.tsx         # BGM 플레이어
│   │   ├── Gallery.tsx           # 갤러리
│   │   ├── Guestbook.tsx         # 방명록
│   │   ├── Rsvp.tsx              # 참석여부
│   │   ├── KakaoShare.tsx        # 카카오 공유
│   │   └── ...
│   ├── context/
│   │   ├── WeddingContext.tsx     # 청첩장 데이터 컨텍스트
│   │   └── WeddingIdContext.tsx   # slug 컨텍스트
│   ├── data/
│   │   ├── bgmList.ts            # BGM 목록
│   │   └── config.ts             # 기본 설정값
│   ├── types/
│   │   └── wedding.ts            # 타입 정의
│   └── utils/
│       ├── imageCompressor.ts    # 이미지 압축
│       └── uploadImage.ts        # 이미지 업로드
├── functions/
│   ├── api/
│   │   ├── wedding/
│   │   │   ├── save.ts           # POST  청첩장 저장
│   │   │   └── [slug].ts         # GET   청첩장 조회
│   │   ├── rsvp/[weddingId].ts   # GET/POST RSVP
│   │   ├── guestbook/[weddingId].ts # GET/POST/DELETE 방명록
│   │   ├── manage/[slug].ts      # GET/DELETE 관리자
│   │   ├── upload.ts             # POST  이미지 업로드
│   │   ├── images/[key].ts       # GET   이미지 서빙
│   │   ├── upload-bgm.ts         # POST  BGM 업로드
│   │   ├── bgm/[key].ts          # GET   BGM 서빙
│   │   └── venue-search.ts       # GET   장소 검색
│   └── view/[slug].ts            # OG 태그 동적 주입
├── wedding-admin/                # 관리자 대시보드 (모노레포)
│   ├── src/
│   ├── functions/
│   └── ...
├── docs/                         # 고객 가이드 및 크몽 등록 자료
│   ├── customer-guide-basic.md
│   ├── customer-guide-permanent.md
│   ├── kmong-listing.md
│   └── faq.md
├── public/
│   └── _redirects                # SPA 라우팅
└── wrangler.toml                 # Cloudflare 설정
```

---

## 개발 가이드

### 사전 요구사항

- Node.js 18 이상
- Cloudflare 계정 및 wrangler CLI

### 로컬 실행

```bash
# 의존성 설치
npm install

# 로컬 개발 서버 실행 (KV/R2는 로컬 시뮬레이션)
npx wrangler pages dev dist --kv KV --r2 IMAGES --r2 BGM_BUCKET

# 또는 Vite 개발 서버만 (API 없이 프론트엔드 확인)
npm run dev
```

### 빌드

```bash
npm run build
```

### 배포

```bash
# Cloudflare Pages에 직접 배포
npx wrangler pages deploy dist --project-name wedd
```

GitHub main 브랜치에 push하면 Cloudflare Pages에서 자동 배포됩니다.

### 환경변수 설정

Cloudflare Pages 대시보드 → Settings → Variables and secrets:

| 이름 | 설명 |
|------|------|
| `KAKAO_REST_KEY` | 카카오 REST API 키 (장소 검색) |
| `VITE_KAKAO_JS_KEY` | 카카오 JavaScript 키 (공유) |

Cloudflare Pages 대시보드 → Settings → Bindings:

| 이름 | 종류 | 설명 |
|------|------|------|
| `KV` | KV Namespace | 청첩장·RSVP·방명록 데이터 |
| `IMAGES` | R2 Bucket | 이미지 파일 저장 |
| `BGM_BUCKET` | R2 Bucket | BGM 파일 저장 |
