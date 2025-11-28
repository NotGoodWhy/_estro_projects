# ESTRO - 공사비 예측 및 견적 자동화 플랫폼

![ESTRO Logo](assets/images/logo.png)

> "Estimate" + "Pro"의 조합으로 탄생한 마에스트로 같은 견적 지휘자

## 📋 프로젝트 개요

ESTRO는 **공사비 예측 + 견적 자동화 + 고객·업체·벤더 연결**을 하나로 통합한 3-in-1 플랫폼입니다. 기존의 매칭 서비스 중심 경쟁사들과 달리, 견적 자동화부터 프로젝트 관리, 벤더 연동까지 포함한 풀스택 솔루션을 제공합니다.

### 🎯 타겟 사용자
- **일반 사용자 & 부동산 관련 업자**: 셀프 공사 견적 계산
- **시공사(Contractor)**: 모바일 견적 생성 및 발송
- **자재 벤더**: 가격 카탈로그 노출 및 네트워킹

### 🚀 차별화 포인트
- 경쟁사(HomeAdvisor, Thumbtack, Angi)는 매칭에만 집중
- ESTRO는 견적 → 매칭 → 프로젝트 관리 → 정산까지 원스톱 서비스

## 🛠 기술 스택

### Frontend
- **Framework**: Flutter (Cross-platform)
- **Language**: Dart
- **State Management**: flutter_bloc (Clean Architecture)
- **UI Components**: Material Design 3
- **Architecture**: Clean Architecture with Feature-first organization
- **Design System**: Figma + Flutter Integration
- **Code Generation**: Freezed, json_annotation, build_runner

### Design & Development Tools
- **Design Tool**: Figma
- **Figma Plugins**: 
  - Figma to Flutter (디자인 → 코드 변환)
  - Flutter Icons (아이콘 관리)
  - Material Design Icons (Material 아이콘 통합)
  - Design Tokens (색상, 타이포그래피 토큰)
- **Version Control**: Git + GitHub
- **Project Management**: GitHub Projects

### Backend
- **Framework**: ASP.NET Core 8.0
- **Language**: C# 12
- **Database**: Azure SQL Database
- **ORM**: Entity Framework Core
- **Authentication**: JWT + ASP.NET Core Identity
- **API**: RESTful Web API
- **Caching**: Azure Redis Cache
- **Storage**: Azure Blob Storage
- **CDN**: Azure CDN

### Infrastructure
- **Cloud Platform**: Microsoft Azure
- **Containerization**: Docker + Azure Container Instances
- **CI/CD**: GitHub Actions + Azure DevOps
- **Monitoring**: Azure Application Insights
- **Secrets Management**: Azure Key Vault

### 지원 플랫폼
- **Primary**: Android (API 30+), iOS (15.0+)
- **Future**: Web PWA, Tablet

## 📱 앱 구조

### 통합 앱 구조 (역할 기반 UI)
```
estro_unified/      # 통합 앱 (역할 기반 UI)
├── lib/
│   ├── core/                    # 공통 기능
│   ├── features/                # 기능별 모듈
│   ├── shared/                  # 공유 컴포넌트
│   └── roles/                   # 역할별 UI 및 로직
│       ├── user/                # 일반 사용자
│       ├── constructor/         # 시공업체
│       ├── vendor/              # 자재 벤더
│       ├── superuser/           # 슈퍼유저
│       └── admin/               # 관리자
```

## 👥 역할 기반 아키텍처

### 역할 정의 및 권한

#### 1. **User (일반 사용자)**
- **주요 기능**: 셀프 견적 계산, 프로젝트 요청, 업체 매칭
- **접근 권한**: 
  - 견적 계산기 사용
  - 프로젝트 등록 및 관리
  - 업체 리뷰 및 평가
  - 기본 프로필 관리
- **제한사항**: 견적 생성 제한 (무료 플랜), 고급 분석 불가

#### 2. **Constructor (시공업체)**
- **주요 기능**: 견적 생성/발송, 프로젝트 관리, 고객 커뮤니케이션
- **접근 권한**:
  - 무제한 견적 생성 및 PDF 출력
  - 고객 프로젝트 조회 및 견적 제안
  - 실시간 채팅 및 알림
  - 수익 분석 및 리포트
- **추가 기능**: 팀 관리, 일정 관리, 자재 주문

