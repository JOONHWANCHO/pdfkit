# PDFBlast — 배포 & 수익화 가이드

## 📁 파일 구조
```
pdfblast/
├── index.html              ← 메인 허브 (31개 도구 전체)
├── favicon.svg
├── sitemap.xml             ← Google Search Console에 제출
├── robots.txt
├── _headers                ← Cloudflare Pages 보안/캐시 헤더
├── 404.html
├── merge-pdf/index.html    ← SEO 개별 도구 페이지
├── split-pdf/index.html
├── compress-pdf/index.html
├── sign-pdf/index.html
├── image-to-pdf/index.html
├── pdf-to-jpg/index.html
├── protect-pdf/index.html
├── rotate-pdf/index.html
├── strip-metadata/index.html
├── hwp-to-pdf/index.html   ← 한국 시장 킬러 트래픽
├── word-to-pdf/index.html
└── pdf-to-word/index.html
```

---

## 🚀 STEP 1: GitHub 업로드

### 방법 A — 브라우저 (코딩 불필요)
1. https://github.com/new → 저장소 이름: `pdfblast` → Public → Create
2. "uploading an existing file" 클릭
3. ZIP 압축 해제 후 **pdfblast 폴더 안의 모든 파일** 드래그&드롭
4. "Commit changes" 클릭

### 방법 B — 터미널
```bash
cd pdfblast   # ZIP 압축 해제한 폴더
git init
git add .
git commit -m "initial: PDFBlast"
git branch -M main
git remote add origin https://github.com/내아이디/pdfblast.git
git push -u origin main
```

### GitHub Pages 활성화
- 저장소 → Settings → Pages
- Source: **Deploy from a branch** → Branch: **main** → 폴더: **/ (root)**
- Save → 2~3분 후 `https://내아이디.github.io/pdfblast` 확인

---

## 🌐 STEP 2: Cloudflare 연결 (도메인 있을 때)

### DNS 설정
```
Type    Name    Content                    Proxy
CNAME   www     내아이디.github.io           ✅ ON
CNAME   @       내아이디.github.io           ✅ ON
```

### Cloudflare 최적화 (전부 무료)
- Speed → Auto Minify: HTML ✅ CSS ✅ JS ✅
- Speed → Brotli: ON
- Speed → Rocket Loader: **OFF** (pdf-lib 충돌 방지)
- SSL/TLS → Always Use HTTPS: ON

---

## 💰 STEP 3: AdSense 활성화

승인 후 **모든 HTML 파일** 상단의 `window.AD` 블록 수정:

```js
window.AD = {
  on:  true,                        // ← false → true
  pub: "ca-pub-XXXXXXXXXXXXXXXX",   // ← 실제 Publisher ID
  slots: {
    hero:   "실제슬롯ID",  // 히어로 아래   ★★★★★
    mid:    "실제슬롯ID",  // 섹션 사이     ★★★★☆
    modal:  "실제슬롯ID",  // 모달 하단     ★★★★★
    result: "실제슬롯ID",  // 다운로드 직후 ★★★★★ (CTR 최고)
    footer: "실제슬롯ID",  // 푸터 위       ★★★☆☆
  }
};
```

---

## 🧪 로컬 테스트 방법

> ⚠️ `file://`로 직접 열면 라이브러리가 차단됩니다.  
> 반드시 로컬 서버를 사용하세요!

```bash
# 방법 1: Python (추천)
cd pdfblast
python3 -m http.server 8080
# → http://localhost:8080 접속

# 방법 2: Node.js
npx serve .
# → http://localhost:3000 접속
```

---

## ✅ 출시 전 체크리스트
- [ ] `sitemap.xml`의 도메인을 실제 도메인으로 수정
- [ ] `robots.txt`의 Sitemap URL 수정
- [ ] `localhost:8080`에서 Merge/Sign/Compress 기능 테스트
- [ ] Google Search Console 등록 후 sitemap 제출
- [ ] Google Analytics 4 설치
