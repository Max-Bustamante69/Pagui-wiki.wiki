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

# Section 2. Background Exploration and Similar Applications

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

# Section 3. Technologies Used

- **Language:** English
- **Front-end:** React
- **Back-end:** Django
- **Database:** PostgreSQL
- **Cloud:** Azure
- **Project Management:** GitHub Projects
