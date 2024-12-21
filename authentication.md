### 📊 **Backend Authentication Workflow (Mermaid 시퀀스 다이어그램)**

```mermaid
sequenceDiagram
    participant FlutterClient as Flutter Client
    participant BackendAPI as Backend API Server
    participant Firebase as Firebase Authentication
    participant Database as Database

    FlutterClient ->> BackendAPI: 1. Send idToken in Authorization Header
    BackendAPI ->> Firebase: 2. Validate idToken via Firebase Admin SDK
    Firebase -->> BackendAPI: 3. Return Decoded Token (uid, email, etc.)
    BackendAPI ->> Database: 4. Query User Data using uid
    Database -->> BackendAPI: 5. Return User Data
    BackendAPI -->> FlutterClient: 6. Return User Info in JSON
```

---

## ✅ **설명**

1. **Flutter Client → Backend API**  
   - `idToken`을 `Authorization` 헤더에 포함하여 요청을 보냅니다.

2. **Backend API → Firebase**  
   - Firebase Admin SDK를 사용하여 `idToken`을 검증합니다.

3. **Firebase → Backend API**  
   - `uid`, `email`, `name`, `picture` 등의 사용자 정보를 반환합니다.

4. **Backend API → Database**  
   - `uid`를 사용하여 데이터베이스에서 사용자 정보를 조회합니다.

5. **Database → Backend API**  
   - 사용자 정보를 반환합니다.

6. **Backend API → Flutter Client**  
   - 사용자 정보를 JSON 형식으로 반환합니다.

---

### 🚀 **핵심 포인트**
- **Stateless 인증:** 각 요청은 독립적으로 `idToken`을 검증합니다.  
- **보안:** Firebase Admin SDK를 통해 토큰의 유효성을 보장합니다.  
- **데이터 조회:** `uid`를 기준으로 데이터베이스에서 사용자 정보를 안전하게 조회합니다.