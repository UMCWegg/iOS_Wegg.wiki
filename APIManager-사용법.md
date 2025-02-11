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

// APIManager 사용 예시
let apiManager = APIManager()

// 특정 쿠키를 직접 저장(임시 사용)
// 베텔이 로그인 구현 다하면 자동 저장되므로 이후 필요x
apiManager.setCookie(
    value: "{Cookie}"
)

let request = HotplacesRequest(
    minX: 37.00
    ...
)

Task {
    do {
        let response: HotPlacesResponse = try await apiManager.request(target: HotPlacesAPI.getHotPlaces(request: request))
                print("✅ 성공: \(response.result.hotPlaceList)")
    } catch {
        print("❌ 실패: \(error)")
    }
}
```



