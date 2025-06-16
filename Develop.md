# 구글 로그인
## 1. 프론트엔드 구현

### 핵심 로직

1. `Navbar.jsx` (메인 로그인 관리):
   - 로그인 상태 관리 및 UI 표시
   - 구글 로그인 팝업 처리
   - 로그아웃 처리

2. `Home.jsx`:
   - 로그인 상태 확인 및 관리
   - 로그인되지 않은 경우 설문 페이지로 리다이렉트

3. `SurveyMain.jsx`:
   - 로그인 상태 확인 (현재 주석 처리됨)
   - 로그인되지 않은 경우 설문 시작 제한

4. `Recommendation1.jsx` (추천 페이지):
   - 사용자 정보 확인 (`/api/userinfo` 엔드포인트 사용)
   - 로그인된 사용자 이름 표시
   - 추천 API 호출 시 세션 쿠키 포함

### 디버깅 포인트

1. `Navbar.jsx`:
```javascript
console.log("Login check response:", data);
console.error("Error checking login status:", error);
```

2. `Home.jsx`:
```javascript
console.log('Login check response:', data);
console.log('Login state updated:', data.loggedIn);
console.error('Login check error:', error);
```

3. `SurveyMain.jsx`:
```javascript
console.log('Current login state:', isLoggedIn);
console.log('Login check response:', data);
console.error('Login check error:', error);
```

4. `Recommendation1.jsx`:
```javascript
console.error("이름 불러오기 실패:", err);
console.error("추천 요청 실패:", err);
```

<br/>

## 2. 백엔드 구현

### 핵심 로직

1. 앱 설정 (`app.py`):
   - Flask 앱 초기화 및 CORS 설정
   - 세션 쿠키 설정 (크로스 사이트 요청 지원)
   - 구글 OAuth 클라이언트 설정

2. 사용자 인증:
   - Flask-Login을 통한 사용자 세션 관리
   - 구글 OAuth2.0 인증 처리
   - 사용자 정보 검증 및 저장

3. 데이터베이스 관리 (`db.py`):
   - SQLite 데이터베이스 연결 및 초기화
   - 사용자 정보 저장 및 조회
   - 설문 결과 저장 기능

4. 사용자 모델 (`user.py`):
   - 사용자 정보 관리 (ID, 이름, 이메일, 프로필 사진)
   - 데이터베이스 CRUD 작업

### 디버깅 포인트
```python
print(f"Loading user with ID: {user_id}")
print(f"Loaded user: {user}")
print("Checking authentication status...")
print("Session data:", dict(session))
print("Current user:", current_user)
print("Session cookie:", request.cookies.get('session'))
print("All cookies:", request.cookies)
print("Request headers:", dict(request.headers))
```



<br/>

# 설문조사
## 1. 프론트엔드 구현

### 설문 흐름
1. `SurveyMain.jsx`: 설문 시작점
   - 환영 배너와 설명문 표시
   - "설문 시작" 버튼으로 첫 설문 단계로 이동
   - 현재는 로그인 체크 기능이 주석 처리되어 있음

2. 설문 단계별 구현
   - `Survey1.jsx`: 첫 번째 여행 스타일 선택
     - 4가지 여행 스타일 중 선택 (인증형, 맛집탐방형, 관광형, 휴식형)
     - 선택된 값은 `travel_style_1`로 저장

   - `Survey1-1.jsx`: 여행 시 중요 요소 선택
     - 음식점, 액티비티, 관광지 중 우선순위 선택
     - 1순위(15점), 2순위(10점), 3순위(5점)로 점수 부여

   - `Survey1-2.jsx`: 두 번째 여행 스타일 선택
     - 4가지 여행 스타일 중 선택 (관광형, 맛집탐방형, 쇼핑형, 휴식형)
     - 선택된 값은 `travel_style_2`로 저장

   - `Survey2.jsx`: 선호하는 장소 선택
     - 바다, 자연, 도심, 이색거리, 역사, 휴양지 중 최대 2개 선택
     - 1개 선택 시 18점, 2개 선택 시 각각 12점 부여

   - `Survey2-1.jsx`: 여행 목적 선택
     - 지식 쌓기, 체험, 힐링, 탐험 중 최대 2개 선택
     - 1개 선택 시 12점, 2개 선택 시 각각 8점 부여

   - `Survey2-2.jsx`: 필수 방문 장소 선택
     - 스테디셀러, 트렌디, 홍대병 스팟 중 선택
     - 필터 태그로 사용되며 점수는 부여되지 않음

