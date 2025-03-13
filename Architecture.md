# BACKEND BASE DOCUMENT

## Revision: 1.0

### CHANGE HISTORY

| Date       | Description            | Created by                     | Revision |
|------------|------------------------|--------------------------------|----------|
| 11-02-2025    | Document creation      | Johan Esteban Mesa, Santiago Henao, Juan Manuel Garzon | 1.0      |

---

# CONTENTS

## 1. SCOPE

The system will provide an automated process for identity validation and background verification for companies wishing to become clients of Pagui. It will integrate external services such as **Didit.me** for KYC validation and **TusDatos.co** for background checks. The system's scalability and modularity will be ensured through an **MVC-based architecture**.

---

## 2. TECHNOLOGIES USED

- **Programming Languages:** JavaScript, Python
- **Backend Framework:** Django Rest Framework (DRF) for building RESTful APIs.
- **Frontend Framework:** React for user interaction and data input.
- **Database:** PostgreSQL for structured data storage.
- **External Services:**
  - **Didit.me** for identity verification (KYC).
  - **TusDatos.co** for background checks.
- **Cloud Deployment:** Azure.
- **Authentication & Authorization:** JWT with Django Rest Framework Simple JWT.

---

## 3. ARCHITECTURAL AND STRUCTURAL ASPECTS

### **Application Type:**
- Web / Mobile

### **Architectural Style:**
- **Model-View-Controller (MVC)**

MVC provides a modular, scalable, and secure architecture that effectively integrates external APIs like **Didit.me** and **TusDatos.co**. By separating data logic, presentation, and application control, MVC ensures an organized and maintainable structure where changes in one layer do not directly affect others.

### **Technical Aspects**
- Database managed in **PostgreSQL**.
- Integration with **Didit.me** for identity validation.
- Integration with **TusDatos.co** for background checks.
- Hosting and deployment on **Azure**.

### **Project Structure**

```bash
KYC_PROJECT/
│── .pytest_cache/
│── .vscode/
│   ├── settings.json
│── kyc/
│   ├── _pycache_/
│   ├── migrations/
│   │   ├── _pycache_/
│   │   ├── _init_.py
│   │   ├── 0001_initial.py
│   ├── templates/kyc/
│   │   ├── test.html
│   ├── utils/
│   │   ├── _pycache_/
│   │   ├── didit_client.py
│   │   ├── _init_.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   ├── views.py
│── KYC_Project/
│   ├── _pycache_/
│   ├── _init_.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│── .env
│── .gitignore
│── curl.md
│── manage.py
│── README.md
│── requirements.txt
```

---

## 4. LOGICAL VIEW - CLASS DIAGRAM

A detailed class diagram will be presented, illustrating the relationships between key software components, including user models, validations, integration services, and data flow.

![Imagen de WhatsApp 2025-03-13 a las 15 04 09_54886a25](https://github.com/user-attachments/assets/d3dc0aea-813c-4423-8cdf-25d567fb154e)



---

## 5. LOGICAL VIEW - ENTITY-RELATIONSHIP DIAGRAM (DATA MODEL)

An entity-relationship diagram will be included to represent the database structure, relationships, and key constraints.


![Imagen de WhatsApp 2025-03-12 a las 21 21 42_c42f4399](https://github.com/user-attachments/assets/ad201bb7-2b9c-4000-bffe-0f2638740dfa)


---

## 6. PHYSICAL VIEW - ARCHITECTURE MODEL (C4, COMPONENTS, DEPLOYMENT)

A system architecture model will be generated using the **C4 methodology**, providing views of the system components, their relationships, and the cloud deployment strategy.



![image](https://github.com/user-attachments/assets/64fad4b5-8f93-4474-806b-ff9409fd162b)

![image](https://github.com/user-attachments/assets/f28a3f8f-6ff9-4164-96fb-043b6ca2306f)

![image](https://github.com/user-attachments/assets/75df3c5b-b40c-4470-89e9-4c2e35f6c0f2)


---