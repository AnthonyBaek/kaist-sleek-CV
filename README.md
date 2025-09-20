# 소프트웨어 엔지니어 CV 포트폴리오

Modern, Simple, Sleek한 디자인의 소프트웨어 엔지니어 CV 포트폴리오 웹사이트입니다.

## 🚀 프로젝트 개요

이 프로젝트는 순수 HTML, CSS, JavaScript를 사용하여 제작된 반응형 CV 포트폴리오 웹사이트입니다. 최신 웹 디자인 트렌드를 반영한 Modern하고 Simple하며 Sleek한 디자인으로 구성되어 있습니다.

## ✨ 주요 특징

### 🎨 디자인
- **Modern**: 최신 디자인 트렌드 (그라데이션, 글래스모피즘, 카드 디자인)
- **Simple**: 깔끔하고 직관적인 레이아웃
- **Sleek**: 세련되고 우아한 스타일링
- **반응형**: 모바일, 태블릿, 데스크톱 모든 기기 지원

### 🛠️ 기술적 특징
- **순수 웹 기술**: React/Vite 없이 HTML, CSS, JavaScript만 사용
- **타이핑 애니메이션**: 영어와 한글이 번갈아가며 나타나는 멋진 타이핑 효과
- **스무스 스크롤**: 헤더 메뉴 클릭 시 부드러운 스크롤 이동
- **인터랙티브 요소**: 스킬 바 애니메이션, 스크롤 애니메이션
- **Noto Sans KR 폰트**: 한국어 최적화

## 📁 프로젝트 구조

```
exercise-002/
├── index.html          # 메인 HTML 파일
├── style.css           # CSS 스타일시트
├── script.js           # JavaScript 기능
└── README.md           # 프로젝트 문서
```

## 🎯 섹션 구성

### 1. 홈 (Hero Section)
- **타이핑 애니메이션**: 멀티 텍스트 타이핑 효과
- **프로필 이미지**: 글래스모피즘 효과가 적용된 프로필 영역
- **CTA 버튼**: 연락하기, 프로젝트 보기 버튼

### 2. 소개 (About)
- **자기소개**: 개발자 소개 및 경력
- **통계**: 경력, 완료 프로젝트, 고객 만족도

### 3. 기술 (Skills)
- **Frontend**: JavaScript, React, Vue.js, TypeScript
- **Backend**: Node.js, Python, Java, Go
- **Database**: PostgreSQL, MongoDB, Redis
- **DevOps & Tools**: Docker, AWS, Git
- **프로그레스 바**: 스크롤 시 애니메이션되는 스킬 레벨 표시

### 4. 경력 (Experience)
- **타임라인 디자인**: 시각적으로 보기 좋은 경력 이력
- **상세 설명**: 각 경력별 주요 업무 및 성과

### 5. 프로젝트 (Projects)
- **카드 레이아웃**: 프로젝트별 카드 형태로 구성
- **기술 스택**: 각 프로젝트에 사용된 기술 태그
- **링크**: Live Demo, GitHub 링크

### 6. 연락처 (Contact)
- **연락 정보**: 이메일, 전화번호, 위치
- **소셜 링크**: GitHub, LinkedIn, Twitter
- **문의 폼**: 유효성 검사가 포함된 연락 폼

## 🎨 디자인 시스템

### 색상 팔레트
- **Primary**: #3498db (파란색)
- **Secondary**: #2ecc71 (초록색)
- **Background**: #ffffff (흰색)
- **Text**: #333333 (다크 그레이)
- **Gradient**: #667eea → #764ba2

### 타이포그래피
- **Font Family**: Noto Sans KR
- **Weights**: 300, 400, 500, 700

### 애니메이션
- **타이핑 효과**: 80ms 타이핑, 40ms 삭제, 2초 대기
- **스킬 바**: 스크롤 시 1초 애니메이션
- **호버 효과**: 버튼, 카드 등에 부드러운 호버 애니메이션

## 🚀 사용 방법

1. **파일 다운로드**: 프로젝트 파일들을 다운로드
2. **브라우저에서 열기**: `index.html` 파일을 웹 브라우저에서 열기
3. **내용 수정**: 개인 정보에 맞게 내용 수정

### 내용 수정 가이드

#### 1. 개인 정보 수정
```html
<!-- 이름 수정 -->
<h1>김개발</h1>

<!-- 타이핑 텍스트 수정 -->
<span class="typing-text" data-texts='["Your Title", "당신의 직책"]'></span>

<!-- 연락처 수정 -->
<p>your.email@example.com</p>
<p>+82 10-1234-5678</p>
```

#### 2. 경력 정보 수정
```html
<!-- 경력 항목 수정 -->
<h3>직책</h3>
<h4>회사명</h4>
<span class="timeline-date">2020 - 2022</span>
```

#### 3. 프로젝트 정보 수정
```html
<!-- 프로젝트 카드 수정 -->
<h3>프로젝트명</h3>
<p>프로젝트 설명</p>
<div class="project-tech">
    <span class="tech-tag">기술1</span>
    <span class="tech-tag">기술2</span>
</div>
```

## 📱 반응형 디자인

### 브레이크포인트
- **Desktop**: 1200px 이상
- **Tablet**: 768px - 1199px
- **Mobile**: 767px 이하

### 모바일 최적화
- 햄버거 메뉴 네비게이션
- 터치 친화적 버튼 크기
- 가독성 최적화된 폰트 크기

## 🎯 주요 기능

### 1. 타이핑 애니메이션
```javascript
// 멀티 텍스트 타이핑 효과
function multiTypeWriter(element, texts, typeSpeed, deleteSpeed, pauseTime) {
    // 타이핑 로직
}
```

### 2. 스무스 스크롤
```javascript
// 네비게이션 링크 클릭 시 스무스 스크롤
window.scrollTo({
    top: targetPosition,
    behavior: 'smooth'
});
```

### 3. 스킬 바 애니메이션
```javascript
// Intersection Observer를 사용한 스크롤 애니메이션
const skillObserver = new IntersectionObserver(callback, options);
```

### 4. 폼 유효성 검사
```javascript
// 이메일 형식 검사
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
```

## 🔧 커스터마이징

### 색상 변경
```css
:root {
    --primary-color: #3498db;
    --secondary-color: #2ecc71;
    --text-color: #333;
}
```

### 애니메이션 속도 조절
```javascript
// 타이핑 속도 조절
multiTypeWriter(typingText, texts, 80, 40, 2000);
// 80ms: 타이핑 속도
// 40ms: 삭제 속도  
// 2000ms: 대기 시간
```

### 섹션 추가
```html
<!-- 새 섹션 추가 -->
<section id="new-section" class="new-section">
    <div class="container">
        <h2 class="section-title">새 섹션</h2>
        <!-- 내용 -->
    </div>
</section>
```

## 🌟 성능 최적화

- **이미지 최적화**: SVG 아이콘 사용
- **폰트 최적화**: Google Fonts preconnect 사용
- **애니메이션 최적화**: CSS transform 사용
- **스크롤 최적화**: throttle 함수로 성능 최적화

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 연락처

- **이메일**: kim.developer@email.com
- **전화**: +82 10-1234-5678
- **위치**: 서울, 대한민국

---

**Made with ❤️ by 김개발**