#### 3. **Vendor (자재 벤더)**
- **주요 기능**: 제품 카탈로그 관리, 가격 업데이트, 주문 처리
- **접근 권한**:
  - 제품 카탈로그 등록 및 관리
  - 실시간 가격 업데이트
  - 주문 및 배송 관리
  - 마케팅 및 프로모션
- **제한사항**: 고객 직접 접근 불가, 견적 생성 불가

#### 4. **SuperUser (슈퍼유저)**
- **주요 기능**: 모든 기능 접근, 고급 분석, 시스템 모니터링
- **접근 권한**:
  - 모든 역할의 기능 사용 가능
  - 고급 분석 및 리포팅
  - 시스템 성능 모니터링
  - 사용자 지원 및 문제 해결
- **특별 권한**: 데이터 내보내기, 커스텀 설정

#### 5. **Admin (관리자)**
- **주요 기능**: 시스템 관리, 사용자 관리, 설정 관리
- **접근 권한**:
  - 사용자 계정 관리 및 권한 설정
  - 시스템 설정 및 구성
  - 결제 및 구독 관리
  - 보안 및 감사 로그
  - 플랫폼 통계 및 분석
- **제한사항**: 비즈니스 로직 수정 불가

### 역할별 UI 구조

```dart
// 역할 기반 네비게이션 구조
class RoleBasedNavigation {
  static Widget getNavigationForRole(UserRole role) {
    switch (role) {
      case UserRole.user:
        return UserNavigation();
      case UserRole.constructor:
        return ConstructorNavigation();
      case UserRole.vendor:
        return VendorNavigation();
      case UserRole.superuser:
        return SuperUserNavigation();
      case UserRole.admin:
        return AdminNavigation();
    }
  }
}
```

### 권한 관리 시스템

```dart
// 권한 기반 접근 제어
class PermissionManager {
  static bool hasPermission(UserRole role, Permission permission) {
    return _rolePermissions[role]?.contains(permission) ?? false;
  }
  
  static const Map<UserRole, List<Permission>> _rolePermissions = {
    UserRole.user: [
      Permission.viewEstimates,
      Permission.createProject,
      Permission.viewContractors,
    ],
    UserRole.constructor: [
      Permission.createEstimates,
      Permission.manageProjects,
      Permission.viewCustomers,
      Permission.exportReports,
    ],
    UserRole.vendor: [
      Permission.manageCatalog,
      Permission.updatePrices,
      Permission.viewOrders,
    ],
    UserRole.superuser: [
      // 모든 권한
    ],
    UserRole.admin: [
      Permission.manageUsers,
      Permission.systemSettings,
      Permission.viewAnalytics,
    ],
  };
}
```

### 역할별 주요 기능 매핑

#### User (일반 사용자)
```dart
// User-specific features
class UserFeatures {
  static const List<String> mainFeatures = [
    '견적 계산기',
    '프로젝트 등록',
    '업체 찾기',
    '리뷰 작성',
    '프로필 관리',
  ];
  
  static const List<String> navigationItems = [
    '홈',
    '견적',
    '프로젝트',
    '업체',
    '프로필',
  ];
}
```

#### Constructor (시공업체)
```dart
// Constructor-specific features
class ConstructorFeatures {
  static const List<String> mainFeatures = [
    '견적 생성',
    '프로젝트 관리',
    '고객 관리',
    '일정 관리',
    '수익 분석',
    '팀 관리',
  ];
  
  static const List<String> navigationItems = [
    '대시보드',
    '견적 관리',
    '프로젝트',
    '고객',
    '일정',
    '분석',
  ];
}
```

#### Vendor (자재 벤더)
```dart
// Vendor-specific features
class VendorFeatures {
  static const List<String> mainFeatures = [
    '제품 카탈로그',
    '가격 관리',
    '주문 처리',
    '재고 관리',
    '마케팅',
    '분석',
  ];
  
  static const List<String> navigationItems = [
    '대시보드',
    '제품',
    '주문',
    '재고',
    '마케팅',
    '분석',
  ];
}
```

#### SuperUser (슈퍼유저)
```dart
// SuperUser-specific features
class SuperUserFeatures {
  static const List<String> mainFeatures = [
    '전체 대시보드',
    '고급 분석',
    '시스템 모니터링',
    '사용자 지원',
    '데이터 관리',
    '커스텀 설정',
  ];
  
  static const List<String> navigationItems = [
    '대시보드',
    '분석',
    '모니터링',
    '지원',
    '데이터',
    '설정',
  ];
}
```

