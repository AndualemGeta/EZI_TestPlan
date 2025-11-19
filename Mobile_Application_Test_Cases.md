# EZI Bus Mobile Application Test Cases

## Document Information
- **Project**: EZI Bus Booking and Management System
- **Application Type**: Mobile Application (React Native - Android/iOS)
- **Test Plan Version**: 1.0
- **Date**: 2024

---

## Table of Contents
1. [Test Scope](#test-scope)
2. [Test Environment](#test-environment)
3. [Functional Test Cases](#functional-test-cases)
4. [UI/UX Test Cases](#uiux-test-cases)
5. [Integration Test Cases](#integration-test-cases)
6. [Offline Functionality Test Cases](#offline-functionality-test-cases)
7. [Device-Specific Test Cases](#device-specific-test-cases)
8. [Security Test Cases](#security-test-cases)
9. [Performance Test Cases](#performance-test-cases)

---

## Test Scope

### In Scope
- User authentication (Login, Signup, Logout)
- Operator selection
- Route search and trip listing
- Ticket reservation (single and multiple)
- Ticket management and printing
- Check-in functionality
- Passenger management
- Reports (Passenger Manifest, Sales Report)
- Profile management
- Bluetooth printer integration
- Offline mode and synchronization
- Multi-language support

### Out of Scope
- Backend API testing (covered in API test plan)
- Web application testing (covered in Web test plan)
- Third-party payment gateway testing
- Network infrastructure testing

---

## Test Environment

### Test Devices
- **Android**: 
  - Android 8.0+ devices
  - Various screen sizes (phone, tablet)
- **iOS**: 
  - iOS 12.0+ devices
  - iPhone and iPad

### Test Data Requirements
- Valid agent credentials
- Test operator accounts
- Available trip schedules
- Test passenger data
- Bluetooth printer (for printing tests)

### Prerequisites
- Application installed on test device
- Network connectivity (for online tests)
- Bluetooth enabled (for printer tests)
- Test accounts configured

---

## Functional Test Cases

### TC-MOB-001: Application Launch
**Priority**: High  
**Type**: Functional  
**Preconditions**: Application is installed on device

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Launch the application | Splash screen is displayed |
| 2 | Wait for app initialization | App checks network connectivity |
| 3 | Verify navigation | App navigates to Login or ChooseOperator based on stored credentials |
| 4 | Check app version | App version is displayed (if applicable) |

**Test Data**: Installed application  
**Postconditions**: Application is launched and ready

---

### TC-MOB-002: Login - Valid Credentials
**Priority**: High  
**Type**: Functional  
**Preconditions**: User is on login screen

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Enter valid username/phone | Username is entered successfully |
| 2 | Enter valid password | Password is masked (dots/asterisks) |
| 3 | Click "Login" button | Login request is sent to API |
| 4 | Wait for authentication | User is authenticated successfully |
| 5 | Verify navigation | User is navigated to ChooseOperator or main screen |
| 6 | Check user session | User session is stored locally |

**Test Data**: 
- Username: testagent@example.com
- Password: Test@1234

**Postconditions**: User is logged in and navigated to main screen

---

### TC-MOB-003: Login - Invalid Credentials
**Priority**: High  
**Type**: Functional  
**Preconditions**: User is on login screen

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Enter invalid username | Username is entered |
| 2 | Enter invalid password | Password is entered |
| 3 | Click "Login" button | Error message displayed: "Invalid credentials" |
| 4 | Verify user remains on login | User is not navigated away |
| 5 | Check error message clarity | Error message is clear and understandable |

**Test Data**: 
- Username: invalid@example.com
- Password: WrongPassword

**Postconditions**: Login fails, error is displayed

---

### TC-MOB-004: Login - Empty Fields
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: User is on login screen

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Leave username empty | Username field is empty |
| 2 | Leave password empty | Password field is empty |
| 3 | Click "Login" button | Validation error: "Username is required" |
| 4 | Enter username only | Username is entered |
| 5 | Click "Login" button | Validation error: "Password is required" |

**Test Data**: Empty or partial credentials  
**Postconditions**: Validation prevents login with empty fields

---

### TC-MOB-005: Login - Network Error Handling
**Priority**: High  
**Type**: Functional  
**Preconditions**: User is on login screen, network is disabled

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Disable network/WiFi | Network is unavailable |
| 2 | Enter credentials | Credentials are entered |
| 3 | Click "Login" button | Error message: "Network error. Please check your connection" |
| 4 | Enable network | Network is available |
| 5 | Retry login | Login succeeds |

**Test Data**: Network disabled/enabled  
**Postconditions**: Network errors are handled gracefully

---

### TC-MOB-006: Signup - Valid Data
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: User is on signup screen

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Enter username/email | Username is entered |
| 2 | Enter phone number | Phone number is entered |
| 3 | Enter password | Password is entered |
| 4 | Confirm password | Password confirmation matches |
| 5 | Enter agent details (if required) | Agent information is entered |
| 6 | Click "Sign Up" button | Registration request is sent |
| 7 | Verify success message | Success message is displayed |
| 8 | Check navigation | User is navigated to login or confirmation screen |

**Test Data**: 
- Username: newagent@example.com
- Phone: +251911234567
- Password: Test@1234
- Agent details: Station, Operator assignment

**Postconditions**: User account is created

---

### TC-MOB-007: Signup - Invalid Data
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: User is on signup screen

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Enter invalid email format | Error: "Invalid email format" |
| 2 | Enter weak password | Error: "Password must be at least 8 characters" |
| 3 | Enter mismatched passwords | Error: "Passwords do not match" |
| 4 | Leave required fields empty | Error: "Field is required" |
| 5 | Submit form | Form is not submitted |

**Test Data**: Various invalid inputs  
**Postconditions**: Validation prevents signup with invalid data

---

### TC-MOB-008: Choose Operator
**Priority**: High  
**Type**: Functional  
**Preconditions**: User is logged in

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify operator list is displayed | List of assigned operators is shown |
| 2 | Check operator information | Each operator shows name, logo (if available) |
| 3 | Select an operator | Operator is selected and highlighted |
| 4 | Verify navigation | User is navigated to Search screen |
| 5 | Check operator persistence | Selected operator is remembered for session |

**Test Data**: User with multiple operator assignments  
**Postconditions**: Operator is selected, user proceeds to search

---

### TC-MOB-009: Search - Route Selection
**Priority**: High  
**Type**: Functional  
**Preconditions**: User has selected operator

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify search form is displayed | Form with departure, destination, date fields |
| 2 | Select departure station | Departure dropdown opens, station is selected |
| 3 | Select destination station | Destination dropdown opens, station is selected |
| 4 | Select date | Date picker opens, date is selected |
| 5 | Click "Search" button | Search request is sent |
| 6 | Verify loading indicator | Loading indicator is shown |
| 7 | Check results | Trip list is displayed with available trips |

**Test Data**: 
- Departure: Addis Ababa
- Destination: Hawassa
- Date: Tomorrow

**Postconditions**: Trip list is displayed

---

### TC-MOB-010: Search - Invalid Selection
**Priority**: High  
**Type**: Functional  
**Preconditions**: User is on search screen

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Click "Search" without selections | Error: "Please select departure" |
| 2 | Select same station for both | Error: "Departure and destination cannot be same" |
| 3 | Select past date | Error: "Please select a valid date" |
| 4 | Verify error display | Error message is clear and visible |

**Test Data**: Various invalid combinations  
**Postconditions**: Validation prevents invalid search

---

### TC-MOB-011: Trip List Display
**Priority**: High  
**Type**: Functional  
**Preconditions**: User has searched for trips

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify trip list is displayed | List of available trips is shown |
| 2 | Check trip information | Each trip shows: schedule time, route, available seats, price |
| 3 | Verify trip details | Trip details are accurate |
| 4 | Select a trip | User is navigated to reservation screen |
| 5 | Check empty state | Appropriate message if no trips found |

**Test Data**: Search results with available trips  
**Postconditions**: Trip list is displayed correctly

---

### TC-MOB-012: Single Reservation
**Priority**: High  
**Type**: Functional  
**Preconditions**: User has selected a trip

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify reservation form is displayed | Form with passenger details fields |
| 2 | Enter passenger name | Name is entered |
| 3 | Enter phone number | Phone number is entered |
| 4 | Enter ID number (if required) | ID number is entered |
| 5 | Select seat (if applicable) | Seat is selected |
| 6 | Verify price display | Total price is displayed |
| 7 | Click "Reserve" or "Book" | Reservation is created |
| 8 | Verify success | Reservation confirmation is shown |

**Test Data**: 
- Passenger Name: John Doe
- Phone: +251911234567
- ID: 1234567890

**Postconditions**: Reservation is created successfully

---

### TC-MOB-013: Multiple Reservation
**Priority**: High  
**Type**: Functional  
**Preconditions**: User has selected a trip

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Click "Multi Reserve" or similar | Multi-reservation form is displayed |
| 2 | Enter first passenger details | First passenger info is entered |
| 3 | Click "Add Passenger" | Second passenger form is added |
| 4 | Enter second passenger details | Second passenger info is entered |
| 5 | Verify seat assignment | Seats are assigned automatically or manually |
| 6 | Verify total price | Total price reflects all passengers |
| 7 | Click "Reserve All" | All reservations are created |
| 8 | Verify confirmation | Confirmation shows all reservations |

**Test Data**: Multiple passenger details  
**Postconditions**: Multiple reservations are created

---

### TC-MOB-014: Reservation - Validation
**Priority**: High  
**Type**: Functional  
**Preconditions**: User is on reservation screen

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Leave required fields empty | Error: "Field is required" |
| 2 | Enter invalid phone number | Error: "Invalid phone number format" |
| 3 | Enter invalid ID number | Error: "Invalid ID format" |
| 4 | Submit form | Form is not submitted |

**Test Data**: Invalid inputs  
**Postconditions**: Validation prevents invalid reservations

---

### TC-MOB-015: Ticket Display
**Priority**: High  
**Type**: Functional  
**Preconditions**: Reservation is created

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify ticket screen is displayed | Ticket details are shown |
| 2 | Check ticket information | Ticket shows: booking reference, passenger details, trip details, seat, price |
| 3 | Verify ticket format | Ticket is properly formatted |
| 4 | Check "Print Ticket" button | Print button is available |
| 5 | Verify ticket persistence | Ticket can be viewed later |

**Test Data**: Confirmed reservation  
**Postconditions**: Ticket is displayed correctly

---

### TC-MOB-016: Print Ticket - Single
**Priority**: High  
**Type**: Functional  
**Preconditions**: Ticket is displayed, Bluetooth printer is paired

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Click "Print Ticket" button | Print dialog or printer selection is shown |
| 2 | Select Bluetooth printer | Printer is selected |
| 3 | Verify printer connection | Printer is connected |
| 4 | Confirm print | Ticket is sent to printer |
| 5 | Verify print success | Success message is displayed |
| 6 | Check printed ticket | Ticket is printed correctly with all details |

**Test Data**: Bluetooth thermal printer (58mm or 80mm)  
**Postconditions**: Ticket is printed successfully

---

### TC-MOB-017: Print Ticket - Multiple
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: Multiple tickets are available

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to ticket list | List of tickets is displayed |
| 2 | Select multiple tickets | Tickets are selected |
| 3 | Click "Print Multiple" | Print option is shown |
| 4 | Select printer | Printer is selected |
| 5 | Confirm print | All selected tickets are printed |
| 6 | Verify print queue | Tickets are printed in order |

**Test Data**: Multiple confirmed reservations  
**Postconditions**: Multiple tickets are printed

---

### TC-MOB-018: Print Ticket - Printer Not Available
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: No printer is paired

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Click "Print Ticket" | Printer selection is shown |
| 2 | Verify no printer available | Message: "No printer found" |
| 3 | Check "Pair Printer" option | Option to pair printer is available |
| 4 | Pair printer | Bluetooth pairing process is initiated |
| 5 | Retry print | Print succeeds after pairing |

**Test Data**: No paired printer  
**Postconditions**: User can pair printer and print

---

### TC-MOB-019: Ticket List
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: User has created reservations

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to Ticket List | List of tickets is displayed |
| 2 | Verify ticket information | Each ticket shows: passenger name, trip, date, status |
| 3 | Check filtering options | Tickets can be filtered by date, status |
| 4 | Select a ticket | Ticket details are shown |
| 5 | Verify search functionality | Tickets can be searched |
| 6 | Check refresh | List can be refreshed |

**Test Data**: Multiple reservations  
**Postconditions**: Ticket list is displayed correctly

---

### TC-MOB-020: Check-in - Schedule List
**Priority**: High  
**Type**: Functional  
**Preconditions**: User is operator agent, has check-in access

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to Check-in | Check-in screen is displayed |
| 2 | Verify schedule list | List of schedules is shown |
| 3 | Check schedule information | Each schedule shows: time, route, bus number |
| 4 | Select a schedule | Schedule is selected |
| 5 | Verify navigation | User is navigated to passenger list |

**Test Data**: Available schedules  
**Postconditions**: Schedule list is displayed

---

### TC-MOB-021: Check-in - Passenger List
**Priority**: High  
**Type**: Functional  
**Preconditions**: User has selected a schedule

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify passenger list is displayed | List of passengers for selected schedule |
| 2 | Check passenger information | Each passenger shows: name, seat, status |
| 3 | Verify check-in status | Passengers show checked-in or not checked-in |
| 4 | Select a passenger | Passenger details are shown |
| 5 | Mark passenger as checked-in | Status is updated |
| 6 | Verify status update | Status change is saved |

**Test Data**: Schedule with passengers  
**Postconditions**: Passenger list is displayed and managed

---

### TC-MOB-022: Check-in - Scanner
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: Device has camera, user is on check-in screen

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Click "Scan Ticket" or QR scanner | Camera is activated |
| 2 | Scan ticket QR code | QR code is scanned |
| 3 | Verify ticket recognition | Ticket details are recognized |
| 4 | Check passenger match | Passenger is matched in list |
| 5 | Mark as checked-in | Passenger is checked in automatically |
| 6 | Verify success | Check-in confirmation is shown |

**Test Data**: Ticket with QR code  
**Postconditions**: Ticket is scanned and passenger is checked in

---

### TC-MOB-023: Bus Registration
**Priority**: High  
**Type**: Functional  
**Preconditions**: User is agent with bus registration access

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to bus registration | Registration form is displayed |
| 2 | Enter bus number | Bus number is entered |
| 3 | Enter bus capacity | Capacity is entered |
| 4 | Select bus type (if applicable) | Bus type is selected |
| 5 | Click "Register" | Bus is registered |
| 6 | Verify success | Success message is displayed |
| 7 | Check bus in queue | Bus appears in queue list |

**Test Data**: 
- Bus Number: ET-1234
- Capacity: 45

**Postconditions**: Bus is registered successfully

---

### TC-MOB-024: Queue Management
**Priority**: High  
**Type**: Functional  
**Preconditions**: Buses are registered

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to queue view | Queue list is displayed |
| 2 | Verify queue order | Buses are listed in queue order |
| 3 | Check queue number assignment | Queue numbers are assigned correctly |
| 4 | Verify bus information | Each bus shows: number, capacity, queue position |
| 5 | Check queue slip printing | Queue slip can be printed |

**Test Data**: Multiple registered buses  
**Postconditions**: Queue is displayed correctly

---

### TC-MOB-025: Reports - Passenger Manifest
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: User has access to reports

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to Reports | Report options are displayed |
| 2 | Select "Passenger Manifest" | Manifest form is shown |
| 3 | Select date range | Date range is selected |
| 4 | Select schedule/trip | Trip is selected |
| 5 | Click "Generate" | Manifest is generated |
| 6 | Verify manifest content | Manifest shows all passengers for trip |
| 7 | Check export option | Manifest can be exported/shared |

**Test Data**: Date range, trip selection  
**Postconditions**: Passenger manifest is generated

---

### TC-MOB-026: Reports - Sales Report
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: User has access to reports

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Select "Sales Report" | Sales report form is shown |
| 2 | Select date range | Date range is selected |
| 3 | Select operator (if applicable) | Operator is selected |
| 4 | Click "Generate" | Report is generated |
| 5 | Verify report content | Report shows: total sales, ticket count, revenue |
| 6 | Check export option | Report can be exported/shared |

**Test Data**: Date range, operator selection  
**Postconditions**: Sales report is generated

---

### TC-MOB-027: Profile Management
**Priority**: Low  
**Type**: Functional  
**Preconditions**: User is logged in

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to Profile | Profile screen is displayed |
| 2 | Verify user information | User details are shown |
| 3 | Check editable fields | Editable fields are available |
| 4 | Update information | Information is updated |
| 5 | Save changes | Changes are saved |
| 6 | Verify update | Updated information is displayed |

**Test Data**: User profile data  
**Postconditions**: Profile is updated successfully

---

### TC-MOB-028: Logout
**Priority**: High  
**Type**: Functional  
**Preconditions**: User is logged in

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to Logout | Logout option is available |
| 2 | Click "Logout" | Confirmation dialog is shown (if applicable) |
| 3 | Confirm logout | User is logged out |
| 4 | Verify session cleared | Session data is cleared |
| 5 | Check navigation | User is navigated to login screen |

**Test Data**: Active user session  
**Postconditions**: User is logged out successfully

---

## UI/UX Test Cases

### TC-MOB-UI-001: Screen Orientation - Portrait
**Priority**: Medium  
**Type**: UI/UX  
**Preconditions**: Application is running

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Rotate device to portrait | Layout adapts to portrait orientation |
| 2 | Verify all elements visible | No elements are cut off |
| 3 | Check usability | All features are usable in portrait |

**Test Data**: Device in portrait mode  
**Postconditions**: Application works in portrait

---

### TC-MOB-UI-002: Screen Orientation - Landscape
**Priority**: Low  
**Type**: UI/UX  
**Preconditions**: Application is running

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Rotate device to landscape | Layout adapts to landscape orientation |
| 2 | Verify all elements visible | No elements are cut off |
| 3 | Check usability | All features are usable in landscape |

**Test Data**: Device in landscape mode  
**Postconditions**: Application works in landscape

---

### TC-MOB-UI-003: Touch Interactions
**Priority**: High  
**Type**: UI/UX  
**Preconditions**: Application is running

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Tap buttons | Buttons respond to tap |
| 2 | Tap links | Links navigate correctly |
| 3 | Swipe gestures | Swipe gestures work (if applicable) |
| 4 | Long press | Long press actions work (if applicable) |
| 5 | Verify touch targets | Touch targets are at least 44x44 pixels |

**Test Data**: Various touch interactions  
**Postconditions**: All touch interactions work correctly

---

### TC-MOB-UI-004: Loading Indicators
**Priority**: Medium  
**Type**: UI/UX  
**Preconditions**: User performs actions requiring loading

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Perform search | Loading indicator is shown |
| 2 | Create reservation | Loading indicator during API call |
| 3 | Print ticket | Loading indicator during print |
| 4 | Verify no blank screens | Appropriate loading states are shown |

**Test Data**: Various actions requiring loading  
**Postconditions**: Loading states are properly displayed

---

### TC-MOB-UI-005: Error Messages
**Priority**: High  
**Type**: UI/UX  
**Preconditions**: User encounters errors

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Trigger validation error | Error message is displayed clearly |
| 2 | Trigger network error | Network error message is shown |
| 3 | Trigger API error | API error message is shown |
| 4 | Verify error clarity | Error messages are understandable |
| 5 | Check error positioning | Errors are visible and not hidden |

**Test Data**: Various error scenarios  
**Postconditions**: Errors are displayed clearly

---

### TC-MOB-UI-006: Multi-language Support
**Priority**: Medium  
**Type**: UI/UX  
**Preconditions**: Application supports multiple languages

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Access language settings | Language option is available |
| 2 | Change language | All text changes to selected language |
| 3 | Navigate through screens | Language persists across screens |
| 4 | Verify date formats | Date formats match selected language |
| 5 | Check currency display | Currency is displayed correctly |

**Test Data**: Available languages  
**Postconditions**: Language selection works correctly

---

## Integration Test Cases

### TC-MOB-INT-001: API Integration - Authentication
**Priority**: High  
**Type**: Integration  
**Preconditions**: Backend API is available

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Perform login | API call is made to authentication endpoint |
| 2 | Verify request format | Request is properly formatted |
| 3 | Check response handling | Token/session is received and stored |
| 4 | Verify error handling | API errors are handled gracefully |

**Test Data**: Valid API endpoint, credentials  
**Postconditions**: Authentication integration works

---

### TC-MOB-INT-002: API Integration - Search Trips
**Priority**: High  
**Type**: Integration  
**Preconditions**: User is authenticated

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Perform search | API call is made to search endpoint |
| 2 | Verify request payload | All required parameters are sent |
| 3 | Check response parsing | Response is parsed correctly |
| 4 | Verify error handling | API errors are displayed to user |

**Test Data**: Valid search parameters  
**Postconditions**: Search integration works

---

### TC-MOB-INT-003: API Integration - Create Reservation
**Priority**: High  
**Type**: Integration  
**Preconditions**: User has selected trip

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Submit reservation | API call is made to create reservation |
| 2 | Verify request payload | All reservation data is sent |
| 3 | Check response handling | Reservation confirmation is received |
| 4 | Verify error handling | API errors are handled |

**Test Data**: Valid reservation data  
**Postconditions**: Reservation integration works

---

## Offline Functionality Test Cases

### TC-MOB-OFF-001: Offline Mode - Data Caching
**Priority**: High  
**Type**: Offline  
**Preconditions**: Application has cached data

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Disable network | Network is unavailable |
| 2 | Access cached data | Cached data is displayed |
| 3 | Verify data availability | Previously loaded data is accessible |
| 4 | Check offline indicator | Offline status is indicated |

**Test Data**: Cached schedules, trips  
**Postconditions**: Cached data is accessible offline

---

### TC-MOB-OFF-002: Offline Mode - Create Reservation
**Priority**: High  
**Type**: Offline  
**Preconditions**: Network is disabled

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Create reservation offline | Reservation is created locally |
| 2 | Verify local storage | Reservation is stored locally |
| 3 | Check pending status | Reservation is marked as pending |
| 4 | Enable network | Network is available |
| 5 | Verify synchronization | Reservation is synced to server |
| 6 | Check sync status | Sync status is updated |

**Test Data**: Reservation data  
**Postconditions**: Reservation is created offline and synced

---

### TC-MOB-OFF-003: Offline Mode - Synchronization
**Priority**: High  
**Type**: Offline  
**Preconditions**: Pending offline actions exist

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Enable network | Network is available |
| 2 | Verify auto-sync | Pending actions are automatically synced |
| 3 | Check sync status | Sync status is displayed |
| 4 | Verify conflict resolution | Conflicts are resolved appropriately |
| 5 | Check sync errors | Sync errors are handled |

**Test Data**: Pending offline actions  
**Postconditions**: Offline actions are synchronized

---

## Device-Specific Test Cases

### TC-MOB-DEV-001: Android - Permissions
**Priority**: High  
**Type**: Device-Specific  
**Preconditions**: Application is installed on Android

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Request location permission | Permission dialog is shown |
| 2 | Grant permission | Permission is granted |
| 3 | Request camera permission | Permission dialog is shown |
| 4 | Grant permission | Permission is granted |
| 5 | Request Bluetooth permission | Permission dialog is shown |
| 6 | Grant permission | Permission is granted |
| 7 | Verify functionality | Features requiring permissions work |

**Test Data**: Android device  
**Postconditions**: Permissions are requested and granted

---

### TC-MOB-DEV-002: iOS - Permissions
**Priority**: High  
**Type**: Device-Specific  
**Preconditions**: Application is installed on iOS

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Request camera permission | Permission dialog is shown |
| 2 | Grant permission | Permission is granted |
| 3 | Request Bluetooth permission | Permission dialog is shown |
| 4 | Grant permission | Permission is granted |
| 5 | Verify functionality | Features requiring permissions work |

**Test Data**: iOS device  
**Postconditions**: Permissions are requested and granted

---

### TC-MOB-DEV-003: Bluetooth Printer - Pairing
**Priority**: High  
**Type**: Device-Specific  
**Preconditions**: Bluetooth printer is available

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to printer settings | Printer settings screen is shown |
| 2 | Click "Pair Printer" | Bluetooth device list is shown |
| 3 | Select printer | Printer pairing is initiated |
| 4 | Verify pairing success | Printer is paired successfully |
| 5 | Test print | Test print is sent |
| 6 | Verify print success | Print is successful |

**Test Data**: Bluetooth thermal printer  
**Postconditions**: Printer is paired and working

---

## Security Test Cases

### TC-MOB-SEC-001: Data Encryption
**Priority**: High  
**Type**: Security  
**Preconditions**: Application is running

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Check stored credentials | Credentials are encrypted |
| 2 | Verify API communication | All API calls use HTTPS |
| 3 | Check local data storage | Sensitive data is encrypted |

**Test Data**: User credentials, sensitive data  
**Postconditions**: Data is encrypted

---

### TC-MOB-SEC-002: Session Management
**Priority**: High  
**Type**: Security  
**Preconditions**: User is logged in

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify session token | Token is stored securely |
| 2 | Check token expiration | Token expires after timeout |
| 3 | Verify logout | Session is cleared on logout |
| 4 | Check token refresh | Token is refreshed when needed |

**Test Data**: Active session  
**Postconditions**: Session is managed securely

---

## Performance Test Cases

### TC-MOB-PERF-001: App Launch Time
**Priority**: Medium  
**Type**: Performance  
**Preconditions**: Application is installed

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Measure app launch time | App launches within 3 seconds |
| 2 | Check cold start | Cold start is acceptable |
| 3 | Check warm start | Warm start is faster |

**Test Data**: Various device configurations  
**Postconditions**: App launch time is acceptable

---

### TC-MOB-PERF-002: API Response Time
**Priority**: Medium  
**Type**: Performance  
**Preconditions**: Backend API is available

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Measure search API time | Response within 2 seconds |
| 2 | Measure reservation API time | Response within 2 seconds |
| 3 | Measure report API time | Response within 5 seconds |

**Test Data**: API endpoints  
**Postconditions**: API responses are within acceptable time

---

### TC-MOB-PERF-003: Memory Usage
**Priority**: Low  
**Type**: Performance  
**Preconditions**: Application is running

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Monitor memory usage | Memory usage is reasonable |
| 2 | Perform multiple operations | No memory leaks |
| 3 | Check memory after extended use | Memory usage remains stable |

**Test Data**: Extended usage scenarios  
**Postconditions**: Memory usage is acceptable

---

## Test Execution Summary

### Test Case Status Tracking
- **Total Test Cases**: 50+
- **Priority Distribution**:
  - High Priority: 30
  - Medium Priority: 15
  - Low Priority: 5

### Test Execution Notes
- Execute test cases on both Android and iOS
- Test on various device sizes and OS versions
- Verify offline functionality thoroughly
- Test Bluetooth printer integration on physical devices
- Document all defects with screenshots and device information

---

## Appendix

### Test Data Setup
1. Create test agent accounts
2. Create test operator accounts
3. Set up test schedules and routes
4. Prepare test passenger data
5. Configure Bluetooth printer for testing

### Defect Reporting Template
- Test Case ID
- Device/OS Information
- Severity (Critical/High/Medium/Low)
- Steps to Reproduce
- Expected Result
- Actual Result
- Screenshots/Attachments
- Network Conditions
- App Version

---

**End of Mobile Application Test Cases Document**

