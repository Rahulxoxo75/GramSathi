# GramSathi — Implementation To-Do Checklist

Based on [phase 1 final report.pdf](file:///D:/epics/phase%201%20final%20report.pdf), Phase I covered problem definition, literature review, system architecture, and module planning. Below is the actionable to-do checklist to build, integrate, and test **GramSathi** in the next phase.

---

## 1. Project Setup & Repository Structure
- [ ] Initialize Git repository and GitHub remote for team collaboration.
- [ ] Set up backend project structure with **Python** and **FastAPI**.
- [ ] Set up frontend project structure with **React.js** and **CSS**.
- [ ] Configure environment/dependency management (`requirements.txt` / `pyproject.toml`, `package.json`).
- [ ] Set up **Pytest** for backend unit and integration testing.

---

## 2. Database Design & Setup (SQLite + SQLAlchemy)
- [ ] Configure **SQLite** database connection and **SQLAlchemy** ORM models.
- [ ] Implement the 8 relational tables with primary/foreign keys:
  - [ ] `USERS` (`user_id`, `name`, `email`, `password_hash`)
  - [ ] `USER_PROFILES` (`profile_id`, `user_id` FK, `age`, `location`, `occupation`, `income`, educational details)
  - [ ] `SCHEMES` (`scheme_id`, `name`, `level`, `department`, `description`, `benefits`, `application_url`, category)
  - [ ] `ELIGIBILITY_RULES` (`rule_id`, `scheme_id` FK, `field`, `operator`, `expected_value`, `explanation`)
  - [ ] `REQUIRED_DOCUMENTS` (`document_id`, `scheme_id` FK, `document_name`, `requirement_type`)
  - [ ] `SCHEME_SOURCES` (`source_id`, `scheme_id` FK, `source_url`, `verification_date`, `verification_status`)
  - [ ] `UPLOADED_DOCUMENTS` (`upload_id`, `user_id` FK, `file_name`, `extracted_text`, `upload_date`)
  - [ ] `FEEDBACK` (`feedback_id`, `user_id` FK, `rating`, `comments`, `created_at`)
- [ ] Add database seed/migration scripts.

---

## 3. Dataset Collection & Source Verification
- [ ] Collect **20–30** Central Government and Madhya Pradesh State Government schemes from official portals:
  - [ ] MyScheme Portal (`myscheme.gov.in`)
  - [ ] National Portal of India (`india.gov.in`)
  - [ ] Open Government Data Platform India (`data.gov.in`)
  - [ ] MP CM Helpline Scheme Dashboard, MP Scholarship Portal, MP Dept. of Social Justice & Empowerment
- [ ] Structure each scheme's description, benefits, categories, department, and official application URL.
- [ ] Define structured eligibility rules (`field`, `operator`, `expected_value`, `explanation`) per scheme.
- [ ] Compile verified required document lists per scheme.
- [ ] Collect official scheme guideline PDFs for the RAG knowledge base.
- [ ] Record `source_url`, `verification_date`, and `verification_status` for every scheme.

---

## 4. Backend API & Core Services
- [ ] Implement user registration and authentication (hashed passwords).
- [ ] Implement user profile CRUD endpoints (age, location, occupation, income, education).
- [ ] Implement scheme retrieval and filtering endpoints.
- [ ] Implement document checklist endpoint (by `scheme_id`).
- [ ] Implement feedback submission and aggregate analytics endpoints (protecting personal details).
- [ ] Implement Admin Dashboard endpoints for managing schemes, rules, documents, and source verification status/dates.
- [ ] Wire FastAPI endpoints to AI/NLP, eligibility, and document intelligence modules.

---

## 5. Module Implementation

### 5.1 Smart Government Scheme Discovery
- [ ] Implement keyword-based search over scheme records.
- [ ] Generate vector embeddings for scheme descriptions using **Sentence Transformers**.
- [ ] Build and persist **FAISS** vector index for similarity search.
- [ ] Implement natural-language semantic query endpoint combining keyword + semantic retrieval.

### 5.2 Explainable Eligibility Assessment Engine
- [ ] Build deterministic Python rule engine reading `ELIGIBILITY_RULES`.
- [ ] Evaluate user profile fields against conditions and classify each criterion as:
  - [ ] `MATCH` (condition satisfied)
  - [ ] `NOT_MATCH` (condition not satisfied)
  - [ ] `UNKNOWN` (missing or insufficient user information)
- [ ] Return clear human-readable explanations and list missing details needed for `UNKNOWN` criteria.

### 5.3 Document Intelligence & OCR
- [ ] Implement file upload validation (PDF and image formats).
- [ ] Implement format detection (digital PDF vs. scanned PDF/image).
- [ ] Integrate **PyMuPDF** for text extraction from digitally generated PDFs.
- [ ] Integrate **Tesseract OCR** for text recognition from scanned PDFs and images.
- [ ] Organize extracted text and store metadata/text in `UPLOADED_DOCUMENTS` with access controls.
- [ ] Support user review/correction of extracted details and display disclaimer that OCR is not official verification.

### 5.4 RAG-Based AI Scheme Assistant
- [ ] Extract text from official scheme guideline PDFs and chunk passages.
- [ ] Generate embeddings and store guideline chunks in vector storage.
- [ ] Implement retrieval pipeline for user questions.
- [ ] Generate source-grounded answers with source references.
- [ ] Implement strict fallback: state when supporting information is unavailable rather than generating unsupported claims.

### 5.5 Multilingual Support
- [ ] Implement **English** and **Hindi** UI and content support.
- [ ] Evaluate/integrate **IndicTrans2** for translation where needed.
- [ ] Verify translated eligibility conditions and technical terms so official meaning is preserved.

---

## 6. Frontend & User Interface
- [ ] Build responsive layout and styling in **React.js** and **CSS**.
- [ ] Build pages/views:
  - [ ] Home / Scheme Discovery (keyword + natural-language search, results list)
  - [ ] User Registration, Login & Profile Form
  - [ ] Scheme Detail Page (benefits, official portal link, preliminary guidance disclaimer)
  - [ ] Eligibility Assessment View (`MATCH` / `NOT_MATCH` / `UNKNOWN` badges + explanations + missing info prompts)
  - [ ] Document Checklist View
  - [ ] Document Upload & OCR Review/Correction View
  - [ ] RAG AI Scheme Assistant Chat View (with source references)
  - [ ] English / Hindi Language Switcher
  - [ ] Admin Dashboard (scheme & source verification management)
  - [ ] Feedback & Aggregate Analytics View

---

## 7. Testing, Integration & Verification
- [ ] Write **Pytest** unit tests for eligibility rule operators and `MATCH`/`NOT_MATCH`/`UNKNOWN` edge cases.
- [ ] Test PyMuPDF and Tesseract OCR extraction on sample digital PDFs, scanned PDFs, and images.
- [ ] Evaluate semantic search relevance and RAG answer grounding/citations.
- [ ] Perform end-to-end integration testing between React frontend and FastAPI backend.
- [ ] Conduct usability, accessibility, and performance testing across English and Hindi flows.
