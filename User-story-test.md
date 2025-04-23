# Test cases.
## User story HU001.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU001_001 | Verify the onboarding page displays the KYC verification process. | Get the page URL. | 1 | The user access to the page. | The interface must clearly display the option to start the KYC verification process. | Passed | The information is clean and useful | Linux and Windows.|
| TC_HU001_002 | Verify the Start verification button is clickeable. | Get the page URL. | 1 | The user access to the page. | The interface must clearly display the option to start the KYC verification process. | Passed | Button signals the next move user should make. | Linux and Windows.|
| TC_HU001_002 | Verify the Start verification button is clickeable. | Get the page URL. | 2 | Interact with button. | The system should proceed to the next step in the verification flow. | Passed | | Linux and Windows.|
| TC_HU001_003 | Responsive desing of the interface. | Get the page URL. | 1 | Open the onboarding page on a mobile device. | The interface must clearly display the option to start the KYC verification process. | N/A | | Linux and Windows.|
| TC_HU001_003 | Responsive desing of the interface. | Get the page URL. | 2 | Interact with page dimensions. | The system should be visible and shows the mobile desing. | N/A | | Linux and Windows.|
| TC_HU001_003 | Responsive desing of the interface. | Get the page URL. | 3 | Interact with visibility and accessibility button.  | The button should be visible and accessible on mobile screen. | N/A | | Linux and Windows.|
| TC_HU001_004 | Behavior when the page fails to load properly. | Get the page URL. | 1 | The user access to the page.  | The interface must clearly display the option to start the KYC verification process. | N/A | | Linux and Windows.|
| TC_HU001_004 | Behavior when the page fails to load properly. | Get the page URL. | 2 | Simulate a failure in loading the page. | The system should display a 404 not-found page. | N/A | | Linux and Windows.|
| TC_HU001_004 | Behavior when the page fails to load properly. | Get the page URL. | 3 | Attempt to access the KYC interface. | The system should handle errors and display an appropriate message to the user. | N/A | | Linux and Windows.|
| TC_HU001_005 | Navigate back after starting the process. | 1. Get the page URL. 2.The user has clicked "start verification" button. | 1 | The user access to the page. | The interface must clearly display the option to start the KYC verification process. | N/A | | Linux and Windows.|
| TC_HU001_005 | Navigate back after starting the process. | 1. Get the page URL. 2.The user has clicked "start verification" button. | 2 | Click "start verification" | The system should proceed to the next step in the verification flow. | N/A | | Linux and Windows.|
| TC_HU001_005 | Navigate back after starting the process. | 1. Get the page URL. 2.The user has clicked "start verification" button. | 3 | Use the browser's back button. | The system should handler navigation correctly without errors or crashes. | N/A | | Linux and Windows.|

## User story HU002.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU002_001 | Verify the terms and conditions pop-up appears. | Get the page URL. | 1 | The user clicks on "start verification" | A pop-up with terms and conditions must appear. | N/A | | Linux and Windows. |
| TC_HU002_002 | Verify the "Accept" button is disable until all terms and conditions are read. | 1. Get the page URL. 2. The user is on terms and conditions page. | 1 | Interact with "Accept" button without scrolling to the end. | The "Accept" button should be disabled until the user scrolls through all the terms and conditions. | Passed | | Linux and Windows.|
| TC_HU002_003 | Accepting the terms and conditions. | Get the page URL. | 1 |The user access to terms and conditions page. | The interface must clearly display the terms and conditions page.| N/A | | Linux and Windows.|
| TC_HU002_003 |  Accepting the terms and conditions.| Get the page URL. | 2 | The user clicks on "Accept" button after reading the terms and conditions. | The system should allow the user to proceed to the KYC verification step. | N/A | | Linux and Windows.|
| TC_HU002_004 | Rejecting the terms and conditions. |1. Get the page URL. 2. The user is on terms and conditions page. | 1 | The user access to terms and conditions page. | The interface must clearly display the terms and conditions page. | N/A | | Linux and Windows.|
| TC_HU002_004 | Rejecting the terms and conditions. | 1. Get the page URL. 2. The user is on terms and conditions page. | 2 | The user clicks on "Reject" button. | The system should not allow the user to proceed with the verification process. | N/A | | Linux and Windows.|
| TC_HU002_005 | Responsive desing of the pop-up. | Get the page URL. | 1 | Open the onboarding page on a mobile device. | The interface must clearly display the terms and conditions page. | N/A | | Linux and Windows.|
| TC_HU002_005 | Responsive desing of the pop-up. | Get the page URL. | 2 | The user clicks on "start verification" | The term and conditions page should be visible and functional on mobile devices. | N/A | | Linux and Windows.|
| TC_HU002_005 | Responsive desing of the pop-up. | Get the page URL. | 3 | Verify the visibility of the terms and conditions on a small screen. | The pop-up should be visible and functional on mobile devices. | N/A | | Linux and Windows.|

