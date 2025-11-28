# AuthBloc Core Tests Implementation Plan

## Overview

AuthBloc의 핵심 비즈니스 로직을 검증하기 위한 테스트를 작성합니다. 새 인증 기능과 기존 핵심 기능을 모두 커버합니다.

## 1. Test Environment Setup

### 1.1 Add Test Dependencies

`frontend/pubspec.yaml`에 테스트 패키지 추가:

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  bloc_test: ^9.1.7
  mocktail: ^1.0.3
  build_runner: ^2.4.9
```

### 1.2 Create Mock Classes

`frontend/test/features/auth/presentation/bloc/mocks.dart` 생성:

- `MockSendPhoneCodeUseCase`
- `MockVerifyPhoneCodeUseCase`
- `MockRegisterWithPhoneUseCase`
- `MockLoginWithGoogleUseCase`
- `MockLoginWithFacebookUseCase`
- `MockLinkSocialAccountUseCase`
- `MockLoginUseCase`
- `MockRegisterUseCase`
- `MockLogoutUseCase`
- `MockGoogleSignIn`

## 2. AuthBloc Test Implementation

### 2.1 New Authentication Features (11-13 tests)

**Phone Authentication:**

- Send code - success (코드 발송 성공)
- Send code - failure (네트워크 에러)
- Verify code - existing user (기존 유저 로그인)
- Verify code - new user (신규 유저, 등록 필요)
- Verify code - invalid code (잘못된 코드)
- Register with phone - success (등록 성공)
- Register with phone - failure (등록 실패)

**Google Login:**

- Google login - existing user (기존 유저)
- Google login - new user requiring phone (전화번호 필요)
- Google login - cancelled (사용자 취소)

**Facebook Login:**

- Facebook login - existing user
- Facebook login - new user requiring phone
- Facebook login - cancelled

**Social Account Linking:**

- Link social account - success
- Link social account - failure

### 2.2 Existing Core Features (8-10 tests)

**Email Login:**

- Login - success (로그인 성공)
- Login - invalid credentials (잘못된 인증 정보)
- Login - network error (네트워크 에러)
- Login - unverified email (미인증 이메일)

**Email Register:**

- Register - success (회원가입 성공)
- Register - email already exists (이메일 중복)
- Register - validation error (유효성 검증 실패)
- Register - network error

**Logout:**

- Logout - success
- Logout - with error handling

## 3. Test File Structure

```
frontend/test/
├── features/
│   └── auth/
│       ├── presentation/
│       │   └── bloc/
│       │       ├── mocks.dart (Mock classes)
│       │       ├── auth_bloc_phone_test.dart (Phone auth tests)
│       │       ├── auth_bloc_social_test.dart (Google/Facebook tests)
│       │       └── auth_bloc_email_test.dart (Email login/register tests)
│       └── test_helpers.dart (Helper functions & test data)
└── test_coverage.md (테스트 결과 문서)
```

## 4. Execution & Verification

### 4.1 Run Tests

```bash
cd frontend
flutter test
```

### 4.2 Generate Coverage Report (Optional)

```bash
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
```

## Key Testing Patterns

### BlocTest Pattern

```dart
blocTest<AuthBloc, AuthState>(
  'description',
  build: () {
    // Setup mocks
    return authBloc;
  },
  act: (bloc) => bloc.add(event),
  expect: () => [expectedStates],
  verify: (_) {
    // Verify mock calls
  },
);
```

### Mock Setup Pattern

```dart
when(() => mockUseCase(any()))
    .thenAnswer((_) async => const Right(result));
```

## Expected Outcomes

- ✅ 23-25 test cases implemented
- ✅ All core authentication flows covered
- ✅ Tests passing with green status
- ✅ Business logic verified and documented