#### Admin (관리자)
```dart
// Admin-specific features
class AdminFeatures {
  static const List<String> mainFeatures = [
    '사용자 관리',
    '시스템 설정',
    '결제 관리',
    '보안 관리',
    '통계 분석',
    '감사 로그',
  ];
  
  static const List<String> navigationItems = [
    '대시보드',
    '사용자',
    '시스템',
    '결제',
    '보안',
    '통계',
  ];
}
```

### 역할 전환 시스템

```dart
// 역할 전환 및 다중 역할 지원
class RoleManager {
  static UserRole? _currentRole;
  static List<UserRole> _availableRoles = [];
  
  static Future<void> switchRole(UserRole newRole) async {
    if (!_availableRoles.contains(newRole)) {
      throw UnauthorizedException('Role not available for this user');
    }
    
    _currentRole = newRole;
    await _updateUIForRole(newRole);
    await _saveCurrentRole(newRole);
  }
  
  static Future<void> _updateUIForRole(UserRole role) async {
    // UI 업데이트 로직
    final navigation = RoleBasedNavigation.getNavigationForRole(role);
    // 네비게이션 업데이트
  }
}
```

### 상태 관리 구조

```dart
// 역할별 상태 관리
@freezed
class RoleState with _$RoleState {
  const factory RoleState.initial() = _Initial;
  const factory RoleState.loading() = _Loading;
  const factory RoleState.loaded({
    required UserRole currentRole,
    required List<UserRole> availableRoles,
    required Map<String, dynamic> roleData,
  }) = _Loaded;
  const factory RoleState.error(String message) = _Error;
}

// 역할 관리 Bloc
class RoleBloc extends Bloc<RoleEvent, RoleState> {
  final RoleRepository _roleRepository;
  
  RoleBloc(this._roleRepository) : super(const RoleState.initial()) {
    on<LoadUserRoles>(_onLoadUserRoles);
    on<SwitchRole>(_onSwitchRole);
  }
  
  Future<void> _onLoadUserRoles(
    LoadUserRoles event,
    Emitter<RoleState> emit,
  ) async {
    emit(const RoleState.loading());
    
    try {
      final roles = await _roleRepository.getUserRoles(event.userId);
      emit(RoleState.loaded(
        currentRole: roles.first,
        availableRoles: roles,
        roleData: {},
      ));
    } catch (e) {
      emit(RoleState.error(e.toString()));
    }
  }
}
```

### 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────────────┐
│                    ESTRO UNIFIED APP                            │
│                    (역할 기반 UI)                                │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AUTHENTICATION LAYER                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │   Login     │  │  Register   │  │ Role Select │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ROLE MANAGEMENT LAYER                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │Permission   │  │Role Switch  │  │UI Renderer  │              │
│  │Manager      │  │Manager      │  │Manager      │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ROLE-SPECIFIC UI LAYERS                      │
│                                                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │    USER     │  │ CONSTRUCTOR │  │   VENDOR    │            │
│  │             │  │             │  │             │            │
│  │ • 견적 계산기 │  │ • 견적 생성  │  │ • 제품 관리  │            │
│  │ • 프로젝트   │  │ • 프로젝트   │  │ • 가격 관리  │            │
│  │ • 업체 찾기  │  │ • 고객 관리  │  │ • 주문 처리  │            │
│  │ • 리뷰 작성  │  │ • 일정 관리  │  │ • 재고 관리  │            │
│  │ • 프로필     │  │ • 수익 분석  │  │ • 마케팅    │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
│                                                                 │
│  ┌─────────────┐  ┌─────────────┐                            │
│  │  SUPERUSER  │  │    ADMIN    │                            │
│  │             │  │             │                            │
│  │ • 전체 대시보드│  │ • 사용자 관리│                            │
│  │ • 고급 분석  │  │ • 시스템 설정│                            │
│  │ • 모니터링  │  │ • 결제 관리  │                            │
│  │ • 사용자 지원│  │ • 보안 관리  │                            │
│  │ • 데이터 관리│  │ • 통계 분석  │                            │
│  │ • 커스텀 설정│  │ • 감사 로그  │                            │
│  └─────────────┘  └─────────────┘                            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    SHARED FEATURES LAYER                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │ Estimation  │  │  Project    │  │   Chat      │            │
│  │   System    │  │ Management  │  │   System    │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │  Matching   │  │  Payment    │  │  Analytics  │            │
│  │   System    │  │   System    │  │   System    │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DATA LAYER                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │   Local     │  │   Remote    │  │   Cache     │            │
│  │  Storage    │  │    API      │  │  Manager    │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
```

### 역할별 데이터 흐름

```
User Request → Authentication → Role Check → Permission Validation → UI Rendering
     │              │              │              │                    │
     ▼              ▼              ▼              ▼                    ▼
