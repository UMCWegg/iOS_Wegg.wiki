## 기본 구조
`APIManager`는 Moya를 기반으로 API 요청을 관리합니다.

## 사용 예제
### 1. Body 파라미터에 알맞게 구조체 정의
```swift
struct ScheduleSearchRequest: Encodable {
    ...
}

struct ScheduleSearchResponse: Decodable {
    ...
}
```

### 2. `APIConstants`에 URL 추가
```swift
struct APIConstants {
    static let baseURL = "{YOUR_URL}"
    
    struct Map {
        static let schedulePlaceSearchURL = "/maps/plans/search"
    }
}
```

### 3.`TargetType` 정의
#### Services/API/Targets 아래에 각자 필요한 `TargetType` 정의
```swift
enum ScheduleTargetType {
    case emailSignup(user: User)
}

extension ScheduleTargetType: TargetType {
    var baseURL: URL {
        guard let url = URL(string: APIConstants.baseURL) else {
            fatalError("Invalid base URL")
        }
        return url
    }
    
    ...
}
```

### 4. API 요청
```swift
extension APIManager {
    func searchPlace(
        request: ScheduleSearchRequest,
        completion: @escaping (Result<ScheduleSearchResponse, APIError>) -> Void
    ) {
        self.request(
            target: ScheduleTargetType.searchPlace(request: request),
            completion: completion
        )
    }
}

// APIManager 사용 예시
let apiManager = APIManager()
// 특정 쿠키를 직접 저장
apiManager.setCookie(
    value: "{Cookie}"
)
// 저장된 쿠키 확인
let searchRequest = ScheduleSearchRequest(
    keyword: "스타벅스",
    latitude: "37.60635",
    longitude: "127.04425"
)

apiManager.searchPlace(request: searchRequest) { result in
    switch result {
    case .success(let response):
        print("✅ 장소 검색 성공: \(response.result.placeList)")
    case .failure(let error):
        print("❌ 장소 검색 실패: \(error)")
    }
}
```



