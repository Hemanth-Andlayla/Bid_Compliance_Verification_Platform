# AI-Powered Bid Compliance Verification Platform

An AI-assisted platform for streamlining bidder document processing,
tender-specific compliance checking, cross-document verification, and
external verification for government-style procurement workflows.

> **AI is used for decision support. The procurement officer remains the
> final decision-maker.**

## Overview

Government procurement requires officers to review bidder documents,
check tender-specific requirements, compare information across
documents, and verify identifiers such as PAN, GSTIN, and Udyam
registration.

This project brings these activities into a centralized workflow.

``` text
Bid Submission
      ↓
Document Processing / OCR
      ↓
AI Structured Extraction
      ↓
 ┌───────────────┬────────────────────┬──────────────────────┐
 │ Compliance    │ Cross-Verification │ External Verification│
 │ Check         │                    │ PAN / GST / Udyam   │
 └───────────────┴────────────────────┴──────────────────────┘
      ↓
AI Summary & Recommendation
      ↓
Officer Review
      ↓
Final Decision
```

## Key Features

-   Bidder and officer portals
-   Tender creation and tender-specific requirements
-   Bid submission with document uploads
-   OCR and document text extraction
-   AI-based structured field extraction
-   Tender-specific compliance checking
-   Cross-document bidder information verification
-   PAN, GST and Udyam verification
-   Centralized verification results
-   AI-generated bid summary and recommendation
-   Risk-oriented review information
-   Officer-controlled final decision
-   Persistent storage of bid and verification results
-   Background bid processing

## Architecture

``` text
React Frontend
      │
      │ REST APIs
      ▼
Spring Boot Backend
      │
      ├──────────────► MySQL
      │
      ├──────────────► Keycloak / OAuth 2.0 / OIDC
      │
      ├──────────────► Document Extraction Service
      │                    │
      │                    └── Tesseract / PyMuPDF
      │
      └──────────────► Gemini API
                           │
                           ├── Structured Extraction
                           └── AI Summary

After structured extraction:

       ┌───────────────┬────────────────────┬──────────────────┐
       ▼               ▼                    ▼
  Compliance      Cross-Verification   PAN/GST/Udyam
     Check             Engine            Verification
       └───────────────┴────────────────────┴──────────────────┘
                              │
                              ▼
                         AI Summary
                              │
                              ▼
                       Officer Decision
```

## Main Components

### Frontend

**React + Vite + Tailwind CSS**

Provides bidder and officer dashboards, tender management, bid
submission, document upload, verification results and AI-assisted
review.

### Main Backend

**Java + Spring Boot**

Handles users, tenders, bids, documents, compliance results,
cross-verification results, verification results, AI summaries, officer
decisions and audit information.

### Document Processing

**Python + FastAPI + Tesseract + PyMuPDF**

Extracts machine-readable text from uploaded documents and sends the
extracted content to the AI extraction layer.

### AI

**Gemini API**

Used for: 1. Converting extracted document text into structured fields.
2. Generating an AI-assisted summary of compliance and verification
results.

AI is not the final authority for procurement decisions.

### Verification Service

A separate Spring Boot service currently supports: - PAN verification -
GST verification - Udyam verification

Mock verification records are used where authenticated official APIs are
unavailable for the prototype.

## Processing Flow

1.  Bidder submits a bid and required documents.
2.  Documents are stored.
3.  OCR/text extraction is performed.
4.  Gemini converts the extracted text into structured fields.
5.  Compliance checking is performed against tender requirements.
6.  Cross-verification compares bidder information across documents.
7.  PAN/GST/Udyam information is checked against verification records.
8.  Results are stored.
9.  Gemini generates a consolidated AI summary and recommendation.
10. The procurement officer reviews the evidence.
11. The officer makes the final decision.

The three verification branches are designed to run independently after
structured extraction.

## Verification Logic

### Compliance

Checks whether the bidder satisfies the requirements of the specific
tender.

### Cross-Verification

Compares information across submitted documents, for example:

``` text
PAN name
   ↕
GST name
   ↕
Udyam name

Address
   ↕
Address
```

Differences are flagged for review and are not automatically treated as
fraud.

### External Verification

Checks submitted identifiers and relevant bidder information against an
available verification record.

## AI Document Extraction

Example structured output:

``` json
{
  "document_type": "PAN",
  "fields": {
    "name": "Example Company",
    "pan": "ABCDE1234F"
  }
}
```

The extraction prompt instructs the model to extract only required
information, avoid inventing values, and return `null` when information
is unavailable.

## Security

The application uses OAuth 2.0 / OpenID Connect with Keycloak for
authentication and Spring Security for protected backend access.

## Database

The main application uses MySQL with tables for:

``` text
users
tenders
tender_requirements
bids
bidder_details
documents
document_extractions
compliance_results
cross_verification_results
cross_verification_checks
verification_results
ai_summaries
officer_decisions
audit_logs
```

## Technology Stack

  Area                  Technology
  --------------------- ------------------------------------------------------
  Frontend              React, Vite, Tailwind CSS
  API Communication     Axios / REST
  Backend               Java, Spring Boot
  Security              Spring Security, OAuth 2.0, OpenID Connect, Keycloak
  Database              MySQL
  Document Processing   Python, FastAPI
  OCR                   Tesseract
  PDF Processing        PyMuPDF
  AI                    Gemini API
  Build Tool            Maven
  Version Control       Git, GitHub
  Containerization      Docker

## Running Locally

### Main Backend

``` bash
cd Backend
./mvnw spring-boot:run
```

### Verification Service

``` bash
cd verificationService
./mvnw spring-boot:run
```

### Frontend

``` bash
cd Frontend
npm install
npm run dev
```

### Document Extraction Service

``` bash
cd document-extraction
# Start the FastAPI application using the project configuration
```


**Never commit API keys, passwords, tokens or other secrets to GitHub.**

## Project Structure

``` text
MP/
├── Frontend/
├── Backend/
├── document-extraction/
├── verificationService/
└── keycloak/
```

## Current Limitations

-   Authenticated official government APIs are not available for all
    required services in the current prototype.
-   Mock verification sources are used where necessary.
-   OCR quality can vary for low-quality or complex scanned documents.
-   Current implementation focuses on selected document types such as
    PAN, GST and Udyam.
-   External AI services can have request and quota limits.

## Future Scope

-   Integrate authenticated official government APIs and authorized
    connectors.
-   Expand support for additional procurement documents.
-   Improve multilingual OCR.
-   Improve entity matching for name and address variations.
-   Add advanced risk scoring and analytics.
-   Improve explainability of AI recommendations.
-   Scale the platform for high-volume procurement workflows.
-   Add stronger monitoring and audit controls.

## Key Design Principle

> **AI assists the officer; AI does not replace the officer.**

The platform is designed as an evidence-driven, human-in-the-loop
decision-support system.

## THANK YOU