┌─────────┐  ┌─────────────┐  ┌──────────┐  ┌─────────────┐  ┌─────────────┐
│  User   │  │   JWT       │  │  Role    │  │ Permission  │  │  Role-      │
│ Profile │  │  Token      │  │ Manager  │  │  Manager    │  │  Specific   │
│         │  │             │  │          │  │             │  │     UI      │
└─────────┘  └─────────────┘  └──────────┘  └─────────────┘  └─────────────┘
```

#### .NET Backend
```
src/
├── Estro.API/                     # Web API project
│   ├── Controllers/
│   ├── Middleware/
│   └── Program.cs
├── Estro.Application/             # Application layer
│   ├── Services/
│   ├── DTOs/
│   └── Interfaces/
├── Estro.Domain/                  # Domain layer
│   ├── Entities/
│   ├── Interfaces/
│   └── ValueObjects/
├── Estro.Infrastructure/          # Infrastructure layer
│   ├── Data/
│   ├── Repositories/
│   ├── Services/
│   └── Azure/                     # Azure 서비스 연동
│       ├── BlobStorage/
│       ├── KeyVault/
│       └── Redis/
└── Estro.Shared/                  # Shared utilities
    ├── Constants/
    └── Extensions/
```

## 🎨 디자인 시스템

### Figma 워크플로우
1. **Wireframe** → **High-fidelity Design** → **Component Library**
2. **Design Tokens** 정의 (색상, 타이포그래피, 스페이싱)
3. **Figma to Flutter** 플러그인으로 코드 생성
4. **Clean Architecture** 적용 및 커스터마이징
5. **테스트 및 반복**

### 디자인 토큰
```dart
// Figma Design Tokens → Flutter Theme
class AppTheme {
  // Primary Colors
  static const Color primary50 = Color(0xFFE3F2FD);
  static const Color primary500 = Color(0xFF2196F3);
  static const Color primary900 = Color(0xFF0D47A1);
  
  // Typography
  static const TextStyle headline1 = TextStyle(
    fontSize: 32,
    fontWeight: FontWeight.bold,
  );
  
  // Spacing
  static const double spacing8 = 8.0;
  static const double spacing16 = 16.0;
  static const double spacing24 = 24.0;
}
```

### 컴포넌트 매핑

## �� 개발 로드맵

### Phase 1 (MVP - 1-3개월) - 통합 앱 기반
- [ ] Figma 디자인 시스템 구축 (역할별 UI 컴포넌트)
- [ ] 역할 기반 아키텍처 구현 (User/Constructor/Vendor/Admin)
- [ ] 통합 인증 시스템 (역할 선택 포함)
- [ ] User 역할: 간단 공사 견적 계산기
- [ ] 기본 견적서 생성 및 PDF 출력
- [ ] 역할별 네비게이션 및 UI 구조
- [ ] Azure Blob Storage 연동 (이미지 업로드)

### Phase 2 (확장 - 4-6개월) - 역할별 기능 확장
- [ ] Constructor 역할: 견적 생성/관리 시스템
- [ ] 고객-업체 매칭 시스템 (User ↔ Constructor)
- [ ] 실시간 견적 요청/응답
- [ ] 기본 프로젝트 관리 (역할별 접근 제어)
- [ ] Vendor 역할: 제품 카탈로그 관리
- [ ] Azure Cognitive Services 연동 (이미지 분석)
- [ ] 역할 전환 시스템 구현

### Phase 3 (고도화 - 7-12개월) - 고급 기능 및 관리
- [ ] SuperUser 역할: 고급 분석 및 모니터링
- [ ] Admin 역할: 사용자 및 시스템 관리
- [ ] 팀 협업 기능 (역할별 권한 적용)
- [ ] AI 기반 견적 최적화 (Azure OpenAI)
- [ ] 고급 분석 리포트 (역할별 맞춤)
- [ ] 다중 역할 지원 (한 사용자가 여러 역할 보유)
- [ ] AR 현장 측량 (실험적)

### Phase 4 (확장 - 13-18개월) - 플랫폼 고도화
- [ ] 역할별 맞춤 대시보드
- [ ] 고급 권한 관리 시스템
- [ ] 워크플로우 자동화
- [ ] API 마켓플레이스 (Vendor 연동)
- [ ] 모바일/태블릿 최적화
- [ ] 다국어 지원

## 📊 성능 목표

| 메트릭 | 목표 값 | 비고 |
|--------|---------|------|
| 견적 계산 속도 | < 2초 | 로컬 DB 활용 시 |
| 앱 실행 시간 | ≤ 3초 | Cold start |
| 화면 전환 | ≤ 0.5초 | 부드러운 애니메이션 |
| 앱 용량 | 50-80MB | 고객용 기준 |
| API 응답 시간 | < 500ms | 95th percentile |
| 이미지 업로드 | < 3초 | Azure Blob Storage |

## 🏗 개발 환경 설정

### Frontend (Flutter)
```bash
# 사전 요구사항
- Flutter SDK 3.16.0+
- Dart 3.2.0+
- Android Studio / VS Code
- Xcode (iOS 개발 시)

