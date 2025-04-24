
volver a sprint 2
[Go to Sprint 2](sprint%202)

This document serves as a comprehensive overview of the user stories, prototype updates, usability testing, and static analysis results for the current project sprint ( **SPRINT 1** ) . It includes planned and completed user stories, testing evidence, and next steps for future sprints.

## Table of Contents
1. [Update of User Stories (US)](#update-of-user-stories-us)
   - [User Stories](#user-stories)
     - [Planned Stories for this Sprint](#planned-stories-for-this-sprint)
     - [ User Story Testing ](#user-story-testing)
     - [Completed Stories](#completed-stories)
     - [Incomplete Stories](#incomplete-stories)
2. [Prototype Update](#prototype-update)
3. [Usability Testing](#usability-testing)
   - [Test Plan](#test-plan)
   - [Test Results](#test-results)
4. [Static Analysis Results](#static-analysis-results)
   - [Code Analysis](#code-analysis)
5. [Updated Backlog](#updated-backlog)
6. [Conclusions and Next Steps](#conclusions-and-next-steps)
7. [Change Log](#change-log)

# Update of User Stories (US)

## User Stories

### Planned Stories for this Sprint
- [HU001](https://github.com/Grupo-Sveacol/fe_user_validation/issues/18): User Story: Interface for Starting the Process
- [HU002](https://github.com/Grupo-Sveacol/fe_user_validation/issues/12): User Story: Terms and Conditions Pop-up
- [HU003](https://github.com/Grupo-Sveacol/be_user_validation/issues/5): Redirection to KYC Didit
- [HU004](https://github.com/Grupo-Sveacol/be_user_validation/issues/4): Feedback from Didit Result
- [HU007](https://github.com/Grupo-Sveacol/be_user_validation/issues/3): Decide Whether Data is Correct
- [HU011](https://github.com/Grupo-Sveacol/fe_user_validation/issues/13): Support Contact Option for Rejected Users
- [HU012](https://github.com/Grupo-Sveacol/be_user_validation/issues/1): Save the Collected Data
- [HU013](https://github.com/Grupo-Sveacol/fe_user_validation/issues/11): Option to Return to Home Page

### Completed Stories
In this sprint, we managed to complete all of the User Stories we planned from the beginning. Below you will see the link to testing evidence for each and every one of the User Stories that were completed for this sprint.

### User Story Testing
- **Test case 1**: [User story HU001](https://github.com/Max-Bustamante69/Pagui-wiki/wiki/User-story-test#user-story-hu001)
- **Test case 2**: [User story HU002](https://github.com/Max-Bustamante69/Pagui-wiki/wiki/User-story-test#user-story-hu002)
- **Test case 3**: [User story HU003](https://github.com/Max-Bustamante69/Pagui-wiki/wiki/User-story-test#user-story-hu003)
- **Test case 4**: [User story HU004](https://github.com/Max-Bustamante69/Pagui-wiki/wiki/User-story-test#user-story-hu004)
- **Test case 7**: [User story HU007](https://github.com/Max-Bustamante69/Pagui-wiki/wiki/User-story-test#user-story-hu007)
- **Test case 11**: [User story HU0011](https://github.com/Max-Bustamante69/Pagui-wiki/wiki/User-story-test#user-story-hu0011)
- **Test case 12**: [User story HU0012](https://github.com/Max-Bustamante69/Pagui-wiki/wiki/User-story-test#user-story-hu0012)
- **Test case 13**: [User story HU0013](https://github.com/Max-Bustamante69/Pagui-wiki/wiki/User-story-test#user-story-hu0013)

### Incomplete Stories
As stated above, there were no missing User Stories for this sprint; we are all up to date :)

# Prototype Update

## Updated Views

# Usability Testing

We worked on another type of usability testing. Based on the test cases that were successfully completed for this sprint, we conducted a value test for each view of the project. These were the results provided by the LightHouse tool.

## 1 environment.
![image](https://github.com/user-attachments/assets/efa7a54c-9404-4fa2-ac11-93f8e91e0766)
## 2 environment.
![image](https://github.com/user-attachments/assets/22de64e6-f842-4961-a9d1-d1eda5c969d6)


## Static Analysis Results

### Code Quality Report
Full ZIP report available in ['here'](https://github.com/Max-Bustamante69/Pagui-wiki/tree/91db0d4d99d904a4384544b6778a852462bdba16/Qualitytest)

### Code Analysis

### Tools Used  
- SonarQube 

### Analysis Results  
![](https://github.com/Max-Bustamante69/Pagui-wiki/blob/91db0d4d99d904a4384544b6778a852462bdba16/Qualitytest/Quty1.png)

### Actions to Take  
* It is recommended to thoroughly verify HTTP protocols and ensure they are properly configured. Additionally, development protocols should be correctly disabled before the official release.

## Analysis Details  
![](https://github.com/Max-Bustamante69/Pagui-wiki/blob/91db0d4d99d904a4384544b6778a852462bdba16/Qualitytest/Quty2.png)

![](https://github.com/Max-Bustamante69/Pagui-wiki/blob/91db0d4d99d904a4384544b6778a852462bdba16/Qualitytest/Quty3.png)

![](https://github.com/Max-Bustamante69/Pagui-wiki/blob/91db0d4d99d904a4384544b6778a852462bdba16/Qualitytest/Quty4.png)

## Updated Backlog
The following is the current state of the backlog, the following sprints will be covering the last 4 User Stories for the fully functional app result.
The US that are inside the Backlog will be covered in sprint 3, and the ones in the Ready state will be covered in sprint 2.
![image](https://github.com/user-attachments/assets/584b854e-1639-4f46-ba16-3207e50ae7de)

## Conclusions and Next Steps
- **Sprint Conclusions:** [Summary of what was learned during the sprint]  
  During this Sprint, we had the first version of the functional prototype, achieving a connection with the Didit API, and establishing a connection with a Webhook that connects to Cloudflare Tunnel. In the development of this prototype, we learned about managing tunnels that provide remote access to the application, as well as the webhook to which Didit will connect. From the frontend perspective, it is worth highlighting the implementation of changes to connect with the API.
- **Next Steps:** [Actions to be taken in the next sprint]  
  For the next Sprint, we will focus on connecting the API of tusdatos.co, as well as fully implementing the frontend with the backend.

---

## Change Log
- **Version 1.0:** [Date] - Creation of the template.
- **Version 1.1:** [Date] - Update of sections and content.