### 공통 UI 구성요소
1. 디자인 요소:
   - 라디오 버튼 선택 방식
   - 점선으로 된 진행 상태 표시바
   - 배경 이미지가 있는 배너
   - 이전/다음 네비게이션 버튼
   - 일관된 디자인을 위한 스타일드 컴포넌트

2. 데이터 처리:
   - localStorage에 응답 저장
   - 백엔드로 POST 요청 전송
   - 오류 발생 시 적절한 메시지 표시

### 디버깅 포인트
1. 로그인 상태:
```javascript
console.log('Current login state:', isLoggedIn);
```

2. 설문 데이터:
```javascript
console.log("Sending survey data:", { travel_style_1: selectedStyle });
console.log("Survey response:", data);
```

<br/>


## 2. 백엔드 구현

### 핵심 로직
1. 설문 제출 처리:
   - POST 요청으로 설문 데이터 수신
   - 응답에 따른 태그 점수 계산
   - 사용자 프로필을 JSON 파일로 저장
   - 성공/오류 응답 반환

2. 점수 계산 방식:
   - 첫 번째 여행 스타일: 30점 (균등 분배)
   - 중요 요소: 1순위 15점, 2순위 10점, 3순위 5점
   - 두 번째 여행 스타일: 30점 (균등 분배)
   - 선호 장소: 1개 선택 시 18점, 2개 선택 시 각각 12점
   - 여행 목적: 1개 선택 시 12점, 2개 선택 시 각각 8점
   - 필수 방문 장소: 필터 태그로만 사용 (점수 없음)

### 태그 매핑
1. 여행 스타일:
```python
style_map_1 = {
    "인증형": ["사진명소", "이색"],
    "맛집탐방형": ["맛집"],
    "관광형": ["문화", "역사", "도심"],
    "휴식형": ["힐링", "자연"]
}
```

2. 중요 요소:
```python
priority_map = {
    "음식점": ["맛집"],
    "액티비티": ["액티비티", "가족"],
    "관광지": ["문화", "역사", "도심", "사진명소", "이색"]
}
```

### 디버깅 포인트
1. 설문 데이터 수신:
```python
print("Received survey data:", data)
print("▶▶▶ Writing survey profile to:", user_file)
```

2. 점수 계산:
```python
print("Computing scores for:", survey_answers)
print(f"Style 1 scores for {style_1}:", {tag: weights[tag] for tag in style_map_1.get(style_1, [])})
print("Final weights:", dict(weights))
```

<br/>


## 3. 기타

1. `SurveyLoading.jsx`:
   - 설문 처리 중 표시되는 로딩 컴포넌트
   - 추천 페이지에서 설문 결과 처리 중에 사용

2. `Home.jsx`와 `Navbar.jsx`:
   - 설문 이력 확인 로직 포함
   - 설문 미완료 시 설문 페이지로 리다이렉트
   - 디버깅 포인트:
     ```javascript
     console.log('User is logged in, checking survey history...');
     console.log('Survey history response:', surveyData);
     ```

3. `user_profile.json`:
   - 최종 설문 결과와 계산된 점수 저장
   - 설문 데이터와 태그 가중치 포함


<br/>

# 도시 추천

<br/>

# 콘텐츠 추천

<br/>

# 챗봇

<br/>

# 테스트
## 1. 프론트엔드 테스트 코드
### 1. 단위 테스트 (Jest + React Testing Library)

1. **필요한 패키지 설치**
```bash
cd frontend
npm install --save-dev @testing-library/react @testing-library/jest-dom @testing-library/user-event jest
```

2. **테스트 디렉터리 구조**
```
frontend/
  src/
    components/
      Navbar.jsx
      __tests__/
        Navbar.test.jsx   ← 단위 테스트 파일
```

