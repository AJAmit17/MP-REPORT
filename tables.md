**ABSTRACT** (under 1000 words)

Medication non-adherence remains a major concern in healthcare worldwide, especially among patients managing long-term illnesses. Inconsistent medication use often leads to poor recovery, recurring complications, and a rise in treatment costs. To address these challenges, this paper introduces NammaMedic, a mobile health application built using React Native that focuses on improving medication adherence and real-time health monitoring. The system brings together technologies such as Android Health Connect for unified data access, Gemini Vision API for prescription analysis, and ElevenLabs voice synthesis for interactive assistance.
The application ensures both usability and privacy through features like biometric authentication, AES-256 encryption, and secure QR-based data sharing between patients and doctors. A pilot study with twenty-five participants was carried out to evaluate the app’s usability, reliability, and health impact. Findings showed that the overall medication adherence rate improved from 67.3 percent to 89.7 percent after regular use of the app. Users also recorded higher daily step counts, better hydration levels, and more consistent sleep habits. Feedback from participants reflected a high level of satisfaction with an average rating of 4.5 out of 5, particularly for the AI-powered prescription reader and persistent health widgets.
The study demonstrates that when real-time monitoring, intelligent interaction, and secure design are combined within a single platform, patient engagement and treatment outcomes can improve significantly. NammaMedic establishes a practical framework for future digital health solutions that aim to unify technology, accessibility, and privacy in everyday healthcare.


| **CONTENTS** | **Page No** |
| ----- | :---: |
| **ABSTRACT** | **I** |
| **ACKNOWLEDGEMENT** | **II** |
| **LIST OF FIGURES** | **V** |
| **LIST OF TABLES** | **VI** |
|  |  |
| **1. INTRODUCTION** | **1-8** |
| 1.1 DOMAIN INTRODUCTION | 1 |
| 1.2 PROBLEM DEFINITION | 3 |
| 1.3 OBJECTIVES | 5 |
| 1.4 SCOPE OF THE PROJECT | 7 |
|  |  |
| **2. LITERATURE SURVEY** | **9-20** |
| 2.1 MOBILE MEDICATION ADHERENCE APPLICATIONS | 9 |
| 2.2 HEALTH DATA INTEGRATION AND AI-POWERED ANALYSIS | 12 |
| 2.3 SECURITY AND WIDGET SYSTEMS | 15 |
| 2.4 EXISTING SYSTEMS COMPARISON | 18 |
|  |  |
| **3. ANALYSIS OF REVIEWED PAPERS** | **21-25** |
| 3.1 COMPARATIVE ANALYSIS OF EXISTING SOLUTIONS | 21 |
| 3.2 GAP IDENTIFICATION AND PROPOSED IMPROVEMENTS | 23 |
|  |  |
| **4. REQUIREMENT ANALYSIS** | **26-34** |
| 4.1 FUNCTIONAL REQUIREMENTS | 26 |
| 4.2 NON-FUNCTIONAL REQUIREMENTS | 28 |
| 4.3 DOMAIN AND UI REQUIREMENTS | 30 |
| 4.4 HARDWARE AND SOFTWARE REQUIREMENTS | 32 |
|  |  |
| **5. SYSTEM DESIGN** | **35-50** |
| 5.1 DESIGN GOALS | 35 |
| 5.2 SYSTEM ARCHITECTURE | 37 |
| 5.3 DATA FLOW ARCHITECTURE | 42 |
| 5.4 MODULE DESIGN | 46 |
| 5.5 SECURITY ARCHITECTURE | 48 |
|  |  |
| **6. IMPLEMENTATION** | **51-70** |
| 6.1 ANDROID HEALTH CONNECT INTEGRATION | 51 |
| 6.2 AI-POWERED FEATURES IMPLEMENTATION | 56 |
| 6.3 WIDGET SYSTEM IMPLEMENTATION | 62 |
| 6.4 SECURITY IMPLEMENTATION | 66 |
|  |  |
| **7. TESTING** | **71-79** |
| 7.1 UNIT TESTING | 71 |
| 7.2 INTEGRATION TESTING | 73 |
| 7.3 PERFORMANCE TESTING | 75 |
| 7.4 SECURITY TESTING | 77 |
|  |  |
| **8. RESULTS AND DISCUSSION** | **80-85** |
| 8.1 PILOT STUDY RESULTS | 80 |
| 8.2 PERFORMANCE ANALYSIS | 83 |
|  |  |
| **9. CONCLUSION AND FUTURE SCOPE** | **86-88** |
|  |  |
| **BIBLIOGRAPHY** | **89** |

---

## **LIST OF FIGURES**

