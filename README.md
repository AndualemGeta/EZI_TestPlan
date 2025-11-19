# EZI Bus Test Plan Documentation

## Overview

This folder contains comprehensive test case documentation for the EZI Bus Booking and Management System. The test plans cover three main application components: Web Application, Mobile Application, and REST API.

---

## 📁 Test Plan Documents

### 1. **Web_Application_Test_Cases.md**
Comprehensive test cases for the Angular-based web application.

**Coverage**: 40+ test cases
- ✅ Functional tests (route search, seat selection, booking, payment flows)
- ✅ UI/UX tests (responsive design, loading states, error messages, multi-language)
- ✅ Integration tests (API integration, payment gateway integration)
- ✅ Security tests (XSS prevention, SQL injection prevention, HTTPS enforcement)
- ✅ Performance tests (page load time, API response time)
- ✅ Cross-browser tests (Chrome, Firefox, Safari, Edge)

**Key Features Tested**:
- Home/Landing page functionality
- Route search and trip listing
- Seat selection (single and multiple)
- Reservation and booking process
- Payment integration (TeleBirr, M-Pesa)
- Payment confirmation flows (success, failure, OTP)
- Ticket printing and download
- Information pages (Terms, FAQ, How to Book)
- Responsive design across devices
- Multi-language support

---

### 2. **Mobile_Application_Test_Cases.md**
Comprehensive test cases for the React Native mobile application (Android/iOS).

**Coverage**: 50+ test cases
- ✅ Functional tests (authentication, booking, ticket management, check-in)
- ✅ UI/UX tests (screen orientation, touch interactions, loading states)
- ✅ Integration tests (API integration)
- ✅ Offline functionality tests (data caching, synchronization)
- ✅ Device-specific tests (Android/iOS permissions, Bluetooth printer)
- ✅ Security tests (data encryption, session management)
- ✅ Performance tests (app launch time, memory usage, API response time)

**Key Features Tested**:
- User authentication (login, signup, logout)
- Operator selection
- Route search and trip listing
- Ticket reservation (single and multiple passengers)
- Ticket management and printing (Bluetooth thermal printer)
- Check-in functionality (schedule list, passenger list, QR scanner)
- Bus registration and queue management
- Reports (Passenger Manifest, Sales Report)
- Profile management
- Offline mode and data synchronization
- Multi-language support

---

### 3. **API_Test_Cases_Postman.md**
Comprehensive test cases for the REST API with Postman collection structure.

**Coverage**: 80+ test cases
- ✅ Authentication endpoints (login, register, reset password, roles, permissions)
- ✅ Booking & Reservation endpoints (create, read, update, cancel transactions)
- ✅ Schedule management endpoints (CRUD operations, search by route)
- ✅ Transaction endpoints (get all, search, filter, statistics)
- ✅ Bus management endpoints (CRUD operations by operator)
- ✅ User management endpoints (agents, operators, staff)
- ✅ Lookup & Reference data endpoints (roles, payment types, locations, lines)
- ✅ Dashboard & Reports endpoints (dashboard data, sales reports, passenger manifest)
- ✅ Payment integration endpoints (TeleBirr payment initiation, callbacks, status)
- ✅ Public API endpoints (public lines, locations, schedules)
- ✅ Security tests (unauthorized access, invalid tokens, SQL injection, XSS)
- ✅ Performance tests (response time validation, concurrent requests)

**Key Features**:
- Complete Postman collection structure
- Environment variables setup
- Pre-request scripts for automation
- Test scripts for validation
- Request/response examples
- Security and performance testing guidelines

---

## 📊 Test Case Statistics

| Document | Total Test Cases | High Priority | Medium Priority | Low Priority |
|----------|-----------------|---------------|-----------------|--------------|
| Web Application | 40+ | 25 | 10 | 5 |
| Mobile Application | 50+ | 30 | 15 | 5 |
| API (Postman) | 80+ | 50 | 20 | 10 |
| **Total** | **170+** | **105** | **45** | **20** |

---

## 🎯 Test Case Structure

Each test case includes:
- **Test Case ID**: Unique identifier (e.g., TC-WEB-001, TC-MOB-001, TC-API-AUTH-001)
- **Priority**: High / Medium / Low
- **Type**: Functional / UI/UX / Integration / Security / Performance
- **Preconditions**: Required state before test execution
- **Test Steps**: Step-by-step procedure with actions and expected results
- **Test Data**: Required test data for execution
- **Postconditions**: Expected state after test execution

---

## 🚀 Getting Started

### For Web Application Testing

1. **Review Test Cases**: Open `Web_Application_Test_Cases.md`
2. **Set Up Test Environment**:
   - Configure test URLs (dev/staging/production)
   - Prepare test data (routes, schedules, payment accounts)
   - Set up browser testing tools
3. **Execute Tests**: Follow test cases in priority order
4. **Document Results**: Use defect reporting template provided

### For Mobile Application Testing

1. **Review Test Cases**: Open `Mobile_Application_Test_Cases.md`
2. **Set Up Test Environment**:
   - Install application on Android/iOS devices
   - Configure test accounts
   - Set up Bluetooth printer (for printing tests)
   - Prepare test data
3. **Execute Tests**: Test on multiple devices and OS versions
4. **Document Results**: Include device information in defect reports

### For API Testing with Postman

1. **Review Test Cases**: Open `API_Test_Cases_Postman.md`
2. **Set Up Postman**:
   - Create new collection: "EZI Bus API Tests"
   - Create environment with variables (see document for details)
   - Import or create requests as per collection structure
   - Add test scripts to requests
3. **Configure Environment Variables**:
   ```
   baseUrl: https://dev-api.ezibus.com/api
   token: (will be set after login)
   operatorId: (test operator ID)
   scheduleId: (test schedule ID)
   transactionId: (test transaction ID)
   ```