## User story HU003.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU003_001 | Verify redirection to Didit after accepting terms. | 1. Get the page URL. 2. The user is on terms and conditions pop-up. | 1 | The user accepts the terms and conditions. | The system should redirect the user to the Didit KYC verification page. | N/A | | Linux and Windows. |
| TC_HU003_002 | Handle redirection failure. | 1. Get the page URL. 2. The user is on terms and conditions pop-up. | 1 | The redirection to Didit fails. | The system should display an error message and offer the option to retry. | Passed | | Linux and Windows.|
| TC_HU003_003 | Validate timeout handling during redirection. | 1. Get the page URL. 2. The user is on terms and conditions pop-up.| 1 |The user accepts the terms and conditions. |The system should redirect the user to the Didit KYC verification page. | N/A | | Linux and Windows.|
| TC_HU003_003 | Validate timeout handling during redirection. | 1. Get the page URL. 2. The user is on terms and conditions pop-up. | 2 | Simulate a timeout scenary. | The system should display an appropriate timeout message. | N/A | | Linux and Windows.|

## User story HU004.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU004_001 | Validate KYC response reception. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. The user is in the registration form page. | 1 | Simulate Didit's response to the system. | The system receives a response with "accepted" or "rejected" status. | Passed | | Linux and Windows. |
| TC_HU004_002 | Handle redirection failure. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. The user filled out the registration form. | 1 | trigger a redirection failure | The system displays an error message and allows retry. | Passed | | Linux and Windows.|
| TC_HU004_003 | Proceed if user is accepted. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. The user filled out the registration form.| 1 |Receive "accepted" feedcback. |The system proceeds to the background verification step. | N/A | | Linux and Windows.|
| TC_HU004_004 | Handle rejected user. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. The user filled out the registration form. | 1 | Receive "rejected" feedback. | The system notifies the user and provides option to restart or contact support. | N/A | | Linux and Windows.|
| TC_HU004_005 | Retry option avaliable. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. The user filled out the registration form. | 1 | Simulate redirection failure. | The system provides a retry button or option. | N/A | | Linux and Windows.|
| TC_HU004_006 | No response from Didit. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. The user filled out the registration form. | 1 | Simulate a timeout or missing response. | The system showss an error or fallback message. | N/A | | Linux and Windows.|

## User story HU005.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU005_001 | Proceed after successful Didit verification. | 1. Get the page URL. 2. The user accepted the termns and conditions. | 1 | User receive "success" from Didit. | System connects to TusDatos.co to continue the background verification. | N/A | | Linux and Windows. |
| TC_HU005_002 | Handle redirection failure from Didit. | 1. Get the page URL. 2. The user accepted the termns and conditions. | 1 | User is not redirected back correctly. | System displays an error and provides the user with a retry button. | N/A | | Linux and Windows.|
| TC_HU005_003 | Stop process after dailed Didit verification. | 1. Get the page URL. 2. The user accepted the termns and conditions. | 1 | User receive "failure" from Didit. | User is informed and offered options to retry or contact support. | N/A | | Linux and Windows.|

## User story HU006.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU006_001 | Display collected data to the user. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. Collected data is available. | 1 | System processes the colleted data. | System retrieves and displays the data to the user from TusDatos.co | N/A | | Linux and Windows. |
| TC_HU006_002 | Allow user to give feedback on collected data. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User is authenticated. 4.  Data is visible to the user. | 1 | User identfies incorrect information. | System receives user input and stores it or triggers manual review. | N/A | | Linux and Windows.|

## User story HU007.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU007_001 | Display collected data. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User is authenticated. | 1 | Access the collected data view. | The system displays the collected data with options to confirm or report an issue. | N/A | | Linux and Windows. |
| TC_HU007_002 | Confirm data is correct. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User is authenticated. 4.  Data is visible to the user. | 1 | User clicks "confirm". | The system marks the data as confirmed and continues with the process.| N/A | | Linux and Windows.|
| TC_HU007_003 | Report incorrect data. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User is authenticated. 4.  Data is visible to the user. | 1 | User clicks "report error" |The system enables data editing or sends it for amnual review. | N/A | | Linux and Windows.|
| TC_HU007_004 | Handle redirection failure. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User is authenticated. 4. The user is redirected from another flow. | 1 | Simulate a redirection failure. | The system still displays the data in an organized way, without replying on reditection. | N/A | | Linux and Windows.|
| TC_HU007_005 | Review reported data | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User is authenticated. 4. User has reported incorrect data previously. | 1 | Admin reviews the reported data. | The system allows data correction or escalates to a support team. | N/A | | Linux and Windows.|

