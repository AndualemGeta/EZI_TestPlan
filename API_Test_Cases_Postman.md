# EZI Bus API Test Cases with Postman Collection

## Document Information
- **Project**: EZI Bus Booking and Management System
- **Application Type**: REST API (ASP.NET Core)
- **Test Plan Version**: 1.0
- **Date**: 2024
- **Testing Tool**: Postman

---

## Table of Contents
1. [Test Scope](#test-scope)
2. [Test Environment](#test-environment)
3. [Postman Collection Setup](#postman-collection-setup)
4. [Authentication Test Cases](#authentication-test-cases)
5. [Booking & Reservation Test Cases](#booking--reservation-test-cases)
6. [Schedule Test Cases](#schedule-test-cases)
7. [Transaction Test Cases](#transaction-test-cases)
8. [Bus Management Test Cases](#bus-management-test-cases)
9. [User Management Test Cases](#user-management-test-cases)
10. [Lookup & Reference Data Test Cases](#lookup--reference-data-test-cases)
11. [Dashboard & Reports Test Cases](#dashboard--reports-test-cases)
12. [Payment Integration Test Cases](#payment-integration-test-cases)
13. [Public API Test Cases](#public-api-test-cases)
14. [Security Test Cases](#security-test-cases)
15. [Performance Test Cases](#performance-test-cases)
16. [Postman Collection Structure](#postman-collection-structure)

---

## Test Scope

### In Scope
- Authentication endpoints
- Booking and reservation endpoints
- Schedule management endpoints
- Transaction endpoints
- Bus management endpoints
- User management endpoints
- Lookup and reference data endpoints
- Dashboard and reporting endpoints
- Payment integration endpoints
- Public API endpoints
- Security testing
- Performance testing

### Out of Scope
- Database testing
- Infrastructure testing
- Third-party service testing (TeleBirr, M-Pesa internal systems)

---

## Test Environment

### Base URL
- **Development**: `https://dev-api.ezibus.com/api`
- **Staging**: `https://staging-api.ezibus.com/api`
- **Production**: `https://api.ezibus.com/api`

### Authentication
- **Type**: JWT Bearer Token
- **Basic Auth**: For public endpoints (if applicable)

### Test Data Requirements
- Valid user credentials (Agent, Operator, Administrator)
- Test operator IDs
- Test schedule IDs
- Test transaction IDs
- Test bus IDs
- Test location IDs

---

## Postman Collection Setup

### Environment Variables
Create Postman environment with the following variables:

```json
{
  "baseUrl": "https://dev-api.ezibus.com/api",
  "token": "",
  "operatorId": "",
  "scheduleId": "",
  "transactionId": "",
  "busId": "",
  "agentId": "",
  "userId": "",
  "departureLocId": "",
  "arrivalLocId": "",
  "username": "testagent@example.com",
  "password": "Test@1234"
}
```

### Pre-request Scripts
- Set authentication token automatically
- Set common headers
- Generate test data

### Test Scripts
- Validate response status codes
- Validate response schemas
- Extract and store variables for subsequent requests

---

## Authentication Test Cases

### TC-API-AUTH-001: Login - Valid Credentials
**Priority**: High  
**Type**: Functional  
**Method**: POST  
**Endpoint**: `/api/authentication/authenticate`

**Request Body**:
```json
{
  "userName": "{{username}}",
  "password": "{{password}}"
}
```

**Expected Response**: 200 OK
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "...",
  "user": {
    "id": "...",
    "userName": "...",
    "email": "...",
    "roles": ["agent"]
  }
}
```

**Postman Test Script**:
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response has token", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.token).to.exist;
    pm.environment.set("token", jsonData.token);
});

pm.test("Response has user data", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.user).to.exist;
});
```

---

### TC-API-AUTH-002: Login - Invalid Credentials
**Priority**: High  
**Type**: Functional  
**Method**: POST  
**Endpoint**: `/api/authentication/authenticate`

**Request Body**:
```json
{
  "userName": "invalid@example.com",
  "password": "WrongPassword"
}
```

**Expected Response**: 401 Unauthorized

**Postman Test Script**:
```javascript
pm.test("Status code is 401", function () {
    pm.response.to.have.status(401);
});
```

---

### TC-API-AUTH-003: Login - Empty Fields
**Priority**: High  
**Type**: Functional  
**Method**: POST  
**Endpoint**: `/api/authentication/authenticate`

**Request Body**:
```json
{
  "userName": "",
  "password": ""
}
```

**Expected Response**: 400 Bad Request

**Postman Test Script**:
```javascript
pm.test("Status code is 400", function () {
    pm.response.to.have.status(400);
});
```

---

### TC-API-AUTH-004: Register User - Agent
**Priority**: High  
**Type**: Functional  
**Method**: POST  
**Endpoint**: `/api/authentication/register`

**Headers**:
```
Authorization: Bearer {{token}}
```

**Request Body**:
```json
{
  "userName": "newagent@example.com",
  "email": "newagent@example.com",
  "password": "Test@1234",
  "phoneNumber": "+251911234567",
  "roles": ["agent"],
  "agent": {
    "stationId": "...",
    "operatorId": "...",
    "currentBalance": 0
  }
}
```

**Expected Response**: 201 Created

**Postman Test Script**:
```javascript
pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});
```

---

### TC-API-AUTH-005: Register Staff
**Priority**: Medium  
**Type**: Functional  
**Method**: POST  
**Endpoint**: `/api/authentication/registerStaff`

**Headers**:
```
Authorization: Bearer {{token}}
```

**Request Body**:
```json
{
  "userName": "staff@example.com",
  "email": "staff@example.com",
  "password": "Test@1234",
  "phoneNumber": "+251911234568",
  "roles": ["staff"],
  "staff": {
    "operatorId": "...",
    "department": "..."
  }
}
```

**Expected Response**: 201 Created

---

### TC-API-AUTH-006: Reset Password
**Priority**: Medium  
**Type**: Functional  
**Method**: PUT  
**Endpoint**: `/api/authentication/resetPassword/{{userId}}`

**Headers**:
```
Authorization: Bearer {{token}}
```

**Request Body**:
```json
{
  "password": "NewPassword@1234"
}
```

**Expected Response**: 200 OK

---

### TC-API-AUTH-007: Get All Roles
**Priority**: Low  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/authentication/roles`

**Expected Response**: 200 OK
```json
[
  {
    "id": "...",
    "name": "agent",
    "normalizedName": "AGENT"
  },
  {
    "id": "...",
    "name": "operator",
    "normalizedName": "OPERATOR"
  }
]
```

---

### TC-API-AUTH-008: Get Permissions
**Priority**: Low  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/authentication/permissions`

**Expected Response**: 200 OK
```json
[
  "Schedule.View",
  "Schedule.Create",
  "Booking.View",
  "Booking.Create"
]
```

---

## Booking & Reservation Test Cases

### TC-API-BOOK-001: Create Transaction/Reservation
**Priority**: High  
**Type**: Functional  
**Method**: POST  
**Endpoint**: `/api/transaction`

**Headers**:
```
Authorization: Bearer {{token}}
Content-Type: application/json
```

**Request Body**:
```json
{
  "scheduleId": "{{scheduleId}}",
  "bookedById": "{{agentId}}",
  "passengerName": "John Doe",
  "passengerPhone": "+251911234567",
  "passengerIdNumber": "1234567890",
  "seatNumber": "1A",
  "paymentTypeId": "...",
  "amount": 500.00
}
```

**Expected Response**: 201 Created
```json
{
  "transactionId": "...",
  "billCode": "ET-2024-001234",
  "status": "Reserved",
  "amount": 500.00
}
```

**Postman Test Script**:
```javascript
pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Response has transaction ID", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.transactionId).to.exist;
    pm.environment.set("transactionId", jsonData.transactionId);
});
```

---

### TC-API-BOOK-002: Create Reservation - Invalid Schedule
**Priority**: High  
**Type**: Functional  
**Method**: POST  
**Endpoint**: `/api/transaction`

**Request Body**:
```json
{
  "scheduleId": "00000000-0000-0000-0000-000000000000",
  "bookedById": "{{agentId}}",
  "passengerName": "John Doe",
  "passengerPhone": "+251911234567",
  "seatNumber": "1A",
  "amount": 500.00
}
```

**Expected Response**: 400 Bad Request or 404 Not Found

---

### TC-API-BOOK-003: Create Reservation - Seat Already Occupied
**Priority**: High  
**Type**: Functional  
**Method**: POST  
**Endpoint**: `/api/transaction`

**Request Body**: (Same seat as existing reservation)

**Expected Response**: 400 Bad Request
```json
{
  "error": "Seat is already occupied"
}
```

---

### TC-API-BOOK-004: Get Transaction by ID
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/transaction/{{transactionId}}`

**Headers**:
```
Authorization: Bearer {{token}}
```

**Expected Response**: 200 OK
```json
{
  "transactionId": "...",
  "billCode": "ET-2024-001234",
  "passengerName": "John Doe",
  "schedule": {
    "scheduleId": "...",
    "departureTime": "2024-01-15T08:00:00",
    "arrivalTime": "2024-01-15T12:00:00"
  },
  "amount": 500.00,
  "status": "Confirmed"
}
```

---

### TC-API-BOOK-005: Get Transactions by Schedule
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/transaction/schedule/{{scheduleId}}`

**Query Parameters**:
- `pageNumber`: 1
- `pageSize`: 10

**Expected Response**: 200 OK
```json
[
  {
    "transactionId": "...",
    "passengerName": "...",
    "seatNumber": "1A",
    "status": "Confirmed"
  }
]
```

---

### TC-API-BOOK-006: Get Transactions by Agent
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/transaction/search/agent/{{agentId}}`

**Query Parameters**:
- `pageNumber`: 1
- `pageSize`: 10
- `startDate`: 2024-01-01
- `endDate`: 2024-01-31

**Expected Response**: 200 OK

---

### TC-API-BOOK-007: Update Transaction Status
**Priority**: High  
**Type**: Functional  
**Method**: PUT  
**Endpoint**: `/api/transaction/{{transactionId}}/status`

**Request Body**:
```json
{
  "status": "Confirmed",
  "paymentReference": "PAY-123456"
}
```

**Expected Response**: 200 OK

---

### TC-API-BOOK-008: Cancel Transaction
**Priority**: High  
**Type**: Functional  
**Method**: DELETE  
**Endpoint**: `/api/transaction/{{transactionId}}`

**Expected Response**: 204 No Content

---

## Schedule Test Cases

### TC-API-SCHED-001: Get All Schedules
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/schedule`

**Query Parameters**:
- `pageNumber`: 1
- `pageSize`: 10
- `operatorId`: (optional)
- `isActive`: true

**Expected Response**: 200 OK
```json
[
  {
    "scheduleId": "...",
    "departureLocation": {
      "locationId": "...",
      "name": "Addis Ababa"
    },
    "arrivalLocation": {
      "locationId": "...",
      "name": "Hawassa"
    },
    "departureTime": "2024-01-15T08:00:00",
    "arrivalTime": "2024-01-15T12:00:00",
    "price": 500.00,
    "availableSeats": 30,
    "bus": {
      "busId": "...",
      "busNumber": "ET-1234",
      "capacity": 45
    }
  }
]
```

---

### TC-API-SCHED-002: Get Schedule by ID
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/schedule/scheduleById/{{scheduleId}}`

**Expected Response**: 200 OK

---

### TC-API-SCHED-003: Search Schedules by Route
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/schedule/search/{{departureLocId}}/{{arrivalLocId}}/{{date}}`

**Query Parameters**:
- `date`: 2024-01-15
- `pageNumber`: 1
- `pageSize`: 10

**Expected Response**: 200 OK

**Postman Test Script**:
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response is array", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an('array');
});

pm.test("Schedules have required fields", function () {
    var jsonData = pm.response.json();
    if (jsonData.length > 0) {
        pm.expect(jsonData[0]).to.have.property('scheduleId');
        pm.expect(jsonData[0]).to.have.property('departureTime');
        pm.expect(jsonData[0]).to.have.property('arrivalTime');
    }
});
```

---

### TC-API-SCHED-004: Search Schedules by Route and Agent
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/schedule/search/{{departureLocId}}/{{arrivalLocId}}/{{date}}/agent/{{agentId}}`

**Expected Response**: 200 OK

---

### TC-API-SCHED-005: Get Schedules by Operator
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/schedule/scheduleByOperator/{{operatorId}}`

**Query Parameters**:
- `pageNumber`: 1
- `pageSize`: 10
- `startDate`: 2024-01-01
- `endDate`: 2024-01-31

**Expected Response**: 200 OK

---

### TC-API-SCHED-006: Create Schedule
**Priority**: High  
**Type**: Functional  
**Method**: POST  
**Endpoint**: `/api/schedule`

**Request Body**:
```json
{
  "operatorId": "{{operatorId}}",
  "lineId": "...",
  "busId": "{{busId}}",
  "departureTime": "2024-01-15T08:00:00",
  "arrivalTime": "2024-01-15T12:00:00",
  "price": 500.00,
  "isActive": true
}
```

**Expected Response**: 201 Created

---

### TC-API-SCHED-007: Update Schedule
**Priority**: High  
**Type**: Functional  
**Method**: PUT  
**Endpoint**: `/api/schedule/{{scheduleId}}`

**Request Body**:
```json
{
  "departureTime": "2024-01-15T09:00:00",
  "arrivalTime": "2024-01-15T13:00:00",
  "price": 550.00
}
```

**Expected Response**: 200 OK

---

### TC-API-SCHED-008: Delete Schedule
**Priority**: Medium  
**Type**: Functional  
**Method**: DELETE  
**Endpoint**: `/api/schedule/{{scheduleId}}`

**Expected Response**: 204 No Content

---

## Transaction Test Cases

### TC-API-TRANS-001: Get All Transactions
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/transaction`

**Query Parameters**:
- `pageNumber`: 1
- `pageSize`: 10
- `startDate`: 2024-01-01
- `endDate`: 2024-01-31
- `status`: Confirmed

**Expected Response**: 200 OK

---

### TC-API-TRANS-002: Search Transactions by Operator
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/transaction/search/{{operatorId}}`

**Query Parameters**:
- `startDate`: 2024-01-01
- `endDate`: 2024-01-31
- `status`: Confirmed
- `agentId`: (optional)

**Expected Response**: 200 OK

---

### TC-API-TRANS-003: Filter Transactions by Operator
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/transaction/filter/{{operatorId}}`

**Query Parameters**:
- `pageNumber`: 1
- `pageSize`: 10
- `status`: Confirmed

**Expected Response**: 200 OK

---

### TC-API-TRANS-004: Get Transaction Statistics
**Priority**: Medium  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/transaction/statistics/{{operatorId}}`

**Query Parameters**:
- `startDate`: 2024-01-01
- `endDate`: 2024-01-31

**Expected Response**: 200 OK
```json
{
  "totalTransactions": 150,
  "totalRevenue": 75000.00,
  "confirmedCount": 140,
  "cancelledCount": 10
}
```

---

## Bus Management Test Cases

### TC-API-BUS-001: Get All Buses by Operator
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/operator/{{operatorId}}/bus`

**Expected Response**: 200 OK
```json
[
  {
    "busId": "...",
    "busNumber": "ET-1234",
    "capacity": 45,
    "busType": "Standard",
    "isActive": true
  }
]
```

---

### TC-API-BUS-002: Get Bus by ID
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/operator/{{operatorId}}/bus/{{busId}}`

**Expected Response**: 200 OK

---

### TC-API-BUS-003: Create Bus
**Priority**: High  
**Type**: Functional  
**Method**: POST  
**Endpoint**: `/api/operator/{{operatorId}}/bus`

**Request Body**:
```json
{
  "busNumber": "ET-5678",
  "capacity": 50,
  "busType": "Luxury",
  "isActive": true
}
```

**Expected Response**: 201 Created

**Postman Test Script**:
```javascript
pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Response has bus ID", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.busId).to.exist;
    pm.environment.set("busId", jsonData.busId);
});
```

---

### TC-API-BUS-004: Update Bus
**Priority**: High  
**Type**: Functional  
**Method**: PUT  
**Endpoint**: `/api/operator/{{operatorId}}/bus/{{busId}}`

**Request Body**:
```json
{
  "capacity": 55,
  "busType": "Super Luxury",
  "isActive": true
}
```

**Expected Response**: 200 OK

---

### TC-API-BUS-005: Delete Bus
**Priority**: Medium  
**Type**: Functional  
**Method**: DELETE  
**Endpoint**: `/api/operator/{{operatorId}}/bus/{{busId}}`

**Expected Response**: 204 No Content

---

## User Management Test Cases

### TC-API-USER-001: Get All Agents
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/user/agents`

**Expected Response**: 200 OK
```json
[
  {
    "id": "...",
    "userName": "agent@example.com",
    "email": "agent@example.com",
    "phoneNumber": "+251911234567",
    "agent": {
      "agentId": "...",
      "stationId": "...",
      "currentBalance": 1000.00
    }
  }
]
```

---

### TC-API-USER-002: Get Agent Current Balance
**Priority**: Medium  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/user/agent/currentBalance/{{agentId}}`

**Expected Response**: 200 OK
```json
1000.00
```

---

### TC-API-USER-003: Get All Operators
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/user/operators`

**Expected Response**: 200 OK

---

### TC-API-USER-004: Get User by ID
**Priority**: Medium  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/user/{{userId}}`

**Expected Response**: 200 OK

---

### TC-API-USER-005: Update User
**Priority**: Medium  
**Type**: Functional  
**Method**: PUT  
**Endpoint**: `/api/user/{{userId}}`

**Request Body**:
```json
{
  "email": "updated@example.com",
  "phoneNumber": "+251911234569"
}
```

**Expected Response**: 200 OK

---

## Lookup & Reference Data Test Cases

### TC-API-LOOKUP-001: Get All Lookups
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/lookup`

**Expected Response**: 200 OK
```json
{
  "roles": [...],
  "paymentType": [...],
  "transactionStatus": [...]
}
```

---

### TC-API-LOOKUP-002: Get All Operators
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/lookup/operators`

**Expected Response**: 200 OK
```json
{
  "operators": [
    {
      "operatorId": "...",
      "name": "Operator Name",
      "isActive": true
    }
  ]
}
```

---

### TC-API-LOOKUP-003: Get All Locations
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/public/locations`

**Expected Response**: 200 OK
```json
[
  {
    "locationId": "...",
    "name": "Addis Ababa",
    "region": "Addis Ababa"
  }
]
```

---

### TC-API-LOOKUP-004: Get All Lines
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/public/lines`

**Expected Response**: 200 OK

---

## Dashboard & Reports Test Cases

### TC-API-DASH-001: Get Dashboard Data
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/dashboard`

**Query Parameters**:
- `operatorId`: (optional)
- `startDate`: 2024-01-01
- `endDate`: 2024-01-31

**Expected Response**: 200 OK
```json
{
  "totalBookings": 150,
  "totalRevenue": 75000.00,
  "confirmedBookings": 140,
  "pendingBookings": 10,
  "todayBookings": 25,
  "todayRevenue": 12500.00
}
```

---

### TC-API-DASH-002: Get Sales Report
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/report/sales`

**Query Parameters**:
- `operatorId`: (optional)
- `startDate`: 2024-01-01
- `endDate`: 2024-01-31
- `agentId`: (optional)

**Expected Response**: 200 OK

---

### TC-API-DASH-003: Get Passenger Manifest
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/report/passengerManifest/{{scheduleId}}`

**Expected Response**: 200 OK
```json
[
  {
    "transactionId": "...",
    "passengerName": "John Doe",
    "passengerPhone": "+251911234567",
    "seatNumber": "1A",
    "status": "Confirmed"
  }
]
```

---

## Payment Integration Test Cases

### TC-API-PAY-001: Initiate TeleBirr Payment
**Priority**: High  
**Type**: Integration  
**Method**: POST  
**Endpoint**: `/api/teleBirr/initiate`

**Request Body**:
```json
{
  "transactionId": "{{transactionId}}",
  "phoneNumber": "+251911234567",
  "amount": 500.00
}
```

**Expected Response**: 200 OK
```json
{
  "paymentReference": "PAY-123456",
  "paymentUrl": "https://telebirr.com/pay/...",
  "status": "Pending"
}
```

---

### TC-API-PAY-002: TeleBirr Payment Callback
**Priority**: High  
**Type**: Integration  
**Method**: POST  
**Endpoint**: `/api/teleBirr/callback`

**Request Body**: (TeleBirr callback format)

**Expected Response**: 200 OK

---

### TC-API-PAY-003: Verify Payment Status
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/teleBirr/status/{{paymentReference}}`

**Expected Response**: 200 OK
```json
{
  "paymentReference": "PAY-123456",
  "status": "Completed",
  "amount": 500.00,
  "transactionDate": "2024-01-15T10:30:00"
}
```

---

## Public API Test Cases

### TC-API-PUBLIC-001: Get Public Lines
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/public/lines`

**Authentication**: Basic Auth (if required)

**Expected Response**: 200 OK

---

### TC-API-PUBLIC-002: Get Public Locations
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/public/locations`

**Expected Response**: 200 OK

---

### TC-API-PUBLIC-003: Search Public Schedules
**Priority**: High  
**Type**: Functional  
**Method**: GET  
**Endpoint**: `/api/public/schedules/search`

**Query Parameters**:
- `departureLocationId`: "..."
- `arrivalLocationId": "..."
- `date`: 2024-01-15

**Expected Response**: 200 OK

---

## Security Test Cases

### TC-API-SEC-001: Unauthorized Access
**Priority**: High  
**Type**: Security  
**Method**: GET  
**Endpoint**: `/api/transaction`

**Headers**: (No Authorization header)

**Expected Response**: 401 Unauthorized

**Postman Test Script**:
```javascript
pm.test("Status code is 401", function () {
    pm.response.to.have.status(401);
});
```

---

### TC-API-SEC-002: Invalid Token
**Priority**: High  
**Type**: Security  
**Method**: GET  
**Endpoint**: `/api/transaction`

**Headers**:
```
Authorization: Bearer invalid_token_here
```

**Expected Response**: 401 Unauthorized

---

### TC-API-SEC-003: Expired Token
**Priority**: High  
**Type**: Security  
**Method**: GET  
**Endpoint**: `/api/transaction`

**Headers**: (Use expired token)

**Expected Response**: 401 Unauthorized

---

### TC-API-SEC-004: SQL Injection Prevention
**Priority**: High  
**Type**: Security  
**Method**: GET  
**Endpoint**: `/api/schedule/search/{{departureLocId}}/{{arrivalLocId}}/{{date}}`

**Query Parameters**:
- `date`: `' OR '1'='1`

**Expected Response**: 400 Bad Request (input validation)

---

### TC-API-SEC-005: XSS Prevention
**Priority**: High  
**Type**: Security  
**Method**: POST  
**Endpoint**: `/api/transaction`

**Request Body**:
```json
{
  "passengerName": "<script>alert('XSS')</script>",
  ...
}
```

**Expected Response**: 400 Bad Request (input sanitization)

---

### TC-API-SEC-006: Rate Limiting
**Priority**: Medium  
**Type**: Security  
**Method**: POST  
**Endpoint**: `/api/authentication/authenticate`

**Action**: Send multiple rapid requests

**Expected Response**: 429 Too Many Requests (after limit)

---

## Performance Test Cases

### TC-API-PERF-001: Response Time - Search Schedules
**Priority**: Medium  
**Type**: Performance  
**Method**: GET  
**Endpoint**: `/api/schedule/search/{{departureLocId}}/{{arrivalLocId}}/{{date}}`

**Postman Test Script**:
```javascript
pm.test("Response time is less than 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

---

### TC-API-PERF-002: Response Time - Get Transactions
**Priority**: Medium  
**Type**: Performance  
**Method**: GET  
**Endpoint**: `/api/transaction`

**Postman Test Script**:
```javascript
pm.test("Response time is less than 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

---

### TC-API-PERF-003: Concurrent Requests
**Priority**: Low  
**Type**: Performance  
**Method**: Multiple GET requests to same endpoint

**Action**: Use Postman Collection Runner with multiple iterations

**Expected**: All requests complete successfully

---

## Postman Collection Structure

### Collection Organization

```
EZI Bus API Tests
├── 01. Authentication
│   ├── Login - Valid
│   ├── Login - Invalid
│   ├── Register User
│   └── Reset Password
├── 02. Booking & Reservations
│   ├── Create Transaction
│   ├── Get Transaction by ID
│   ├── Get Transactions by Schedule
│   └── Update Transaction Status
├── 03. Schedules
│   ├── Get All Schedules
│   ├── Search Schedules by Route
│   ├── Create Schedule
│   └── Update Schedule
├── 04. Transactions
│   ├── Get All Transactions
│   ├── Search Transactions
│   └── Get Statistics
├── 05. Bus Management
│   ├── Get Buses by Operator
│   ├── Create Bus
│   └── Update Bus
├── 06. User Management
│   ├── Get All Agents
│   ├── Get Operators
│   └── Update User
├── 07. Lookups
│   ├── Get All Lookups
│   ├── Get Locations
│   └── Get Lines
├── 08. Dashboard & Reports
│   ├── Get Dashboard Data
│   ├── Sales Report
│   └── Passenger Manifest
├── 09. Payment Integration
│   ├── Initiate TeleBirr Payment
│   ├── Payment Callback
│   └── Verify Payment Status
├── 10. Public API
│   ├── Get Public Lines
│   ├── Get Public Locations
│   └── Search Public Schedules
├── 11. Security Tests
│   ├── Unauthorized Access
│   ├── Invalid Token
│   └── SQL Injection Test
└── 12. Performance Tests
    ├── Response Time Tests
    └── Concurrent Requests
```

### Collection Variables

```json
{
  "baseUrl": "https://dev-api.ezibus.com/api",
  "token": "",
  "refreshToken": "",
  "operatorId": "",
  "scheduleId": "",
  "transactionId": "",
  "busId": "",
  "agentId": "",
  "userId": "",
  "departureLocId": "",
  "arrivalLocId": ""
}
```

### Pre-request Scripts (Collection Level)

```javascript
// Set base URL
pm.environment.set("baseUrl", "https://dev-api.ezibus.com/api");

// Auto-set authorization header if token exists
if (pm.environment.get("token")) {
    pm.request.headers.add({
        key: "Authorization",
        value: "Bearer " + pm.environment.get("token")
    });
}
```

### Test Scripts (Collection Level)

```javascript
// Common response time check
pm.test("Response time is acceptable", function () {
    pm.expect(pm.response.responseTime).to.be.below(5000);
});

// Common status code check
pm.test("Status code is successful", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201, 204]);
});
```

---

## Test Execution Summary

### Test Case Status Tracking
- **Total Test Cases**: 80+
- **Priority Distribution**:
  - High Priority: 50
  - Medium Priority: 20
  - Low Priority: 10

### Test Execution Notes
- Execute authentication tests first to obtain tokens
- Use environment variables for test data
- Run tests in sequence where dependencies exist
- Document all failures with request/response details
- Use Postman Collection Runner for batch execution
- Export test results for reporting

---

## Postman Collection Import Instructions

1. **Create New Collection**:
   - Open Postman
   - Click "New" → "Collection"
   - Name it "EZI Bus API Tests"

2. **Set Up Environment**:
   - Click "Environments" → "New"
   - Add all variables listed in "Environment Variables" section
   - Save environment

3. **Import Requests**:
   - Create folders as per "Collection Structure"
   - Add requests with endpoints, methods, headers, and bodies
   - Add test scripts to each request

4. **Run Collection**:
   - Select collection
   - Click "Run"
   - Configure iterations and delay
   - Click "Run EZI Bus API Tests"

5. **View Results**:
   - Review test results in Collection Runner
   - Export results if needed

---

## Appendix

### Sample Postman Collection JSON Structure

```json
{
  "info": {
    "name": "EZI Bus API Tests",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "01. Authentication",
      "item": [
        {
          "name": "Login - Valid",
          "request": {
            "method": "POST",
            "header": [],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"userName\": \"{{username}}\",\n  \"password\": \"{{password}}\"\n}"
            },
            "url": {
              "raw": "{{baseUrl}}/authentication/authenticate",
              "host": ["{{baseUrl}}"],
              "path": ["authentication", "authenticate"]
            }
          },
          "event": [
            {
              "listen": "test",
              "script": {
                "exec": [
                  "pm.test(\"Status code is 200\", function () {",
                  "    pm.response.to.have.status(200);",
                  "});"
                ]
              }
            }
          ]
        }
      ]
    }
  ]
}
```

### Defect Reporting Template
- Test Case ID
- Endpoint
- Request Details
- Expected Response
- Actual Response
- Status Code
- Response Time
- Environment
- Screenshots/Request-Response

---

**End of API Test Cases with Postman Collection Document**