3. **테스트 코드: Navbar.test.jsx**
```javascript
import { render, screen, fireEvent, waitFor, act } from '@testing-library/react';
import { BrowserRouter } from 'react-router-dom';
import Navbar from '../Navbar';

// Mock 설정
global.fetch = jest.fn();
const mockOpen = jest.fn();
window.open = mockOpen;
const mockAlert = jest.fn();
window.alert = mockAlert;
console.error = jest.fn();

describe('Navbar Component', () => {
  // 테스트 환경 설정
  const renderNavbar = () => {
    return render(
      <BrowserRouter>
        <Navbar />
      </BrowserRouter>
    );
  };

  beforeEach(() => {
    jest.clearAllMocks();
    fetch.mockReset();
    localStorage.clear();
  });

  // 1. 기본 UI 테스트
  test('renders login button when user is not logged in', () => {
    // Given: 로그인하지 않은 상태
    fetch.mockResolvedValueOnce({
      ok: true,
      json: () => Promise.resolve({ loggedIn: false })
    });

    // When: 컴포넌트 렌더링
    renderNavbar();

    // Then: 로그인 버튼 표시
    const loginButton = screen.getByText('Login');
    expect(loginButton).toBeInTheDocument();
  });

  // 2. 로그인 기능 테스트
  test('opens Google login popup when login button is clicked', () => {
    // Given: 로그인하지 않은 상태
    fetch.mockResolvedValueOnce({
      ok: true,
      json: () => Promise.resolve({ loggedIn: false })
    });

    // When: 로그인 버튼 클릭
    renderNavbar();
    const loginButton = screen.getByText('Login');
    fireEvent.click(loginButton);

    // Then: Google 로그인 팝업 열기
    expect(mockOpen).toHaveBeenCalledWith(
      'https://127.0.0.1:5000/',
      'googleLogin',
      'width=500,height=600'
    );
  });

  // 3. 로그아웃 기능 테스트
  test('handles logout successfully', async () => {
    // Given: 로그인 상태와 로그아웃 API 응답
    fetch
      .mockResolvedValueOnce({
        ok: true,
        json: () => Promise.resolve({ loggedIn: true })
      })
      .mockResolvedValueOnce({
        ok: true,
        json: () => Promise.resolve({ status: 'success' })
      });

    // When: 로그아웃 버튼 클릭
    renderNavbar();
    const logoutButton = await screen.findByText('Logout');
    fireEvent.click(logoutButton);

    // Then: 로그아웃 API 호출 및 알림
    await waitFor(() => {
      expect(fetch).toHaveBeenCalledWith(
        'https://127.0.0.1:5000/logout',
        expect.objectContaining({
          method: 'GET',
          credentials: 'include',
          mode: 'cors',
          headers: {
            'Accept': 'application/json'
          }
        })
      );
      expect(mockAlert).toHaveBeenCalledWith('로그아웃이 완료됐습니다.');
    });
  });

  // 4. 에러 처리 테스트
  test('handles login check error gracefully', async () => {
    // Given: 네트워크 에러
    fetch.mockRejectedValueOnce(new Error('Network error'));

    // When: 컴포넌트 렌더링
    renderNavbar();

    // Then: 로그인 버튼 유지
    const loginButton = screen.getByText('Login');
    expect(loginButton).toBeInTheDocument();
  });
});
```

4. **실행**
```bash
cd frontend
npm test
```

### 2. 테스트 커버리지 리포트 생성

```bash
npm test -- --coverage
```

이 명령어를 실행하면 `frontend/coverage` 디렉토리에 HTML 형식의 커버리지 리포트가 생성됩니다.

### 3. 테스트 실행 시 주의사항

1. **환경 변수**
   - `.env.test` 파일을 생성하여 테스트용 환경 변수 설정
   - `REACT_APP_API_URL=https://127.0.0.1:5000`

2. **Mock 설정**
   - `jest.config.js`에서 필요한 mock 설정
   - `setupTests.js`에서 전역 mock 설정

3. **비동기 처리**
   - `async/await`와 `waitFor` 사용
   - `act`로 상태 업데이트 감싸기

4. **테스트 커버리지**
   - `package.json`의 `jest` 설정에서 커버리지 기준 설정
   - 최소 80% 이상의 커버리지 유지 권장

