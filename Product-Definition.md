# Section 1. Project Overview

## 1.1 Problem Description and Software Solution

**Problem:** Manual and repetitive tasks in document and background verification for company clients create a bottleneck when onboarding new clients.

**Solution:** A user validation system integrating KYC verification with Didit.me and automated background detection with the provider TusDatos.co.

## 1.2 Contributors and Roles

| **Name**              | **Contact**                | **Role**                           |
|-----------------------|---------------------------|------------------------------------|
| David Alonzo Alzate  | david@pagui.co            | Product Owner                     |
| Maximiliano Bustamante | mbustamang@eafit.edu.co   | Scrum Master                      |
| Valeria Hornung      | vvhornung@eafit.edu.co    | Developer - Front-end & Mockups   |
| Ceyni Beltrán        | cpbeltranh@eafit.edu.co   | Developer - Front-end & Testing   |
| Johan Esteban Mesa   | jemesav@eafit.edu.co      | Developer - Infrastructure        |
| Santiago Henao Ramírez | shenaor4@eafit.edu.co    | Developer - Backend               |
| Juan Manuel Garzón   | jmgarzonv@eafit.edu.co    | DevOps                            |

## 1.3 Target Audience and Context

Companies wishing to become new clients of Pagui will undergo an automated validation system for document and background verification.

## 1.4 Interaction Process

**Flow:**

1. **Invitation to action** →
2. **KYC validation** with a third party (external URL)
   - **3.1 Rejected** → We’re sorry (restart flow)
   - **3.2 Accepted** → User feedback on collected data
   - **4.1 Rejected** → We’re sorry (contact support)
   - **4.2 Accepted** → Connect to the TusDatos.co API for verification and background storage
3. **Interaction closure** (farewell)