## User story HU008.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU008_001 | Initiate background verification request. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User completes verification process. | 1 | Send required user data to TusDatos.co API. | The request is successfully sent and received by TusDatos.co | N/A | | Linux and Windows. |
| TC_HU008_002 | Handle redirection failure. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User completes verification process.| 1 | Send user data to TusDatos.co | System doesn't break the process, shows all user data clearly. | N/A | | Linux and Windows.|
| TC_HU008_003 | Handle response from TusDatos.co | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User completes successfully verification process. | 1 | Update user's verification status. | System updates internal records with the result from TusDatos.co | N/A | | Linux and Windows.|

## User story HU009.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU009_001 | Store verification data securely. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User completes successfully verification process. | 1 | Trigger background check and receive verification data. | Data is securely stored in an encrypted format. | N/A | | Linux and Windows. |
| TC_HU009_002 | Retrieve background verification record. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User completes successfully verification process. 4. Data has already been stored. | 1 | User requests to view their verification record. | Stored data is retrieved and displayed correctly. | N/A | | Linux and Windows.|
| TC_HU009_003 | Data encryption validation. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User completes successfully verification process. 4. Data has already been stored. | 1 | Inspect stored data. | Data is stored in a secure encrypted format. | N/A | | Linux and Windows.|
| TC_HU009_004 | Unauthorized access to verification data. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User is not authenticated. | 1 | Try to access background data. | System denies access and returns an errore or redirects to login. | N/A | | Linux and Windows.|

## User story HU0010.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU0010_001 | Display rejection message after failure. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User fails KYC verification process. | 1 | System displays a rejected message. | A clear rejection message is shown to the user. | N/A | | Linux and Windows. |
| TC_HU0010_002 | Explain reason for rejection. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User has been rejected. | 1 | Message includes reason for failure. | Message contains explanation ("document not valid", "identity mismatch"). | N/A | | Linux and Windows.|

## User story HU0011.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU0011_001 | Show support option after rejection. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User has failed the verification process. | 1 | Complete verification process with a "rejected" result | The system displays a visible option to contact support. | N/A | | Linux and Windows. |
| TC_HU0011_002 | redirect to support. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User has been rejected and sees the support option. | 1 | User clicks on "Contact support". | The system redirects to a valid support channel or contact form. | N/A | | Linux and Windows.|
| TC_HU0011_003 | Help message visibility. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User has been rejected. | 1 | Rewiew the rejection screen. | A clear message with support contact instructions should be shown. | N/A | | Linux and Windows.|

## User story HU0012.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU0012_001 | Store data in secure format. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User completes verification process successfully. 4. System receive background verification data. | 1 | Receive data from external provider. | System stores the data in encrypted format in the database. | N/A | | Linux and Windows. |
| TC_HU0012_002 | Access verification data. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User completes verification process successfully. 4. User request access to background verification record. | 1 | User submit request to view verification info. | System retrieves and displays data securely and clearly. | N/A | | Linux and Windows.|
| TC_HU0012_003 | Verify data persistence. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User completes verification process successfully. 4. Data has already been stored. | 1 | Restart system/server. | After restart, data remains avaliable and uncorrupted. | N/A | | Linux and Windows.|

## User story HU0013.

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC_HU013_001 | Show return home button. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User completes verification process successfully. | 1 | Display success message with options. | System displays a button to return to the home page. | N/A | | Linux and Windows. |
| TC_HU013_002 | Redirect to home page. | 1. Get the page URL. 2. The user accepted the termns and conditions. 3. User completes verification process successfully. 4. Return to home button is visible. | 1 | User clicks the button. | System redirects to the main home page without errors. | N/A | | Linux and Windows.|
| TC_HU013_003 | Button accessibility across devices. | 1. Get the page URL. 2. Accesses from multiple devices (mobile, PC, tablet). 3. The user accepted the termns and conditions. 4. User completes verification process successfully. | 1 | Complete verification from various devices. | The button is visible and functional on all screen sizes. | N/A | | Linux and Windows.|
_______

# Manual test cases.
## Manual user story HU001.
## Manual user story HU002.
## Manual user story HU003.
## Manual user story HU004.
## Manual user story HU005.
## Manual user story HU006.
## Manual user story HU007.
## Manual user story HU0011.
## Manual user story HU0012.
## Manual user story HU0013.

