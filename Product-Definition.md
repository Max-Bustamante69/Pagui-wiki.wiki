# Section 1. Project Overview

## 1.1 Problem Description and Software Solution

**Problem:** Manual and repetitive tasks in document and background verification for company clients create a bottleneck when onboarding new clients.

**Solution:** A user validation system integrating KYC verification with Didit.me and automated background detection with the provider TusDatos.co.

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


# Section 2. Background Exploration and Similar Applications

## 2.2 Background Exploration and Similar Applications

**Examples of registration flows:**
- Nequi Registration
- Lulo Registration
- Nú Registration

**Potential KYC Providers:**
- Regula
- Jumio
- Incode

**Background Check Companies:**
- TusDatos.co

# Terms

- **DIDIT** = Third-party provider to determine if the user and their documents match.
- **TUSDATOS.CO** = Third-party provider to determine the user's legal background.

# Technologies Used

- **Language:** English
- **Front-end:** React
- **Back-end:** Django
- **Database:** PostgreSQL
- **Cloud:** Azure
- **Project Management:** GitHub Projects