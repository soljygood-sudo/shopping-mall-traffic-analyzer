# Photoism 쇼핑몰 분석기 — Vercel 배포 가이드

## 📁 파일 구성
```
photoism-analyzer/
├── app/
│   ├── layout.js          ← 레이아웃
│   ├── page.js            ← 메인 UI (Client)
│   └── api/analyze/
│       └── route.js       ← 분석 API (Server)
├── lib/
│   ├── mallDB.js          ← 텍사스+조지아 DB
│   ├── analyzer.js        ← 트래픽·등급·7축 계산
│   └── placesApi.js       ← Google Places API
├── .env.example           ← 환경변수 템플릿
├── next.config.mjs
└── package.json
```

---

## 🚀 Vercel 배포 방법 (15분)

### 1단계 — GitHub 업로드
```bash
git init
git add .
git commit -m "Photoism Analyzer v1.0"
# GitHub에서 새 레포 생성 후:
git remote add origin https://github.com/YOUR_NAME/photoism-analyzer.git
git push -u origin main
```

### 2단계 — Vercel 배포
1. [vercel.com](https://vercel.com) 접속 → GitHub 로그인
2. **Add New Project** → 방금 만든 레포 선택
3. **Import** → 자동 감지됨 (Next.js)
4. **Environment Variables** 섹션에 아래 추가:
   ```
   GOOGLE_PLACES_API_KEY  = AIza...
   NEXT_PUBLIC_GOOGLE_MAPS_KEY = AIza...
   ```
5. **Deploy** 클릭
6. 완료! URL 자동 발급 (예: `https://photoism-analyzer.vercel.app`)

> ⚠️ API 키 없어도 배포 및 DB 기반 분석은 정상 작동합니다.
> 키가 있으면 DB 미등록 단지도 Google Places 실시간 검색이 가능합니다.

---

## 🔑 Google API 키 발급 방법

### Places API 키
1. [console.cloud.google.com](https://console.cloud.google.com) 접속
2. 새 프로젝트 생성 (예: `Photoism Analyzer`)
3. **APIs & Services** → **Enable APIs**
   - `Places API` 활성화
   - `Maps JavaScript API` (지도 표시용, 선택)
4. **Credentials** → **Create Credentials** → **API Key**
5. API 키 복사 → Vercel 환경변수에 붙여넣기

### 월 비용 예상
- Places Text Search: $32 / 1,000건
- Maps Embed: 무료
- 구글 월 $200 크레딧 제공 → **약 6,000건까지 무료**
- 하루 50건 분석 기준: **완전 무료**

---

## 🔄 로컬 개발
```bash
npm install
cp .env.example .env.local
# .env.local에 API 키 입력 (선택)
npm run dev
# → http://localhost:3000
```

---

## 💡 DB 단지 추가
`lib/mallDB.js` 파일 하단 `MALLS` 배열에 추가:
```javascript
{
  id: "새단지_id",
  state: "TX", city: "도시명",
  name: "단지명",
  address: "전체주소",
  lat: 32.9785, lng: -96.9022,  // Google Maps에서 확인
  sqft: 100000, parking: 400,
  anchor: "앵커 테넌트명",
  grade: "B+",
  dailyMin: 2500, dailyMax: 4500,
  monthlyMin: 75000, monthlyMax: 135000,
  openYear: 2020,
  rel: "★★", conf: 70, err: "±25~35%",
  feature: "특징 설명",
  visitor: "주요 방문객",
  note: "데이터 출처",
  keys: ["검색키워드1", "검색키워드2"],
  stores: ["입점매장1", "입점매장2"],
},
```

---

## 📊 주요 기능 정리

| 기능 | 설명 |
|------|------|
| DB 매칭 | 텍사스 + 조지아 24개 단지 즉시 응답 |
| 매장 → 단지 | "SomiSomi Frisco" 입력 → Frisco Ranch 단지 분석 |
| Places API | DB 미등록 주소 → Google 실시간 데이터 수집 |
| 7축 평가 | Photoism 특화 K-culture / MZ / 트래픽 / SNS 분석 |
| 지도 표시 | Google Maps Embed (API 키 있을 때) |
| CSV 다운로드 | 분석 결과 즉시 저장 |
| 히스토리 | 브라우저 localStorage에 50건 저장 |
| 반응형 | 모바일·태블릿·데스크탑 모두 지원 |
