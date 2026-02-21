- 작성자: 김다연
- 작성일: 2026.02.03
- 관련 PR: https://github.com/boostcampwm2025/web30-TADAK/pull/263
- 참고자료: [Lighthouse 공식 문서](https://developer.chrome.com/docs/lighthouse/overview?hl=ko">https://developer.chrome.com/docs/lighthouse/overview?hl=ko)


## 목표: '대표적인 페이지'와 '검색 엔진 유입이 중요한 페이지'를 위주로 측정하는 것으로 진행

<ol>
<li><strong>최우선 순위 (Landing Page)</strong>:
<ul>
<li><code>LandingPage.tsx</code>: 서비스의 첫 인상이자 가장 많은 검색 유입이 발생할 페이지. 여기서의 SEO 점수가 가장 중요</li>
</ul>
</li>
<li><strong>주요 서비스 페이지 (Main Page)</strong>:
<ul>
<li><code>MainPage.tsx</code>: 로그인 후 사용자가 가장 먼저 마주하는 페이지</li>
</ul>
</li>
</ol>
<h3>랜딩 페이지</h3>

[개선 전: Lighthouse 성능 보고서](https://googlechrome.github.io/lighthouse/viewer/?gist=e93e541919d8c2efb6cc0df4c878eb1f)

<img alt="image" src="https://github.com/user-attachments/assets/efdfa1d9-f721-4ae3-94bb-45e734307554" />

<ul>
<li>
<h3><strong>📊 Lighthouse 분석 결과</strong></h3>
<ul>
<li><strong>성능(76점)</strong>: LCP(가장 큰 콘텐츠 렌더링) 속도가 3.5초로 다소 느리다. 이미지 최적화(WebP)와 크기(width/height) 명시가 필요하다.</li>
<li><strong>접근성(88점)</strong>: <code>&lt;main&gt;</code> 태그 누락, 헤딩(<code>h1</code>~<code>h6</code>) 순서 불일치, 일부 텍스트의 낮은 색상 대비가 발견되었다.</li>
<li><strong>SEO(83점)</strong>: Meta Description이 누락되었고, <code>robots.txt</code>가 정상적으로 설정되지 않았다. <strong>실제 구글 검색 상단 노출</strong>을 위해서는 각 페이지마다 그 페이지를 가장 잘 설명하는 <strong>고유한 Title과 Description</strong>이 필요하다.</li>
</ul>
</li>
<li>
<h2>개선 사항</h2>
<h3><strong>⚡ 성능 1차 개선 (Performance): 76 → 86</strong></h3>
<p>Lighthouse 보고서에 나와있는 내용을 모두 수정하고 점수를 측정했지만, LCP가 최대 점수로 나오지 않았다. 사진에서 보다시피 LCP 때문에 성능 점수가 86점이 나왔고, 시간도 2.5s가 걸렸다.</p>

개선 전 | 문제 개선 | 개선 후
-- | -- | --
이미지 전송 개선 - 예상 절감 용량: 848 KiB | 이미지 최적화: 모든 로고 및 주요 이미지를 WebP 포맷으로 교체, width 및 height 속성을 명시 | 리소스 최적화
  | 정적 리소스 활용: 로고를 public/ 디렉토리로 이동시키고 /logo.webp 경로를 직접 사용 | 빌드 시스템을 거치지 않음
  | 오디오 최적화: MP3 파일 80Kbps로 압축 | 7.7MB → 2.4MB (69% 감소, 5.3MB 절약)
사용하지 않는 자바스크립트 줄이기 - 예상 절감 용량: 123KiB | 코드 스플리팅: React.lazy()와 Suspense로 페이지별 동적 로딩 | 초기 번들 크기: 201KB → 131KB (35% 감소)
TBT(Total Blocking Time) - 50ms | framer-motion 라이브러리에 LazyMotion 적용 | 자바스크립트 실행 시간(TBT) 단축: 50ms → 0ms
애니메이션이 렌더링 되는 시간 때문에 LCP 점수 하락 | 랜딩 페이지의 메인 로고와 제목에서 애니메이션 제거 | LCP 3.5s → 2.7s

<img alt="image" src="https://github.com/user-attachments/assets/8ca302c8-b0c9-42ce-9172-eb2c86d622a7" />

</li>
</ul>
<hr>

<h3><strong>⚡ 성능 2차 개선 (Performance): 86 → 100</strong></h3>
<p>어떤 부분이 LCP의 낮은 점수에 영향을 주는 것인지 파악하기 위해서 랜딩 페이지가 첫 렌더링될 때 어떻게 동작하는지 살펴보았다.</p>
<p>성능 점수가 86점에서 정체된 이유는 리액트의 <strong>CSR(Client Side Rendering)의 고질적인 한계</strong> 때문이었다.</p>
<p>브라우저가 자바스크립트 파일을 모두 다운로드하고 실행하기 전까지는 화면에 아무것도 그리지 못한다.</p>
<p>따라서 100점에 도전하기 위해, CSR의 한계를 정면으로 돌파하는 'App Shell Preredering'을 적용했다.</p>
<p>자바스크립트가 로드되기 전에도 브라우저가 즉시 로고와 제목을 그릴 수 있도록 <strong>index.html</strong>에 정적 스켈레톤을 구성하면, LCP 지표가 자바스크립트 실행 완료 시점이 아닌, <strong>HTML 파싱 즉시</strong>로 앞당겨진다.</p>

개선 전 | 문제 개선 | 개선 후
-- | -- | --
CSR의 한계로 초기에 브라우저가 빈 화면만 보임 | index.html에 직접 정적 App Shell을 주입 | LCP 강제 단축: 2.7s → 0.7s


<h3><strong>⚡ 접근성 (Accessibility): 88 → 95</strong></h3>

개선 전 | 문제 개선 | 개선 후
-- | -- | --
시맨틱 구조 적용 안됨 | 메인 콘텐츠를 <main> 태그로 감싸기 | 접근성 점수: 88 → 91
텍스트와 배경 간의 낮은 대비율(Contrast Ratio) | 텍스트 색상 대비를 강화 | 접근성 점수: 91 → 94


<h3><strong>⚡  검색 유입 최적화 (SEO): 83 → 100</strong></h3>

`robots.txt` 

- **역할**: **검색 로봇의 가이드라인**
    - **크롤링 제어**: 관리자 페이지( `/admin`)나 개인정보가 포함된 페이지 등 검색 결과에 나오면 안 되는 경로를 차단한다.
    - **서버 부하 방지**: 로봇이 불필요한 페이지까지 긁어가는 것을 막아 서버 자원을 아낀다.
    - **사이트맵 위치 안내**: `Sitemap: ...` 이라는 문구를 통해 아래 설명할 사이트맵 파일이 어디에 있는지 로봇에게 직접 알려준다.
    

`sitemap.xml`

- **역할**: **모든 중요한 페이지들의 목록**을 담은 XML 파일
    - **지름길 제공**: 검색 로봇이 복잡한 링크를 소스 코드를 통해 일일이 찾아다니지 않아도, 이 파일만 읽으면 웹사이트의 전체 구조를 한눈에 파악할 수 있다.
    - **인덱싱 가속화**: 새로 만든 페이지나 업데이트된 정보를 검색 엔진이 더 빠르게 발견하고 검색 결과에 반영하도록 돕는다.
    - **우선순위 전달**: 어떤 페이지가 더 중요한지, 얼마나 자주 업데이트되는지 등의 부가 정보를 제공한다.

`Meta.tsx`

- **역할**: React의 특성상 하나의 index.html만 사용하는 한계를 극복하고, **각 페이지마다 고유한 정보**를 브라우저 헤더(./head)에 넣어주는 역할
    - **동적 타이틀 & 설명**: 페이지별로 다른 제목(`<title>`)과 설명(`<meta name="description">`)을 설정하여 검색 결과에서 사용자가 클릭하고 싶게 만든다.
    - **소셜 공유 최적화 (Open Graph)**: 카톡, 슬랙, 페이스북 등에 링크를 올릴 때 나타나는 이미지, 제목, 설명을 관리한다. (예: TADAK 로고와 "실시간 알고리즘 배틀" 문구가 뜨는 기능)

<h3>📈 개선 후 결과</h3>

[개선 후: Lighthouse 성능 보고서](https://googlechrome.github.io/lighthouse/viewer/?gist=13384fbd72c2420891c40328d7651233)

<img alt="image" src="https://github.com/user-attachments/assets/1588d4ba-7c56-4ad0-a28e-cdddbac2dda0" />

<p><strong>Lighthouse 스코어 비교</strong></p>

항목 | 개선 전 (Before) | 개선 후 (After) | 상태
-- | -- | -- | --
Performance | 76 | 100 | 🟢 +24
Accessibility | 88 | 94 | 🟢 +8
Best Practices | 96 | 100 | 🟢 +4
SEO | 83 | 100 | 🟢 +17


<p><strong>Core Web Vitals 및 핵심 지표 비교</strong></p>

지표 (Metrics) | 개선 전 (Before) | 개선 후 (After) | 개선율
-- | -- | -- | --
FCP (First Contentful Paint) | 1.3 s | 0.1 s | 92% 감소
LCP (Largest Contentful Paint) | 3.5 s | 0.1 s | 97% 감소
TBT (Total Blocking Time) | 50 ms | 0 ms | 100% 제거
CLS (Cumulative Layout Shift) | 0 | 0 | 완벽 고정
Speed Index | 1.6 s | 0.1 s | 94% 감소