# 설치 및 실행
cd frontend
flutter pub get
flutter packages pub run build_runner build
flutter run -d chrome --web-port 5173
```


### Backend (.NET)
```bash
# 사전 요구사항
- .NET 8.0 SDK
- Visual Studio 2022 / VS Code
- SQL Server (LocalDB 또는 SQL Server)

# User Secrets 설정 (필수)
cd backend/src/Estro.API
dotnet user-secrets set "OpenAI:ApiKey" "your-openai-api-key"
dotnet user-secrets set "Jwt:Key" "your-jwt-secret-key"
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "your-connection-string"
# 자세한 설정 방법은 backend/USER_SECRETS_SETUP.md 참조

# 설치 및 실행
cd backend
dotnet restore
dotnet ef database update --project src/Estro.Infrastructure --startup-project src/Estro.API
dotnet run --project src/Estro.API
```

### Azure 리소스 설정
```bash
# Azure CLI 로그인
az login

# 리소스 그룹 생성
az group create --name estro-rg --location eastus

# Azure SQL Database 생성
az sql server create --name estro-sql-server --resource-group estro-rg --location eastus --admin-user estro-admin --admin-password YourPassword123!

# Azure Storage Account 생성
az storage account create --name estrostorage --resource-group estro-rg --location eastus --sku Standard_LRS

