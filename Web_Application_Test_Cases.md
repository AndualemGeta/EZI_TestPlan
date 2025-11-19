# EZI Bus Web Application Test Cases

## Document Information
- **Project**: EZI Bus Booking and Management System
- **Application Type**: Web Application (Angular)
- **Test Plan Version**: 1.0
- **Date**: 2024

---

## Table of Contents
1. [Test Scope](#test-scope)
2. [Test Environment](#test-environment)
3. [Functional Test Cases](#functional-test-cases)
4. [UI/UX Test Cases](#uiux-test-cases)
5. [Integration Test Cases](#integration-test-cases)
6. [Security Test Cases](#security-test-cases)
7. [Performance Test Cases](#performance-test-cases)
8. [Cross-Browser Test Cases](#cross-browser-test-cases)

---

## Test Scope

### In Scope
- Home/Landing Page functionality
- Route search and selection
- Trip listing and filtering
- Seat selection
- Reservation/Booking process
- Payment integration (TeleBirr, M-Pesa)
- Payment confirmation flows
- Ticket printing
- Information pages (Terms, FAQ, How to Book)
- Responsive design
- Multi-language support

### Out of Scope
- Backend API testing (covered in API test plan)
- Mobile app testing (covered in Mobile test plan)
- Database testing
- Infrastructure testing

---

## Test Environment

### Test Data Requirements
- Valid departure and destination cities
- Available trip schedules
- Test payment credentials
- Valid user accounts (if applicable)

### Browser Compatibility
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

---

## Functional Test Cases

### TC-WEB-001: Home Page Load
**Priority**: High  
**Type**: Functional  
**Preconditions**: User has internet connection

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to application URL | Home page loads successfully |
| 2 | Verify page elements | All UI elements are visible (header, search form, footer) |
| 3 | Check page load time | Page loads within 3 seconds |

**Test Data**: Application URL  
**Postconditions**: Home page is displayed

---

### TC-WEB-002: Route Search - Valid Selection
**Priority**: High  
**Type**: Functional  
**Preconditions**: User is on home page

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Click on departure city dropdown | Dropdown opens with list of cities |
| 2 | Select a departure city | City is selected and displayed |
| 3 | Click on destination city dropdown | Dropdown opens with list of cities |
| 4 | Select a destination city (different from departure) | City is selected and displayed |
| 5 | Select a date (today or future) | Date is selected and displayed |
| 6 | Click "Search" button | System navigates to trip list page with results |

**Test Data**: 
- Departure: Addis Ababa
- Destination: Hawassa
- Date: Tomorrow

**Postconditions**: Trip list page is displayed with available trips

---

### TC-WEB-003: Route Search - Invalid Selection
**Priority**: High  
**Type**: Functional  
**Preconditions**: User is on home page

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Click "Search" without selecting departure | Error message displayed: "Please select departure" |
| 2 | Select departure only, click "Search" | Error message displayed: "Please select destination" |
| 3 | Select same city for departure and destination | Error message displayed: "Departure and destination cannot be same" |
| 4 | Select past date | Error message displayed: "Please select a valid date" |

**Test Data**: Various invalid combinations  
**Postconditions**: Error messages are displayed, search is not executed

---

### TC-WEB-004: Trip List Display
**Priority**: High  
**Type**: Functional  
**Preconditions**: User has searched for a route

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify trip list is displayed | List of available trips is shown |
| 2 | Check trip information | Each trip shows: operator, departure time, arrival time, price, available seats |
| 3 | Verify sorting options | Trips can be sorted by time, price, operator |
| 4 | Check filter options | Filters available for operator, time range, price range |
| 5 | Click on a trip | System navigates to seat selection page |

**Test Data**: Valid route search results  
**Postconditions**: Trip list is displayed with correct information

---

### TC-WEB-005: Seat Selection - Single Seat
**Priority**: High  
**Type**: Functional  
**Preconditions**: User has selected a trip

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify seat map is displayed | Bus seat layout is shown |
| 2 | Check available seats | Available seats are highlighted/enabled |
| 3 | Check occupied seats | Occupied seats are disabled/grayed out |
| 4 | Click on an available seat | Seat is selected and highlighted |
| 5 | Verify seat number is displayed | Selected seat number is shown |
| 6 | Click "Continue" or "Proceed" | System navigates to reservation page |

**Test Data**: Trip with available seats  
**Postconditions**: Seat is selected, user proceeds to reservation

---

### TC-WEB-006: Seat Selection - Multiple Seats
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: User has selected a trip

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Select first seat | First seat is selected |
| 2 | Select second seat | Second seat is selected |
| 3 | Verify both seats are highlighted | Both selected seats are visible |
| 4 | Verify total price is updated | Price reflects number of seats selected |
| 5 | Deselect a seat | Seat is deselected, price is updated |
| 6 | Click "Continue" | System navigates to reservation page |

**Test Data**: Trip with multiple available seats  
**Postconditions**: Multiple seats selected, user proceeds to reservation

---

### TC-WEB-007: Seat Selection - Already Occupied Seat
**Priority**: High  
**Type**: Functional  
**Preconditions**: User has selected a trip

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Attempt to click on occupied seat | Seat cannot be selected |
| 2 | Verify error message (if any) | Appropriate message displayed |
| 3 | Select available seat instead | Available seat is selected successfully |

**Test Data**: Trip with some occupied seats  
**Postconditions**: User cannot select occupied seats

---

### TC-WEB-008: Reservation Form - Valid Data
**Priority**: High  
**Type**: Functional  
**Preconditions**: User has selected seat(s)

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify reservation form is displayed | Form with passenger details fields is shown |
| 2 | Enter passenger name | Name is accepted |
| 3 | Enter phone number | Phone number is accepted |
| 4 | Enter email (if required) | Email is accepted |
| 5 | Enter ID number (if required) | ID number is accepted |
| 6 | Verify all required fields | Required fields are marked |
| 7 | Click "Proceed to Payment" | System navigates to payment page |

**Test Data**: 
- Name: John Doe
- Phone: +251911234567
- Email: john@example.com

**Postconditions**: Reservation data is saved, user proceeds to payment

---

### TC-WEB-009: Reservation Form - Invalid Data
**Priority**: High  
**Type**: Functional  
**Preconditions**: User has selected seat(s)

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Leave required fields empty | Error messages displayed for empty fields |
| 2 | Enter invalid phone number | Error: "Invalid phone number format" |
| 3 | Enter invalid email | Error: "Invalid email format" |
| 4 | Enter special characters in name | Error: "Name contains invalid characters" |
| 5 | Submit form with invalid data | Form is not submitted, errors displayed |

**Test Data**: Various invalid inputs  
**Postconditions**: Form validation prevents submission

---

### TC-WEB-010: Payment - TeleBirr Integration
**Priority**: High  
**Type**: Integration  
**Preconditions**: User has completed reservation form

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify payment options displayed | TeleBirr and other payment methods shown |
| 2 | Select TeleBirr payment | TeleBirr payment option is selected |
| 3 | Enter phone number | Phone number field accepts input |
| 4 | Click "Pay" or "Confirm Payment" | System redirects to TeleBirr payment gateway |
| 5 | Complete payment on TeleBirr | Payment is processed |
| 6 | Verify redirect back to application | User is redirected to payment confirmation page |

**Test Data**: Valid TeleBirr account and credentials  
**Postconditions**: Payment is processed, booking is confirmed

---

### TC-WEB-011: Payment - M-Pesa Integration
**Priority**: High  
**Type**: Integration  
**Preconditions**: User has completed reservation form

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Select M-Pesa payment option | M-Pesa payment option is selected |
| 2 | Enter phone number | Phone number field accepts input |
| 3 | Click "Pay" or "Confirm Payment" | System redirects to M-Pesa payment gateway |
| 4 | Complete payment on M-Pesa | Payment is processed |
| 5 | Verify redirect back to application | User is redirected to payment confirmation page |

**Test Data**: Valid M-Pesa account and credentials  
**Postconditions**: Payment is processed, booking is confirmed

---

### TC-WEB-012: Payment Confirmation - Success
**Priority**: High  
**Type**: Functional  
**Preconditions**: Payment has been successfully processed

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify redirect to success page | Success page is displayed |
| 2 | Check booking confirmation details | Booking reference, ticket details, passenger info displayed |
| 3 | Verify "Print Ticket" button | Print ticket button is available |
| 4 | Click "Print Ticket" | Ticket is printed or PDF is generated |
| 5 | Verify "Download Ticket" option | Download option is available |
| 6 | Check email confirmation (if applicable) | Confirmation email is sent |

**Test Data**: Successful payment transaction  
**Postconditions**: Booking is confirmed, ticket is available

---

### TC-WEB-013: Payment Confirmation - Failure
**Priority**: High  
**Type**: Functional  
**Preconditions**: Payment has failed

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify redirect to error page | Error/failure page is displayed |
| 2 | Check error message | Clear error message is shown |
| 3 | Verify "Retry Payment" option | Retry option is available |
| 4 | Verify "Cancel Booking" option | Cancel option is available |
| 5 | Click "Retry Payment" | User is redirected back to payment page |
| 6 | Verify reservation status | Reservation is held for retry period |

**Test Data**: Failed payment transaction  
**Postconditions**: Error is displayed, user can retry or cancel

---

### TC-WEB-014: Payment OTP Confirmation
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: User has initiated payment

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Verify OTP page is displayed | OTP input page is shown |
| 2 | Enter correct OTP | OTP is accepted |
| 3 | Click "Confirm" | Payment is processed |
| 4 | Enter incorrect OTP | Error message: "Invalid OTP" |
| 5 | Click "Resend OTP" | New OTP is sent |
| 6 | Verify OTP expiration | OTP expires after time limit |

**Test Data**: Valid and invalid OTP codes  
**Postconditions**: Payment is confirmed or error is displayed

---

### TC-WEB-015: Print Ticket
**Priority**: Medium  
**Type**: Functional  
**Preconditions**: Booking is confirmed

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Click "Print Ticket" button | Print dialog opens or PDF is generated |
| 2 | Verify ticket content | Ticket shows: booking reference, passenger details, trip details, seat numbers, price |
| 3 | Verify ticket format | Ticket is properly formatted for printing |
| 4 | Print ticket | Ticket is printed successfully |
| 5 | Verify ticket via URL | Direct URL access with bill code works |

**Test Data**: Confirmed booking with bill code  
**Postconditions**: Ticket is printed or downloaded

---

### TC-WEB-016: Terms of Service Page
**Priority**: Low  
**Type**: Functional  
**Preconditions**: User is on any page

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to Terms of Service link | Terms page loads |
| 2 | Verify content is displayed | Terms and conditions are shown |
| 3 | Check page formatting | Content is properly formatted |
| 4 | Verify navigation back | User can navigate back to home |

**Test Data**: Terms of Service URL  
**Postconditions**: Terms page is displayed

---

### TC-WEB-017: FAQ Page
**Priority**: Low  
**Type**: Functional  
**Preconditions**: User is on any page

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to FAQ link | FAQ page loads |
| 2 | Verify FAQ items are displayed | List of questions and answers shown |
| 3 | Check expandable sections | FAQ items can be expanded/collapsed |
| 4 | Verify search functionality (if available) | User can search FAQ items |

**Test Data**: FAQ page URL  
**Postconditions**: FAQ page is displayed

---

### TC-WEB-018: How to Book Page
**Priority**: Low  
**Type**: Functional  
**Preconditions**: User is on any page

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to "How to Book" link | How to Book page loads |
| 2 | Verify instructions are displayed | Step-by-step instructions shown |
| 3 | Check images/screenshots | Visual aids are displayed |
| 4 | Verify clarity of instructions | Instructions are clear and understandable |

**Test Data**: How to Book page URL  
**Postconditions**: Instructions page is displayed

---

## UI/UX Test Cases

### TC-WEB-UI-001: Responsive Design - Desktop
**Priority**: High  
**Type**: UI/UX  
**Preconditions**: User accesses application on desktop

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Open application on desktop (1920x1080) | Layout is optimized for desktop |
| 2 | Verify all elements are visible | No horizontal scrolling required |
| 3 | Check element spacing | Proper spacing between elements |
| 4 | Verify readability | Text is readable, fonts are appropriate size |

**Test Data**: Desktop browser (Chrome, Firefox, Safari, Edge)  
**Postconditions**: Application displays correctly on desktop

---

### TC-WEB-UI-002: Responsive Design - Tablet
**Priority**: High  
**Type**: UI/UX  
**Preconditions**: User accesses application on tablet

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Open application on tablet (768px-1024px) | Layout adapts to tablet size |
| 2 | Verify touch targets | Buttons and links are easily tappable |
| 3 | Check navigation | Navigation is accessible |
| 4 | Verify form inputs | Forms are usable on tablet |

**Test Data**: Tablet browser (iPad, Android tablet)  
**Postconditions**: Application displays correctly on tablet

---

### TC-WEB-UI-003: Responsive Design - Mobile
**Priority**: High  
**Type**: UI/UX  
**Preconditions**: User accesses application on mobile

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Open application on mobile (320px-767px) | Layout adapts to mobile size |
| 2 | Verify mobile menu | Hamburger menu is available |
| 3 | Check touch interactions | All interactions work with touch |
| 4 | Verify form usability | Forms are easy to fill on mobile |
| 5 | Check seat selection | Seat map is usable on mobile screen |

**Test Data**: Mobile browser (iOS Safari, Chrome Mobile)  
**Postconditions**: Application displays correctly on mobile

---

### TC-WEB-UI-004: Loading States
**Priority**: Medium  
**Type**: UI/UX  
**Preconditions**: User performs actions that require loading

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Perform search | Loading indicator is shown |
| 2 | Wait for results | Results are displayed when ready |
| 3 | Submit payment | Loading indicator during payment processing |
| 4 | Verify no blank screens | Appropriate loading states are shown |

**Test Data**: Various actions requiring API calls  
**Postconditions**: Loading states are properly displayed

---

### TC-WEB-UI-005: Error Messages Display
**Priority**: High  
**Type**: UI/UX  
**Preconditions**: User encounters errors

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Trigger validation error | Error message is displayed clearly |
| 2 | Check error message clarity | Message is understandable |
| 3 | Verify error message position | Error is visible near relevant field |
| 4 | Check error message styling | Error is visually distinct (red color, icon) |
| 5 | Verify error disappears | Error clears when corrected |

**Test Data**: Various error scenarios  
**Postconditions**: Errors are displayed clearly and appropriately

---

### TC-WEB-UI-006: Multi-language Support
**Priority**: Medium  
**Type**: UI/UX  
**Preconditions**: Application supports multiple languages

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Select language option | Language selector is available |
| 2 | Change language | All text changes to selected language |
| 3 | Verify date formats | Date formats match selected language |
| 4 | Check currency display | Currency is displayed correctly |
| 5 | Navigate through pages | Language persists across pages |

**Test Data**: Available languages (English, Amharic, etc.)  
**Postconditions**: Language selection works correctly

---

## Integration Test Cases

### TC-WEB-INT-001: API Integration - Search Trips
**Priority**: High  
**Type**: Integration  
**Preconditions**: Backend API is available

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Perform route search | API call is made to search endpoint |
| 2 | Verify request format | Request is properly formatted |
| 3 | Check response handling | Response is parsed correctly |
| 4 | Verify error handling | API errors are handled gracefully |
| 5 | Check timeout handling | Timeout errors are handled |

**Test Data**: Valid API endpoint, test credentials  
**Postconditions**: API integration works correctly

---

### TC-WEB-INT-002: API Integration - Create Reservation
**Priority**: High  
**Type**: Integration  
**Preconditions**: User has selected trip and seat

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Submit reservation form | API call is made to create reservation |
| 2 | Verify request payload | All required data is sent |
| 3 | Check response handling | Reservation ID/confirmation is received |
| 4 | Verify error handling | API errors are displayed to user |

**Test Data**: Valid reservation data  
**Postconditions**: Reservation is created via API

---

### TC-WEB-INT-003: Payment Gateway Integration
**Priority**: High  
**Type**: Integration  
**Preconditions**: User has completed reservation

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Initiate payment | Payment gateway is called |
| 2 | Verify redirect | User is redirected to payment gateway |
| 3 | Complete payment | Payment is processed |
| 4 | Verify callback | Callback URL receives payment status |
| 5 | Check booking update | Booking status is updated based on payment |

**Test Data**: Payment gateway credentials, test accounts  
**Postconditions**: Payment integration works correctly

---

## Security Test Cases

### TC-WEB-SEC-001: Input Validation - XSS Prevention
**Priority**: High  
**Type**: Security  
**Preconditions**: User is on reservation form

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Enter script tag in name field: `<script>alert('XSS')</script>` | Script is sanitized or rejected |
| 2 | Submit form | No script execution occurs |
| 3 | Verify data storage | Malicious input is not stored as-is |

**Test Data**: XSS attack vectors  
**Postconditions**: XSS attacks are prevented

---

### TC-WEB-SEC-002: Input Validation - SQL Injection Prevention
**Priority**: High  
**Type**: Security  
**Preconditions**: User is on any form

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Enter SQL injection attempt: `' OR '1'='1` | Input is sanitized |
| 2 | Submit form | No SQL execution occurs |
| 3 | Verify error handling | Appropriate error message shown |

**Test Data**: SQL injection attack vectors  
**Postconditions**: SQL injection attacks are prevented

---

### TC-WEB-SEC-003: HTTPS Enforcement
**Priority**: High  
**Type**: Security  
**Preconditions**: User accesses application

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Access application via HTTP | User is redirected to HTTPS |
| 2 | Verify SSL certificate | Valid SSL certificate is used |
| 3 | Check mixed content | No HTTP resources loaded on HTTPS page |

**Test Data**: Application URL  
**Postconditions**: All traffic is encrypted

---

### TC-WEB-SEC-004: Session Management
**Priority**: Medium  
**Type**: Security  
**Preconditions**: User is logged in (if applicable)

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Perform actions in session | Session remains active |
| 2 | Wait for session timeout | Session expires after timeout |
| 3 | Verify session expiration | User is logged out or redirected |
| 4 | Check session token security | Tokens are not exposed in URLs |

**Test Data**: Session timeout settings  
**Postconditions**: Session management works securely

---

## Performance Test Cases

### TC-WEB-PERF-001: Page Load Time
**Priority**: Medium  
**Type**: Performance  
**Preconditions**: User has internet connection

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Measure home page load time | Page loads within 3 seconds |
| 2 | Measure trip list load time | Trip list loads within 2 seconds |
| 3 | Measure seat selection load time | Seat map loads within 2 seconds |

**Test Data**: Various network conditions  
**Postconditions**: Pages load within acceptable time

---

### TC-WEB-PERF-002: API Response Time
**Priority**: Medium  
**Type**: Performance  
**Preconditions**: Backend API is available

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Measure search API response time | Response within 2 seconds |
| 2 | Measure reservation API response time | Response within 2 seconds |
| 3 | Measure payment API response time | Response within 5 seconds |

**Test Data**: API endpoints  
**Postconditions**: API responses are within acceptable time

---

## Cross-Browser Test Cases

### TC-WEB-BROWSER-001: Chrome Compatibility
**Priority**: High  
**Type**: Compatibility  
**Preconditions**: Chrome browser is installed

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Open application in Chrome | Application loads correctly |
| 2 | Perform complete booking flow | All features work correctly |
| 3 | Verify styling | All styles render correctly |
| 4 | Check JavaScript functionality | All JS features work |

**Test Data**: Latest Chrome version  
**Postconditions**: Application works in Chrome

---

### TC-WEB-BROWSER-002: Firefox Compatibility
**Priority**: High  
**Type**: Compatibility  
**Preconditions**: Firefox browser is installed

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Open application in Firefox | Application loads correctly |
| 2 | Perform complete booking flow | All features work correctly |
| 3 | Verify styling | All styles render correctly |

**Test Data**: Latest Firefox version  
**Postconditions**: Application works in Firefox

---

### TC-WEB-BROWSER-003: Safari Compatibility
**Priority**: High  
**Type**: Compatibility  
**Preconditions**: Safari browser is installed

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Open application in Safari | Application loads correctly |
| 2 | Perform complete booking flow | All features work correctly |
| 3 | Verify styling | All styles render correctly |

**Test Data**: Latest Safari version  
**Postconditions**: Application works in Safari

---

### TC-WEB-BROWSER-004: Edge Compatibility
**Priority**: Medium  
**Type**: Compatibility  
**Preconditions**: Edge browser is installed

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Open application in Edge | Application loads correctly |
| 2 | Perform complete booking flow | All features work correctly |
| 3 | Verify styling | All styles render correctly |

**Test Data**: Latest Edge version  
**Postconditions**: Application works in Edge

---

## Test Execution Summary

### Test Case Status Tracking
- **Total Test Cases**: 40+
- **Priority Distribution**:
  - High Priority: 25
  - Medium Priority: 10
  - Low Priority: 5

### Test Execution Notes
- Execute test cases in order of priority
- Document all defects with screenshots
- Verify fixes in regression testing
- Maintain test data for consistent results

---

## Appendix

### Test Data Setup
1. Create test routes (departure-destination pairs)
2. Create test schedules
3. Set up test payment accounts
4. Prepare test user accounts (if applicable)

### Defect Reporting Template
- Test Case ID
- Severity (Critical/High/Medium/Low)
- Steps to Reproduce
- Expected Result
- Actual Result
- Screenshots/Attachments
- Environment Details

---

**End of Web Application Test Cases Document**