| **Figure No** | **Figure Description** | **Page No** |
| ----- | ----- | :---: |
| 1.1 | Global Impact of Medication Non-Adherence Statistics | 2 |
| 1.2 | mHealth Application Market Growth Projection | 4 |
| 2.1 | Comparison of Cross-Platform Mobile Development Frameworks | 10 |
| 2.2 | Android Health Connect Architecture Overview | 13 |
| 2.3 | AI Medical Document Analysis Workflow | 16 |
| 3.1 | Feature Comparison Matrix of Existing mHealth Applications | 22 |
| 4.1 | Use Case Diagram - Medication Management | 27 |
| 4.2 | Use Case Diagram - Health Data Integration | 29 |
| 4.3 | Use Case Diagram - AI Medical Assistant | 31 |
| 5.1 | Enhanced System Architecture of Namma Medic | 38 |
| 5.2 | Layered Architecture Design Pattern | 40 |
| 5.3 | Data Flow Architecture Diagram | 43 |
| 5.4 | Health Data Synchronization Workflow | 45 |
| 5.5 | Security Architecture - Encryption and Authentication Flow | 49 |
| 5.6 | Navigation and Routing Structure | 51 |
| 5.7 | Widget System Architecture Diagram | 52 |
| 5.8 | User Flow Diagram - Medication Management | 54 |
| 5.9 | User Flow Diagram - Health Data Integration | 55 |
| 5.10 | User Flow Diagram - AI Doctor Interaction | 56 |
| 5.11 | User Flow Diagram - Secure Data Sharing | 57 |
| 6.1 | Android Health Provider Class Implementation Structure | 52 |
| 6.2 | Gemini Vision API Integration Workflow | 57 |
| 6.3 | Prescription Analysis Pipeline | 59 |
| 6.4 | Widget Update Service Architecture | 63 |
| 6.5 | QR Code Generation and Validation Flow | 67 |
| 7.1 | Test Coverage Distribution Across Modules | 72 |
| 7.2 | Integration Test Scenarios and Results | 74 |
| 7.3 | Performance Benchmarking Results | 76 |
| 8.1 | Medication Adherence Improvement Over Study Period | 81 |
| 8.2 | Feature Adoption Rates Among Participants | 82 |
| 8.3 | User Satisfaction Ratings Across Features | 84 |
| 8.4 | Health Metrics Improvement Visualization | 85 |
| 8.5 | Weekly Adherence Rate Trend Analysis | 86 |
| 8.6 | Performance Benchmarking Results Visualization | 87 |
| 8.7 | Comparative Analysis with Existing Solutions | 88 |
| 8.8 | Security Testing Results | 89 |

---

## **LIST OF TABLES**

| **Table No** | **Table Description** | **Page No** |
| ----- | ----- | :---: |
| 1.1 | Statistics on Medication Non-Adherence Impact | 3 |
| 1.2 | Comparison of Traditional vs Digital Medication Management | 6 |
| 2.1 | React Native Core Technology Stack | 11 |
| 2.2 | Health Data Integration Technologies Comparison | 14 |
| 2.3 | AI Service Providers Feature Comparison | 17 |
| 2.4 | Existing mHealth Applications Feature Matrix | 19 |
| 2.5 | Technology Stack - Core Framework and Libraries | 20 |
| 2.6 | Technology Stack - Health and Medical Integration | 21 |
| 2.7 | Technology Stack - Data Management and Security | 22 |
| 2.8 | Technology Stack - Device Integration and Features | 23 |
| 2.9 | Technology Stack - Visualization and UX Components | 24 |
| 3.1 | Comparative Analysis of Reviewed Research Papers | 22 |
| 3.2 | Gap Analysis and Proposed Solutions | 24 |
| 4.1 | Functional Requirements Specification | 27 |
| 4.2 | Non-Functional Requirements Specification | 29 |
| 4.3 | Software and Framework Requirements | 33 |
| 4.4 | Hardware Requirements Specification | 34 |
| 5.1 | Core System Modules and Responsibilities | 41 |
| 5.2 | Data Storage Strategy and Key Conventions | 44 |
| 5.3 | Module Communication Interfaces | 47 |
| 5.4 | Security Mechanisms and Implementation Details | 50 |
| 6.1 | Android Health Connect Permission Requirements | 53 |
| 6.2 | Health Data Types and API Mappings | 55 |
| 6.3 | Gemini AI Prompt Engineering Strategies | 58 |
| 6.4 | ElevenLabs Voice Synthesis Configuration | 61 |
| 6.5 | Widget Configuration Parameters | 64 |
| 6.6 | Encryption Algorithms and Key Management | 68 |
| 7.1 | Unit Test Cases and Coverage Metrics | 72 |
| 7.2 | Integration Test Scenarios | 74 |
| 7.3 | Performance Benchmark Results | 76 |
| 7.4 | Security Testing Results and Compliance | 78 |
| 8.1 | Pilot Study Participant Demographics | 81 |
| 8.2 | Medication Adherence Improvements | 82 |
| 8.3 | Feature Adoption and Usage Metrics | 84 |
| 8.4 | Health Metrics and Lifestyle Improvements | 85 |
| 8.5 | Technical Performance Metrics Summary | 86 |
| 8.6 | User Satisfaction and Experience Metrics | 87 |
| 8.7 | Competitive Feature Comparison | 88 |
| 8.8 | Security Testing Results and Compliance | 89 |
