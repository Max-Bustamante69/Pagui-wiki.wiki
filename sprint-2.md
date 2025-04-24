# Sprint 2 Deliverables

## **. Software Product with Committed Functionality**

Here’s a YouTube video quickly showcasing the functionality. Be sure to come back

[![Video Thumbnail](https://img.youtube.com/vi/m8lAzr3jS20/0.jpg)](https://www.youtube.com/watch?v=m8lAzr3jS20)


Here are the repositories containing the source code for the project:

### Backend Repository
🔗 [GitHub - be_user_validation](https://github.com/Max-Bustamante69/be_user_validation)  
> Contains the API and logic for user validation and authentication.

### Frontend Repository
🔗 [GitHub - fe_user_validation](https://github.com/Max-Bustamante69/fe_user_validation)  
> User interface for login, registration, and user feedback on validation.

> Both repositories are forks of the original code and reflect the committed functionality for **Sprint 2**.

---

## **. Update of Previous Documents**

The missing points from the previous delivery  have been updated in the wiki under the Sprint 1 section.

[Go to Sprint 1](Sprint%201)

---

## **. Backlog Updated with Stories in Gherkin Format**

The backlog has been updated with user stories written in Gherkin format.  

### The permissions couldn't be granted by our interested party, so there's a page dedicated to the backlog.  
[Go to Backlog](Backlog)


### Example of User Story Format:
![Example User Story Format](https://github.com/user-attachments/assets/0dfbf74a-358b-4459-8ffc-58b0cf4c95b1)

---

## **. Ceremony Evidence**

Here is the evidence of the ceremonies conducted during Sprint 2:

![Ceremony Evidence 1](https://github.com/user-attachments/assets/7b1cd052-585e-4121-a03e-7c96bd0b3946)  
![Ceremony Evidence 2](https://github.com/user-attachments/assets/d81a5e02-d935-4217-b655-20b3b36cd3b4)  
![Ceremony Evidence 3](https://github.com/user-attachments/assets/31d2d8b9-860a-45dd-b5a3-80339ad801ff)

---

## **. Test Cases Designed and Executed**

Test cases for the committed functionality have been designed and executed. [User story test](https://github.com/Max-Bustamante69/Pagui-wiki/wiki/User-story-test)

---

## **. Second Version of the Business Plan**

The second version of the Business Plan has been completed, including **sections 6 and 7**.

---

## **. Usability Testing Protocol**

The **Usability Testing Protocol** has been planned and documented.

---

## **. Automated Testing**

Automated tests have been documented and executed. [Automated testing](https://github.com/Max-Bustamante69/Pagui-wiki/wiki/Automated-test-cases.)

---


##  Second Version of the Business Plan

### 6. Marketing and Sales Strategy

Describe a marketing strategy to promote the product/service. 
Include ideas for reaching the target audience. Consider these costs in the Finance section.

- Target audience:
- Promotion channels:
- Sales strategy:
- Estimated associated costs:

---

### 7. Finances

#### Pre-Operation Budget

CATEGORIES | SOURCE: Own | SOURCE: Others (specify) | TOTAL
-- | -- | -- | --
Personnel |   |   |  
Equipment |   |   |  
Software |   |   |  
Materials |   |   |  
Field trips |   |   |  
Bibliographic material |   |   |  
Publications / Patents |   |   |  
Technical services |   |   |  
Travel |   |   |  
**TOTAL** |   |   |  

---

#### Operation Budget

##### Fixed Costs (monthly)

Category | Monthly Value
-- | --
 | 
 | 

##### Variable Costs (per unit or client)

Category | Value per unit or client
-- | --
 | 
 | 

---

#### Type of Product or Service

Describe the type of product or service to be offered, along with its value per unit or per client:

- Product or Service:
- Value per unit or client:

---

#### Projection for the First Year of Operation

Month | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12
--|--|--|--|--|--|--|--|--|--|--|--|--
Estimated clients or sales |   |   |   |   |   |   |   |   |   |   |   |  
Income ($) |   |   |   |   |   |   |   |   |   |   |   |  
Expenses ($) |   |   |   |   |   |   |   |   |   |   |   |  
**Total ($)** |   |   |   |   |   |   |   |   |   |   |   |  

---

#### Balance and Break-even Point

- Chart of income vs expenses throughout the year.
- Indicate the estimated month of break-even point (when income = expenses).

---

##  Usability Testing Protocol

Planning usability tests with end users (planning only, not execution):

- Objective of the test:
- User profile:
- Tasks to perform:
- Metrics to evaluate:
- Tools to be used:
- Location and conditions:
- Estimated test date:

---

## Automated Software Testing

### Documented Strategy

Functionality | Type of Test | Justification
--|--|--
Show option to start KYC verification (HU001) | UI/E2E | Ensure users can see and click the verification button.
Behavior when the page fails to load (HU001) | E2E/UI | Validate that an error message like 404 is displayed.
Responsive desing on mobile devices (HU001, HU002) | UI | Ensure UI elements adapt properly to mobile screens.
Accept terms and conditions (HU002) | E2E | Validate the full flow from display to acceptance.
Disable "Accept" button until terms are read (HU002) | UI | Check UI logic (scroll requirement and button state).
Redirect to Didit after accepting terms (HU003) | Integration/ E2E | Validate the connection between frontend and Didit.
Handle error or timeout during redirection (HU003) | E2E | Ensure a clear error message is shows if the redirection fails.
Receive response from Didit `approved/rejected` (HU004) | Integration | Validate that the system correctly interprets external responses.
Handle redirection failure from Didit (HU005) | E2E | Ensure that errores are clearly shows and the user can retry.
Stop process after failed Didit verification (HU005) | E2E/UI | Inform user of failure and provide options to retry or contact support.
Display collected after failed Didit verification (HU006) | E2E/UI | Ensure the data from TusDatos.co is correctly shows to the user.
Allow user to give feedback on collected data (HU006) | Integration/E2E | Confirm feedback is captured and processed correctly by the user.
Show collected data to the user (HU007) | E2E/UI | Verify that users can view and confir or report errores in their data.
Show contact option after rejection (HU0011) | UI/E2E | Ensure users can contact support if verification fails.
Store encrypted data after verification (HU0012) | unit/Backend | Test encryption logic and secure storage.
Button to return to the main page after verification (HU0013) | UI/E2E | Check visibility and funcionality of the return button.

**Recommendations:**

- [ ] Run tests on each pull request.
- [ ] Reject code that does not pass tests.
- [ ] Maintain code coverage metrics.
- [ ] Use static analysis tools and fix detected issues.

---
