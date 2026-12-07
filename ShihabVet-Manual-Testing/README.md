# 🐾 ShihabVet.com – Software Quality Assurance Project

This repository contains the **Software Quality Assurance (SQA) deliverables** for the **ShihabVet.com** e-commerce platform.  
The purpose of this project is to validate the system’s **functionality, usability, and reliability** before launch through structured manual testing.

---

## 📌 Project Overview
**ShihabVet.com** is an online store for pet-related products.  
This QA project ensures that core features such as registration, login, product purchasing, cart management, address handling, account management, and admin functionalities are tested and verified.  

**Key workflows tested:**
- User Sign Up & Login  
- Buying Products  
- Shopping Cart Operations  
- Shipping Address Validation  
- Account Settings & Profile Management  
- Admin Panel – Order Search & Filters

---

## 📂 Deliverables
All documentation and artifacts are included:

1. **[Software Requirements Specification (SRS)](01_SRS_Document.pdf)**  
2. **[Test Plan](02_Test_Plan.pdf)**  
3. **[Test Cases](03_Test_Cases.pdf)**  
4. **[Bug Report](04_Bug_Report.pdf)**  
5. **[Requirement Traceability Matrix (RTM)](05_RTM.pdf)**  
6. **[Test Summary Report](06_Test_Summary_Report.pdf)**

---

## 🖥️ Test Environment
- **Device:** Asus ExpertBook 14"  
- **OS:** Windows 11 Pro  
- **Processor:** Intel i5 12th Gen  
- **RAM:** 24GB  
- **Browsers:** Chrome, Firefox  
- **Mobile:** Android Emulator (Pixel 7, Android 14)  
- **Network:** Stable Internet Connection

---

## 🛠️ Tools Used
- Microsoft Excel / Google Sheets – Test Cases, RTM  
- Microsoft Word / PDF – SRS, Test Plan, Reports  
- Manual Testing (Functional & Usability)  
- Selenium Java (Automation Testing – planned for future)  
- JMeter (Performance Testing – planned for future)

---

## ✅ Test Execution Summary
From the **Test Summary Report**:

- **Total Test Cases Executed:** 64  
- **Passed:** 47  
- **Failed:** 17  
- **Pending / Blocked:** 0  

**Pass Rate:** 73.4%  
**Fail Rate:** 26.6%  

**Module-wise Results:**  
- **Sign Up** → 82% passed  
- **Login** → 100% passed  
- **Buy Product** → 100% passed  
- **Product Cart** → 88% passed  
- **Shipping Address** → 42% passed  
- **Account Settings** → 68% passed  
- **Admin Panel (Order Filters)** → 0% passed

---

## ⚠️ Key Defects Found
From the **Bug Report**:  
- **Sign Up Issues:** Weak validation (too long/short passwords, simple-only passwords accepted).  
- **Cart Issues:** Missing **discount code field** during checkout.  
- **Shipping Address Issues:** Invalid names, numbers, and phone numbers accepted.  
- **Account Settings Issues:** Can’t update name or email properly.  
- **Reorder Malfunction:** Cancelation not possible → items auto-added to cart.  
- **Print Page Issues:** Layout broken and inconsistent.  
- **Admin Panel Issues:** **Order search filter malfunctioning**.  

---

## 📊 Requirement Traceability
The **RTM** ensures each requirement is mapped to test cases:

- **REQ-001:** User Sign Up → TC-SU-001 … TC-SU-011  
- **REQ-002:** User Login → TC-LI-001 … TC-LI-005  
- **REQ-003:** Product Purchase → TC-BP-001 … TC-BP-008  
- **REQ-004:** Cart Functionality → TC-PC-001 … TC-PC-008  
- **REQ-005:** Shipping Addresses → TC-SA-001 … TC-SA-012  
- **REQ-006:** Account Settings → TC-AS-001 … TC-AS-019  
- **REQ-007:** Admin Order Filters → TC-AP-001  

---

## 👤 Author
**Mohammad Badawi**  
📧 [mohammadadbadawi@gmail.com](mailto:mohammadadbadawi@gmail.com)  
*QA Engineer – Project Lead*

---

## 📜 License
This project is part of a **QA portfolio** and is intended for academic, training, and professional showcase purposes only.