# Azure Redis Cache 생성
az redis create --name estro-redis --resource-group estro-rg --location eastus --sku Basic --vm-size c0
```

### 폴더 구조

#### Flutter (Clean Architecture + Role-based UI)
```
frontend/
├── lib/
│   ├── main.dart                  # Entry point
│   ├── core/                      # Shared/common code
│   │   ├── constants/             # App constants
│   │   ├── di/                    # Dependency injection
│   │   ├── error/                 # Error handling
│   │   ├── models/                # Common models
│   │   ├── network/               # Network utilities
│   │   ├── routes/                # Routing configuration
│   │   ├── storage/               # Local storage
│   │   └── theme/                 # Theme and design system
│   ├── features/                  # Feature-based modules
│   │   └── authentication/        # Authentication feature
│   │       ├── data/              # Data layer
│   │       ├── domain/            # Domain layer
│   │       └── presentation/      # Presentation layer
│   ├── roles/                     # Role-specific UI
│   │   ├── user/                  # User role
│   │   ├── constructor/           # Constructor role
│   │   ├── vendor/                # Vendor role
│   │   ├── superuser/             # SuperUser role
│   │   └── admin/                 # Admin role
│   └── shared/                    # Shared components
│       └── presentation/          # Common UI components
├── pubspec.yaml                   # Dependencies
└── README.md                      # Frontend documentation
```

#### .NET Backend (Clean Architecture)
```
backend/
├── src/
│   ├── Estro.API/                 # Web API project
│   │   ├── Controllers/           # API controllers
│   │   ├── Middleware/            # Custom middleware
│   │   ├── Extensions/            # Service extensions
│   │   └── Program.cs             # Application entry point
│   ├── Estro.Application/         # Application layer
│   │   ├── DTOs/                  # Data transfer objects
│   │   ├── Services/              # Application services
│   │   ├── Mappings/              # AutoMapper profiles
│   │   └── Extensions/            # Service extensions
│   ├── Estro.Domain/              # Domain layer
│   │   ├── Entities/              # Domain entities
│   │   ├── Enums/                 # Enumerations
│   │   └── Interfaces/            # Domain interfaces
│   ├── Estro.Infrastructure/      # Infrastructure layer
│   │   ├── Data/                  # Database context
│   │   └── Extensions/            # Infrastructure extensions
│   └── Estro.Shared/              # Shared utilities
│       └── Exceptions/            # Custom exceptions
├── tests/                         # Test projects
│   ├── Estro.UnitTests/           # Unit tests
│   └── Estro.IntegrationTests/    # Integration tests
├── Estro.sln                      # Solution file
└── README.md                      # Backend documentation
```

## 💰 수익 모델

### 구독 기반 (Primary)
- **Basic**: 무료 (제한된 견적 생성)
- **Pro**: $9.99/월 (무제한 견적, PDF 다운로드)
- **Enterprise**: $29.99/월 (팀 협업, 고급 분석)

### 거래 수수료 (Secondary)
- 프로젝트 성사 시 5-10% 커미션

### 벤더 광고 (Future)
- 월 $100-200 자재업체 프로모션

## 🎯 마일스톤

### Q4 2024 (MVP - 진행중)
- [x] 프로젝트 초기 설정
- [x] **완전한 인증 시스템** - Backend API + Frontend UI 완성
- [x] **Clean Architecture 구조** - Backend (.NET) + Frontend (Flutter)
- [x] **데이터베이스 설계** - User, UserProfile, RefreshToken, PasswordResetToken 엔티티
- [x] **5가지 역할 시스템** - User, Constructor, Vendor, SuperUser, Admin
- [x] **JWT 인증 시스템** - 토큰 생성/검증/갱신 로직 완성
- [x] **회원가입 UI 완성** - 역할 선택 포함
- [x] **토큰 관리 시스템** - 자동 갱신 및 보안 저장
- [x] **폼 유효성 검증** - 실시간 검증 및 에러 처리
- [x] **API 연동 준비** - Frontend-Backend 통신 구조 완성
- [x] **비밀번호 재설정 기능** - 이메일 인증을 통한 비밀번호 재설정
- [x] **Azure Email Service** - Azure Communication Services 통합
- [x] **Azure SMS Service** - Azure Communication Services SMS 통합
- [x] **전화번호 인증 시스템** - SMS 코드 기반 전화번호 검증
  - ✅ Backend: PhoneVerificationService, AzureSmsService 구현
  - ✅ Frontend: Phone auth pages, SMS 코드 검증 UI
  - ✅ PhoneVerificationCode 엔티티 및 데이터베이스 마이그레이션
- [x] **Google OAuth 인증** - 소셜 로그인 시스템
  - ✅ Backend: GoogleAuthService, JWT 통합
  - ✅ Frontend: Google 로그인 버튼 및 인증 플로우
  - ✅ 계정 연결 기능 (Account Linking)
- [x] **소셜 계정 연결** - Multi-provider authentication
  - ✅ AuthProvider enum (Email, Phone, Google)
  - ✅ User 엔티티 확장 (PhoneNumber, GoogleId, AuthProvider)
  - ✅ AccountLinkingService 구현
- [x] **API 연동 테스트** - Frontend-Backend 통신 검증
- [x] **OpenAI API 연동** - AI 기반 채팅 시스템 구현
  - ✅ Phase 1: 기본 챗봇 연결 및 시스템 프롬프트 (완료)
  - ✅ Backend: OpenAI Service, ChatController 구현
  - ✅ Frontend: Clean Architecture로 Chat 기능 구현
  - ✅ User Secrets로 API 키 보안 관리
  - 🔄 Phase 2: 자재 DB 구축 및 Function calling (예정)
  - 🔄 Phase 3: 이미지 분석 및 과거 견적 학습 (예정)
  - 비용: 메시지당 약 $0.01~0.03 (GPT-4o-mini 기준)
- [ ] **Azure 배포** - Backend 클라우드 배포
- [ ] Figma 디자인 시스템 완성
- [ ] 고객용 견적 계산기 개발

### Q1 2026 (확장)
- [ ] 시공업체 기능 추가
- [ ] 매칭 시스템 구현
- [ ] 결제 시스템 연동
- [ ] Azure Blob Storage 이미지 업로드
- [ ] 퍼블릭 런칭

### Q2 2026 (고도화)
- [ ] 벤더 플랫폼 추가
- [ ] AI 기능 도입 (Azure OpenAI)
- [ ] 다국어 지원
- [ ] 시장 확장

## 🔒 보안 및 규정

### 보안 요구사항
- HTTPS 통신 필수
- 사용자 데이터 암호화
- 안전한 결제 처리
- 개인정보보호법 준수
- JWT 토큰 기반 인증
- **개발 환경**: .NET User Secrets로 민감한 정보 관리
- **프로덕션 환경**: Azure Key Vault를 통한 시크릿 관리
- OpenAI API 키, JWT Secret Key 등 민감 정보는 Git에 절대 포함하지 않음
- 자세한 설정: [User Secrets 설정 가이드](backend/USER_SECRETS_SETUP.md)

### 데이터 관리
- 자동 백업 및 동기화
- GDPR/CCPA 준수
- 감사 로그 관리
- Entity Framework Core 마이그레이션
- Azure SQL Database 백업 정책

## 👥 팀

- **기획/디자인**: JED (Figma 디자인 시스템 담당)
- **Flutter 개발**: Namgi
- **.NET Backend**: Namgi
- **Azure DevOps**: Namgi
- **QA**: Namgi

## 📞 문의

- **이메일**: contact@estro-app.com
- **슬랙**: TBD
- **이슈 트래킹**: GitHub Issues

## 📄 라이선스

MIT License - 자세한 내용은 [LICENSE](LICENSE) 파일 참조

## 🎯 통합 앱 아키텍처의 장점

### 1. **개발 효율성**
- 단일 코드베이스로 모든 역할 지원
- 공통 기능 재사용으로 개발 시간 단축
- 일관된 UI/UX 경험 제공

### 2. **사용자 경험**
- 하나의 앱으로 모든 기능 접근 가능
- 역할 전환을 통한 유연한 사용
- 통합된 데이터 및 상태 관리

### 3. **유지보수성**
- 중앙집중식 코드 관리
- 일관된 업데이트 및 배포
- 통합된 테스트 및 품질 관리

### 4. **확장성**
- 새로운 역할 추가 용이
- 기능별 모듈화로 점진적 확장
- 마이크로서비스 아키텍처와 호환

### 5. **비용 효율성**
- 단일 앱 개발 및 배포 비용
- 통합된 인프라 관리
- 효율적인 리소스 활용

## 🔄 역할 전환 시나리오

### 일반적인 사용자 여정
1. **User** → 견적 계산 및 프로젝트 등록
2. **Constructor** → 견적 제안 및 프로젝트 수행
3. **Vendor** → 자재 공급 및 가격 관리
4. **SuperUser** → 전체 시스템 모니터링
5. **Admin** → 플랫폼 관리 및 운영

### 다중 역할 사용자
- 한 사용자가 여러 역할을 동시에 보유 가능
- 역할별 권한에 따른 기능 접근
- 컨텍스트에 따른 역할 전환

---

## 📊 현재 개발 진행률

### Backend (.NET) - 95% 완성
- ✅ Clean Architecture 구조 (Domain, Infrastructure, API 레이어)
- ✅ 완전한 인증 API (Login/Register/Refresh/Logout/ForgotPassword/ResetPassword)
- ✅ 전화번호 인증 (SMS Code Verification)
- ✅ Google OAuth 인증 (Social Login)
- ✅ 소셜 계정 연결 (Account Linking)
- ✅ Multi-provider Authentication (Email, Phone, Google)
- ✅ 데이터베이스 설계 및 엔티티 (User, UserProfile, RefreshToken, PasswordResetToken, PhoneVerificationCode, ChatSession, ChatMessage)
- ✅ 5가지 역할 시스템 구현 (User, Constructor, Vendor, SuperUser, Admin)
- ✅ JWT 인증 시스템 완성
- ✅ Refresh Token 관리 시스템
- ✅ 비밀번호 재설정 시스템 (토큰 기반, 24시간 유효)
- ✅ Azure Communication Services 이메일 통합
- ✅ Azure Communication Services SMS 통합
- ✅ OpenAI API 통합 (GPT-4o-mini)
- ✅ 채팅 시스템 (세션 관리, 메시지 저장)
- ✅ 데이터베이스 마이그레이션 완료
- ✅ 예외 처리 미들웨어
- ✅ Swagger API 문서화

### Frontend (Flutter) - 88% 완성
- ✅ Clean Architecture 구조 (Feature-first)
- ✅ 완전한 로그인 UI
- ✅ 완전한 회원가입 UI (역할 선택 포함)
- ✅ 비밀번호 재설정 UI (Forgot/Reset Password)
- ✅ 전화번호 인증 UI (SMS 코드 발송/검증)
- ✅ Google OAuth 로그인 통합
- ✅ 소셜 계정 연결 플로우
- ✅ 채팅 UI 및 상태 관리
- ✅ 채팅 세션 관리 (생성, 조회, 수정, 삭제)
- ✅ 프로젝트 컨텍스트 설문 UI
- ✅ flutter_bloc 상태 관리 시스템
- ✅ 완전한 네트워크 레이어 (Dio + JWT 인터셉터)
- ✅ JWT 토큰 관리 시스템 (자동 갱신)
- ✅ 폼 유효성 검증
- ✅ 에러 처리 시스템 (Dartz Either)
- ✅ 의존성 주입 (GetIt + Injectable)

### 전체 프로젝트 - 92% 완성
- ✅ 완전한 인증 시스템 (Login/Register/Refresh/Logout)
- ✅ 비밀번호 재설정 시스템 (Email + Token)
- ✅ 전화번호 인증 시스템 (SMS Code Verification)
- ✅ Google OAuth 인증 (Social Login)
- ✅ 소셜 계정 연결 (Account Linking)
- ✅ Multi-provider Authentication (Email, Phone, Google)
- ✅ OpenAI 기반 채팅 시스템 (GPT-4o-mini)
- ✅ 채팅 세션 관리 (CRUD)
- ✅ 데이터베이스 설계 및 마이그레이션
- ✅ 역할 기반 아키텍처 (5가지 역할)
- ✅ JWT 토큰 시스템 완성
- ✅ Azure Email Service 통합
- ✅ Azure SMS Service 통합

**Version**: 0.5.0  
**Last Updated**: 2025-01-27  
**Status**: Ready for Production Testing 🧪

> 💡 **Next Steps**: 테스트 작성 → 성능 최적화 → Azure 배포 → 역할별 대시보드 구현

## 🚨 개선이 필요한 부분

### Backend 개선 사항
1. **테스트 커버리지 향상** (우선순위: HIGH)
   - 현재 상태: 테스트 프로젝트만 생성, 실제 테스트 코드 없음
   - 목표: 테스트 커버리지 80% 이상
   - 단위 테스트 (Controllers, Services, Repositories)
   - 통합 테스트 (인증 플로우, 채팅 플로우)

2. **에러 처리 강화** (우선순위: HIGH)
   - 더 구체적인 에러 메시지
   - 에러 로깅 강화 (Serilog)
   - 사용자 친화적 에러 응답

3. **입력 검증 강화** (우선순위: MEDIUM)
   - FluentValidation 패키지 추가
   - 요청 모델별 Validation Rule 작성

4. **성능 최적화** (우선순위: MEDIUM)
   - 데이터베이스 쿼리 최적화
   - Redis 캐싱 구현
   - API 응답 시간 최적화

5. **보안 강화** (우선순위: HIGH)
   - Rate Limiting 구현
   - CORS 정책 세분화
   - 입력 검증 강화

### Frontend 개선 사항
1. **테스트 작성** (우선순위: HIGH)
   - Widget 테스트
   - Bloc 테스트
   - Integration 테스트
   - 목표: 테스트 커버리지 70% 이상

2. **오프라인 지원** (우선순위: MEDIUM)
   - 로컬 저장소 활용 (Hive)
   - 오프라인 모드 구현
   - 데이터 동기화 전략

3. **성능 최적화** (우선순위: MEDIUM)
   - 이미지 캐싱 (cached_network_image)
   - 리스트 렌더링 최적화
   - 네트워크 요청 최적화

4. **에러 처리 개선** (우선순위: MEDIUM)
   - 더 구체적인 에러 메시지
   - 에러 복구 메커니즘
   - 에러 로깅 (Firebase Crashlytics)

5. **UI/UX 개선** (우선순위: MEDIUM)
   - 로딩 애니메이션 개선 (Lottie)
   - 다크 모드 지원
   - 전환 애니메이션 추가

### 공통 개선 사항
1. **CI/CD 파이프라인**
   - GitHub Actions 워크플로우
   - 자동화된 테스트 실행
   - 자동 배포 파이프라인

2. **모니터링 및 로깅**
   - Application Insights 통합
   - 에러 추적 (Sentry)
   - 성능 모니터링

3. **보안 감사**
   - 의존성 취약점 스캔
   - 보안 베스트 프랙티스 적용
   - OWASP 체크리스트 확인
