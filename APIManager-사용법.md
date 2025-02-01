# APIManager 사용법

## 기본 구조
`APIManager`는 Moya를 기반으로 API 요청을 관리합니다.

## 사용 예제
### 1. Body 파라미터에 알맞게 구조체 정의
```swift
struct User: Codable {
    let email: String
    let password: String
    let marketingAgree: Bool
    let accountId: String
    let name: String
    let job: String
    let reason: String
    let phone: String
    let alarm: Bool
    let contact: [Contact]
    
    struct Contact: Codable {
        let contactName: String
        let phone: String
    }
}

struct SignupResponse: Codable {
    let isSuccess: Bool
    let code: String
    let message: String
    let result: SignupResult
    
    struct SignupResult: Codable {
        let userId: Int
        let createdAt: String
        let existingUsers: [Int]
    }
}
```

### 2. `APIConstants`에 URL 추가
```swift
struct APIConstants {
    static let baseURL = "http://3.38.86.106:8080"
    
    struct User {
        static let signup = "/users/signup"
    }
}
```

### 3.`TargetType` 정의
#### Services/API/Targets 아래에 각자 필요한 `TargetType` 정의
```swift
enum UserTargetType {
    case emailSignup(user: User)
}

extension UserTargetType: TargetType {
    var baseURL: URL {
        guard let url = URL(string: APIConstants.baseURL) else {
            fatalError("Invalid base URL")
        }
        return url
    }
    
    var path: String {
        switch self {
        case .emailSignup:
            return APIConstants.User.signup
        }
    }
    
    var method: Moya.Method {
        switch self {
        case .emailSignup:
            return .post
        }
    }
    
    var task: Moya.Task {
        switch self {
        case .emailSignup(let user):
            return .requestJSONEncodable(user)
        }
    }
    
    var headers: [String: String]? {
        return ["Content-Type": "application/json"]
    }
}
```

### 4. API 요청
```swift
let apiManager: APIManagerProtocol = APIManager()
    
// 회원가입 요청 예제
let user = User(
    email: "test@example.com",
    password: "password123",
    marketingAgree: true,
    accountId: "user123",
    name: "weggy",
    job: "EMPLOYEE",
    reason: "To join the platform",
    phone: "9876543210",
    alarm: true,
    contact: [
        .init(contactName: "weggy friend", phone: "1234567890")
    ]
)
    
apiManager.request(
    target: UserTargetType.emailSignup(user: user)
) { (result: Result<SignupResponse, APIError>) in
    switch result {
    case .success(let response):
        print("Signup Success:", response)
    case .failure(let error):
        print("Signup Failed:", error)
    }
}
```



