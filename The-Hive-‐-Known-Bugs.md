# Known Bugs

This document tracks all known bugs and issues identified during system testing.

## Critical Bugs

### BUG-001: Rating Button Non-Functional in Profile
- **Test Case:** TC-018
- **Priority:** High
- **Status:** Open
- **Description:** The "Rate" button in the Profile → My Handshakes section does not work
- **Impact:** Users cannot submit ratings from their profile page, affecting the rating and review system
- **Workaround:** Users can submit ratings from the homepage instead
- **Steps to Reproduce:**
  1. Navigate to Profile → My Handshakes
  2. Find a completed handshake
  3. Click the "Rate" button
  4. Nothing happens
- **Expected Behavior:** Rating dialog/form should open
- **Actual Behavior:** Button click has no effect

---

## High Priority Bugs

### BUG-002: Missing Delete Functionality in Forum (The Commons)
- **Test Case:** TC-031
- **Priority:** Medium
- **Status:** Open
- **Description:** Admin users cannot delete inappropriate or spam posts in The Commons forum
- **Impact:** Admins unable to moderate forum content effectively
- **Steps to Reproduce:**
  1. Log in as admin
  2. Navigate to The Commons
  3. Open any topic with posts
  4. Look for delete option
  5. No delete option is available
- **Expected Behavior:** Admins should have delete button for posts
- **Actual Behavior:** No delete option exists in the commons
- **Related Feature:** FR39 (Admin moderation capabilities)

---

## Medium Priority Issues

### BUG-003: JWT Token Returns 403 Instead of 401 on Expiry
- **Test Case:** TC-042
- **Priority:** Medium
- **Status:** Open
- **Description:** When using an expired JWT token, the system returns HTTP 403 (Forbidden) instead of the more semantically correct 401 (Unauthorized)
- **Impact:** Minor - API behavior is not following HTTP status code best practices
- **Steps to Reproduce:**
  1. Log in and obtain JWT token
  2. Wait for token to expire (24 hours) or manually invalidate
  3. Make authenticated request with expired token
  4. Observe response status code
- **Expected Behavior:** Should return 401 Unauthorized
- **Actual Behavior:** Returns 403 Forbidden
- **Notes:** Token expiration is currently set to 24 hours, which may need revision