![image](https://github.com/user-attachments/assets/e2bcfefb-104d-4c6f-9256-9520dc9446d2)

## 1.5 Glossary

| **Term**          | **Definition** |
|------------------|--------------|
| **KYC (Know Your Customer)** | A verification process used by financial institutions and businesses to confirm the identity of their clients. |
| **Didit.me** | Third-party provider for identity verification, ensuring users and their documents match. |
| **TusDatos.co** | Background check provider that verifies users' legal and financial records. |
| **Pagui** | The system implementing automated KYC and background checks for onboarding clients. |
| **Scrum Master** | The team member responsible for ensuring Agile methodologies are followed. |
| **DevOps** | A role focused on automating deployment, integration, and infrastructure management. |
| **Django** | The web framework used for the backend of the system. |
| **React** | The front-end library used for building the user interface. |
| **PostgreSQL** | The database management system used for storing user data. |
| **Azure** | The cloud service provider for hosting and computing resources. |


# Section 2. Needs Determination  

For the requirements elicitation process, we conducted multiple sessions using different techniques to gather insights from stakeholders.  

---

## Session #1, 06/02/2025  

**Technical Description Used:** Interview  
**Record (Evidence):** Excalidraw Screenshots
**Conflicts Presented:** None  
**Topic Discussed in the Session:** In-depth Contextualization of the Application  
**Participants in the Session:** All project members  

![image](https://github.com/user-attachments/assets/f0b6c520-08cf-413c-bcec-a41bd35d3fdb)
![image](https://github.com/user-attachments/assets/afa2cc90-9765-41e0-81d6-3288dd139730)
![image](https://github.com/user-attachments/assets/f0decf1f-e4ec-4b23-b2e8-0decbba449fe)
![image](https://github.com/user-attachments/assets/67fd920a-3de8-4096-a77b-663853f18644)
![image](https://github.com/user-attachments/assets/40842821-9b7c-48be-bb9f-71c63cd19478)


---

## Session #2, 10/02/2025  

**Technical Description Used:** Brainstorming (SAFARI Method)  
**Record (Evidence):** Notes and Miro Board Screenshots  
**Conflicts Presented:**  
- Difficulty in aligning different perspectives on the main user flow.  
- Some disagreements regarding the most critical features for the MVP.  

**Topic Discussed in the Session:** Identification of key functionalities and user experience flow.  
**Participants in the Session:**  
- Maximiliano Bustamante  
- Valeria Hornung  
- Ceyni Beltrán  
- Santiago Henao Ramírez  

![image](https://github.com/user-attachments/assets/8ba5390e-b22b-4a30-98b1-8028d4d23693)


---

## 2.1 Examples of Registration Flows

| Nubank | Nequi | Mercado Libre |
|--------|-------|---------------|
| [Nubank](https://nu.com.co/) | [Nequi](https://www.nequi.com.co/) | [Mercado Libre](https://www.mercadolibre.com/) |
| ![Nubank UI](https://nu.com.co/_next/static/images/33877d16207bf28c94a0f5883c8f7323-WhatIsNuPlaca.png) | ![Nequi UI](https://ayuda.nequi.com.co/hc/article_attachments/24301634946829) | ![Mercado Libre UI](https://http2.mlstatic.com/storage/developers-site-cms-admin/CDV_ML/279000731583-210607-mla-mcl-como-validar-la-identidad-de-tu-empresa-paso-a-paso-card-01.png) |
| Nubank is a digital bank that offers financial services such as credit cards, savings accounts, insurance, and loans. | Nequi is a Colombian digital wallet and financial platform that enables banking transactions from a smartphone. | Mercado Libre is a leading e-commerce platform in Latin America that allows users to buy, sell, and pay for products and services online. It verifies users through identity documents and facial recognition for security and fraud prevention. |

## 2.2 Potential KYC Providers

- **Regula**
- **Jumio**
- **Incode**

## 2.3 Background Check Companies

- **TusDatos.co**

# Section 3. User Story Mapping and Product Backlog

## 3.1 Story Mapping

**User Story Mapping for the Application:**  
![image](https://github.com/user-attachments/assets/bf156c25-faa0-42d7-ab68-2864a0b51c40)


## 3.2 Product Backlog

**Product Backlog with User Stories:**  
![image](https://github.com/user-attachments/assets/f8996b58-e430-4e20-b47d-5174473a8cc2)

# Section 4. Sprint Backlog

**Sprint Backlog for the First Sprint:**  

### SPRINT 1:
![image](https://github.com/user-attachments/assets/54939f80-2fce-41fe-8c79-d901130541a5)

### SPRINT 2:
![image](https://github.com/user-attachments/assets/197f9110-c2cb-40bc-85a0-cd505f82bf9a)


Each User Story contains:
- **Acceptance Criteria**
- **Assigned Developer**
- **Specific Tasks to Complete the Story**

# Section 5. Prototypes/Mockups

For each process identified, the corresponding screen design is provided.

### Welcome
![image](https://github.com/user-attachments/assets/3638633b-010a-4b24-8042-c411eaab4c16)

### Terms & Conditions
![image](https://github.com/user-attachments/assets/896727e3-c274-43ef-ac9b-f480a91dd5e6)

### Data form
![image](https://github.com/user-attachments/assets/9c930d3e-6ee8-4331-a9d9-921745639075)


### Data form Results
![image](https://github.com/user-attachments/assets/5f7ca82f-14de-4ccf-a12b-b81244db698b)

### Success - variant 1
![image](https://github.com/user-attachments/assets/4e5c2dfc-70c6-4349-8127-528b5ff80228)

### Success - variant 2
![image](https://github.com/user-attachments/assets/360fc6c1-2eb9-4384-9c2c-48c57ccbfc2e)


### Error
![image](https://github.com/user-attachments/assets/1e65b99a-43b3-4291-9f35-4a1e8dc2beab)



# Section 6. Prototype Acceptance Testing

The first four columns are completed based on the defined User Stories. The last three columns will be filled in by the stakeholders during validation.

### User Stories containing all acceptance criteria / testing cases
https://docs.google.com/spreadsheets/d/1nNZyC1btNK8uTLtVo79boFaXLHJO-DpT/edit?usp=sharing&ouid=116330606489822067154&rtpof=true&sd=true

### Prototype Demo
[![Prototype](https://github.com/user-attachments/assets/893665c6-88e8-4e7d-a6cc-97385fe87d5b)](https://youtu.be/r_C2nlOJ6Oo)