4. **Execute Tests**:
   - Run authentication tests first to obtain tokens
   - Execute tests in sequence (respecting dependencies)
   - Use Collection Runner for batch execution
5. **Review Results**: Check test results and export if needed

---

## 📋 Test Execution Guidelines

### Priority Order
1. **High Priority** tests should be executed first
2. **Medium Priority** tests follow
3. **Low Priority** tests can be executed last

### Test Data Management
- Use consistent test data across test executions
- Maintain separate test data for different environments
- Document test data setup procedures

### Defect Reporting
Each document includes a defect reporting template. Include:
- Test Case ID
- Severity (Critical/High/Medium/Low)
- Steps to Reproduce
- Expected Result
- Actual Result
- Screenshots/Attachments
- Environment Details (browser, device, OS, app version)

### Test Coverage
- Execute all high-priority test cases
- Cover positive and negative test scenarios
- Include edge cases and boundary conditions
- Test error handling and validation

---

## 🔧 Tools and Prerequisites

### Web Application Testing
- **Browsers**: Chrome, Firefox, Safari, Edge (latest versions)
- **Devices**: Desktop, Tablet, Mobile (for responsive testing)
- **Tools**: Browser DevTools, Network monitoring tools

### Mobile Application Testing
- **Devices**: Android (8.0+) and iOS (12.0+) devices
- **Tools**: ADB (Android), Xcode (iOS), Bluetooth printer
- **Network**: WiFi and mobile data for connectivity tests

### API Testing
- **Tool**: Postman (latest version)
- **Environment**: Access to API endpoints (dev/staging/production)
- **Credentials**: Valid test user accounts
- **Knowledge**: REST API concepts, JSON, HTTP methods

---

## 📝 Test Case Naming Convention

### Web Application
- Format: `TC-WEB-XXX`
- Examples: TC-WEB-001, TC-WEB-UI-001, TC-WEB-SEC-001

### Mobile Application
- Format: `TC-MOB-XXX`
- Examples: TC-MOB-001, TC-MOB-UI-001, TC-MOB-OFF-001

### API
- Format: `TC-API-XXX-XXX`
- Examples: TC-API-AUTH-001, TC-API-BOOK-001, TC-API-SEC-001

---

## 🔐 Security Testing Focus Areas

All test plans include security test cases covering:
- ✅ Authentication and authorization
- ✅ Input validation (XSS, SQL injection)
- ✅ Session management
- ✅ Data encryption (HTTPS, data at rest)
- ✅ Rate limiting
- ✅ Token validation

---

## ⚡ Performance Testing Focus Areas

Performance test cases cover:
- ✅ Response time validation
- ✅ Page/app load time
- ✅ API response time
- ✅ Concurrent request handling
- ✅ Memory usage (mobile)
- ✅ Network optimization

---

## 📈 Test Execution Workflow

```
1. Test Planning
   └── Review test cases
   └── Set up test environment
   └── Prepare test data

2. Test Execution
   └── Execute high-priority tests
   └── Document results
   └── Report defects

3. Defect Management
   └── Log defects
   └── Track resolution
   └── Verify fixes

4. Regression Testing
   └── Re-execute failed tests
   └── Execute related test cases
   └── Verify no new issues

5. Test Reporting
   └── Compile test results
   └── Generate test summary
   └── Document findings
```

---

## 📚 Additional Resources

### Related Documentation
- `SECURITY_AUDIT_DOCUMENTATION.md` - Security audit documentation
- `EZI_backend/EZIBUS_SRS.txt` - Software Requirements Specification
- `EZI_backend/EZIBUS_SRS_mapping_summary.md` - SRS implementation mapping

### API Documentation
- Base URL: `https://api.ezibus.com/api` (production)
- Authentication: JWT Bearer Token
- API Version: v1.0

---

## 🎯 Test Coverage Summary

### Functional Coverage
- ✅ User authentication and authorization
- ✅ Route search and trip listing
- ✅ Seat selection and booking
- ✅ Payment processing
- ✅ Ticket management
- ✅ Check-in operations
- ✅ Bus and schedule management
- ✅ Reporting and analytics
- ✅ User management
- ✅ Offline functionality (mobile)

### Non-Functional Coverage
- ✅ UI/UX and usability
- ✅ Security and data protection
- ✅ Performance and scalability
- ✅ Compatibility (browsers, devices, OS)
- ✅ Error handling and recovery
- ✅ Integration with external services

---

## 📞 Support and Maintenance

### Test Plan Updates
- Test cases should be updated when new features are added
- Review and update test data regularly
- Maintain test case traceability to requirements

### Version Control
- Document test plan version in each document
- Track changes and updates
- Maintain test execution history

---

## ✅ Checklist for Test Execution

### Pre-Execution
- [ ] Test environment is set up
- [ ] Test data is prepared
- [ ] Test tools are installed and configured
- [ ] Access credentials are available
- [ ] Test cases are reviewed and understood

### During Execution
- [ ] Execute tests in priority order
- [ ] Document all results (pass/fail)
- [ ] Capture screenshots for failures
- [ ] Log defects immediately
- [ ] Verify test data consistency

### Post-Execution
- [ ] Compile test results
- [ ] Generate test summary report
- [ ] Review and prioritize defects
- [ ] Update test cases if needed
- [ ] Archive test artifacts

---

## 📄 Document Information

- **Project**: EZI Bus Booking and Management System
- **Test Plan Version**: 1.0
- **Last Updated**: 2024
- **Maintained By**: QA Team

---

## 🔄 Version History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2024 | Initial test plan creation | QA Team |

---

**Note**: This README provides an overview of all test documentation. For detailed test procedures, refer to the individual test case documents.

---

**End of README**