### BUG-004: Chat View Switches But Title Doesn't Update
- **Priority:** Medium
- **Status:** Open
- **Description:** When viewing a chat conversation and a new message arrives from a different chat, the chat view switches to show the content but the title (which displays the other user's name and offer title) does not update properly, causing confusion about which conversation is being displayed
- **Steps to Reproduce:**
  1. Open a chat conversation with User A
  2. Receive a new message from User B in a different chat
  3. Chat view switches to User B's conversation
  4. Title still shows User A's name and offer title
- **Expected Behavior:** When the chat view switches, the title should update immediately to reflect the current conversation's user and offer
---

## Issues
### ISSUE-001: User Name Not Displayed on Home Page
- **Priority:** Low
- **Status:** Open
- **Description:** User's name and details are not displayed on the home page. Users must navigate to "My Profile" to see their information
- **Impact:** Minor UX inconvenience - reduces personalization on home page
- **Workaround:** Navigate to "My Profile" to view user information

### ISSUE-002: Cannot Open Service Info Card From Map in Explore Page
- **Priority:** Medium
- **Status:** Open
- **Description:** Clicking on service markers on the map in the Explore page does not open the service information card or details
- **Impact:** Reduces map usability, users cannot interact with services only from the map view
- **Expected Behavior:** Clicking a map marker should open service details

### ISSUE-003: No Success Message After Creating Services
- **Priority:** Low
- **Status:** Open
- **Description:** When users create a new offer or request, no success message is displayed to confirm the action
- **Impact:** Minor UX issue - users lack immediate feedback that their service was created successfully
- **Expected Behavior:** Display success notification after service creation

### ISSUE-004: No Notifications for Commons or Q&A System
- **Priority:** Medium
- **Status:** Open
- **Description:** Users do not receive notifications when someone responds to their forum posts in The Commons or answers their questions in the Q&A system
- **Impact:** Users may miss important responses and engagement opportunities
- **Expected Behavior:** Users should be notified of replies to their posts and answers to their questions

### ISSUE-005: Unclear Error Message When Showing Interest in Existing Handshake
- **Priority:** High
- **Status:** Open
- **Description:** When attempting to show interest in a service that already has an existing handshake from the service details page, the error message displays "failed to accept" which is unclear and confusing
- **Impact:** Poor UX, confusing error messaging
- **Notes:** This issue does not occur on the explore page
- **Expected Behavior:** Clear error message such as "You already have a pending handshake for this service" or "A handshake already exists for this service"

### ISSUE-006: Like and Seen Functionality Missing in The Commons
- **Priority:** Low
- **Status:** Open
- **Description:** Icons for "like" and "seen" functionality are visible in The Commons threads, but the actual functionality is not implemented
- **Impact:** Minor - creates expectation of features that don't work, reduces engagement tracking
- **Expected Behavior:** Either implement the functionality or remove the non-functional icons

### ISSUE-007: Report Resolution Status Not Visible to Reporter
- **Priority:** Medium
- **Status:** Open
- **Description:** When an admin resolves a report, the user who submitted the report cannot immediately see that their report was addressed
- **Impact:** Reduces transparency of the moderation process, users may feel their reports are ignored
- **Expected Behavior:** Reporter should be notified or able to view resolution status of their reports

### ISSUE-008: Handshakes Display 3-Hour Time Difference
- **Priority:** Medium
- **Status:** Open
- **Description:** Handshake times are displayed with a 3-hour offset due to GMT+3 timezone difference in hosting services
- **Impact:** Confusion about actual handshake scheduling times
- **Root Cause:** Timezone handling issue between client and server
- **Expected Behavior:** Times should display in user's local timezone or clearly indicate the timezone

### ISSUE-009: Badge Filter Not Reset When Clearing Filters
- **Priority:** Low
- **Status:** Open
- **Description:** On both the Explore page and Home page, when the "Clear Filters" button is pressed, all filters are cleared except the badge selection does not return to "All Badges"
- **Impact:** Minor UX inconsistency, users may not realize badge filter is still active
- **Expected Behavior:** All filters including badge selection should reset when "Clear Filters" is clicked

### ISSUE-010: TimeBank Balance Not Updated Until Page Refresh
- **Priority:** Medium
- **Status:** Open
- **Description:** When a user submits the first rating in a handshake, the TimeBank transaction occurs but the balance displayed on the home page is not updated until the page is manually refreshed
- **Impact:** Users see stale balance information, may cause confusion about transaction status
- **Expected Behavior:** Balance should update automatically after transaction is completed

### ISSUE-011: Handshake Updates Require Manual Refresh
- **Priority:** Medium
- **Status:** Open
- **Description:** When one party sets the date for a handshake or confirms the handshake, the other party must manually refresh the page or click the refresh icon to see the updated handshake status
- **Impact:** Real-time collaboration is hindered
- **Expected Behavior:** Handshake status should update automatically or with clear indication that new information is available

### ISSUE-012: Non-Functional Tabs in The Commons
- **Priority:** Low
- **Status:** Open
- **Description:** The "Popular" and "Unanswered" tabs in The Commons forum do not function or filter content as expected
- **Impact:** Minor - reduces ability to discover relevant forum content
- **Expected Behavior:** Tabs should filter threads by popularity or unanswered status

### ISSUE-013: Cannot Select Location as Geohash
- **Priority:** High
- **Status:** Open
- **Description:** Users can only enter location as written province and district names, even though geohash data exists in the database. There is no option to select or use geohash for location input
- **Expected Behavior:** Provide option to select location using geohash or map-based selection

### ISSUE-014: Service Location Only Visible on Explore Page
- **Priority:** Low
- **Status:** Open
- **Description:** The location of a service can only be viewed on the Explore page. It is not visible on other pages such as service details or profile
- **Impact:** Minor UX issue, users must navigate to Explore page to see service locations
- **Expected Behavior:** Service location should be visible on service detail pages

### ISSUE-015: No Semantic Tagging Implementation
- **Priority:** High
- **Status:** Open
- **Description:** The application does not implement semantic tagging functionality for services
- **Impact:** Reduced discoverability and categorization of services
- **Expected Behavior:** Implement semantic tagging to improve service search and categorization

---
