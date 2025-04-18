# Test cases.
## User story HU001.
| Tester | User Story |
|-------|------|
| Ceyni Beltrán | HU001 |

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC001 | Verify the onboarding page displays the KYC verification process. | Get the page URL. | 1 | The user access to the page. | The interface must clearly display the option to start the KYC verification process. | Passed | The information is clean and useful | Linux and Windows.|
| TC002 | Verify the Start verification button is clickeable. | Get the page URL. | 1 | The user access to the page. | The interface must clearly display the option to start the KYC verification process. | Passed | Button signals the next move user should make. | Linux and Windows.|
| TC002 | Verify the Start verification button is clickeable. | Get the page URL. | 2 | Interact with button. | The system should proceed to the next step in the verification flow. | Passed | | Linux and Windows.|
| TC003 | Responsive desing of the interface. | Get the page URL. | 1 | Open the onboarding page on a mobile device. | The interface must clearly display the option to start the KYC verification process. | N/A | | Linux and Windows.|
| TC003 | Responsive desing of the interface. | Get the page URL. | 2 | Interact with page dimensions. | The system should be visible and shows the mobile desing. | N/A | | Linux and Windows.|
| TC003 | Responsive desing of the interface. | Get the page URL. | 3 | Interact with visibility and accessibility button.  | The button should be visible and accessible on mobile screen. | N/A | | Linux and Windows.|
| TC004 | Behavior when the page fails to load properly. | Get the page URL. | 1 | The user access to the page.  | The interface must clearly display the option to start the KYC verification process. | N/A | | Linux and Windows.|
| TC004 | Behavior when the page fails to load properly. | Get the page URL. | 2 | Simulate a failure in loading the page. | The system should display a 404 not-found page. | N/A | | Linux and Windows.|
| TC004 | Behavior when the page fails to load properly. | Get the page URL. | 3 | Attempt to access the KYC interface. | The system should handle errors and display an appropriate message to the user. | N/A | | Linux and Windows.|
| TC005 | Navigate back after starting the process. | 1. Get the page URL. 2.The user has clicked "start verification" button. | 1 | The user access to the page. | The interface must clearly display the option to start the KYC verification process. | N/A | | Linux and Windows.|
| TC005 | Navigate back after starting the process. | 1. Get the page URL. 2.The user has clicked "start verification" button. | 2 | Click "start verification" | The system should proceed to the next step in the verification flow. | N/A | | Linux and Windows.|
| TC005 | Navigate back after starting the process. | 1. Get the page URL. 2.The user has clicked "start verification" button. | 3 | Use the browser's back button. | The system should handler navigation correctly without errors or crashes. | N/A | | Linux and Windows.|

## User story HU002.
| Tester | User Story |
|-------|------|
| Ceyni Beltrán | HU002 |

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC001 | Verify the terms and conditions pop-up appears. | Get the page URL. | 1 | The user clicks on "start verification" | A pop-up with terms and conditions must appear. | N/A | | Linux and Windows. |
| TC002 | Verify the "Accept" button is disable until all terms and conditions are read. | 1. Get the page URL. 2. The user is on terms and conditions page. | 1 | Interact with "Accept" button without scrolling to the end. | The "Accept" button should be disabled until the user scrolls through all the terms and conditions. | Passed | | Linux and Windows.|
| TC003 | Accepting the terms and conditions. | Get the page URL. | 1 |The user access to terms and conditions page. | The interface must clearly display the terms and conditions page.| N/A | | Linux and Windows.|
| TC003 |  Accepting the terms and conditions.| Get the page URL. | 2 | The user clicks on "Accept" button after reading the terms and conditions. | The system should allow the user to proceed to the KYC verification step. | N/A | | Linux and Windows.|
| TC004 | Rejecting the terms and conditions. |1. Get the page URL. 2. The user is on terms and conditions page. | 1 | The user access to terms and conditions page. | The interface must clearly display the terms and conditions page. | N/A | | Linux and Windows.|
| TC004 | Rejecting the terms and conditions. | 1. Get the page URL. 2. The user is on terms and conditions page. | 2 | The user clicks on "Reject" button. | The system should not allow the user to proceed with the verification process. | N/A | | Linux and Windows.|
| TC005 | Responsive desing of the pop-up. | Get the page URL. | 1 | Open the onboarding page on a mobile device. | The interface must clearly display the terms and conditions page. | N/A | | Linux and Windows.|
| TC005 | Responsive desing of the pop-up. | Get the page URL. | 2 | The user clicks on "start verification" | The term and conditions page should be visible and functional on mobile devices. | N/A | | Linux and Windows.|
| TC005 | Responsive desing of the pop-up. | Get the page URL. | 3 | Verify the visibility of the terms and conditions on a small screen. | The pop-up should be visible and functional on mobile devices. | N/A | | Linux and Windows.|

## User story HU003.
| Tester | User Story |
|-------|------|
| Ceyni Beltrán | HU003 |

| TEST ID | TESTCASE NAME | PRECONDITION | STEP | ACTION | EXPECTED RESULT | STATUS | COMMENTS | ENVIRONMENT |
|----|---|----|---|----|----|----|----|----|
| TC001 | Verify redirection to Didit after accepting terms. | 1. Get the page URL. 2. The user is on terms and conditions pop-up. | 1 | The user accepts the terms and conditions. | The system should redirect the user to the Didit KYC verification page. | N/A | | Linux and Windows. |
| TC002 | Handle redirection failure. | 1. Get the page URL. 2. The user is on terms and conditions pop-up. | 1 | The redirection to Didit fails. | The system should display an error message and offer the option to retry. | Passed | | Linux and Windows.|
| TC003 | Validate timeout handling during redirection. | 1. Get the page URL. 2. The user is on terms and conditions pop-up.| 1 |The user accepts the terms and conditions. |The system should redirect the user to the Didit KYC verification page. | N/A | | Linux and Windows.|
| TC003 | Validate timeout handling during redirection. | 1. Get the page URL. 2. The user is on terms and conditions pop-up. | 2 | Simulate a timeout scenary. | The system should display an appropriate timeout message. | N/A | | Linux and Windows.|

## User sotry HU004.
## User sotry HU007.
## User sotry HU0011.
## User sotry HU0012.
## User sotry HU0013.

# Manual test cases.
## Manual user story HU001.
## Manual user story HU002.
## Manual user story HU003.
## Manual user story HU004.
## Manual user story HU007.
## Manual user story HU0011.
## Manual user story HU0012.
## Manual user story HU0013.

