**CHAPTER 5**

# **SYSTEM DESIGN**

The system design chapter presents a comprehensive architectural blueprint of the NammaMedic mobile health application. This chapter establishes the technical foundation by defining design goals, illustrating the multi-layered system architecture, describing data flow mechanisms, detailing individual module designs, and presenting the security architecture that ensures patient data protection and regulatory compliance.

## **5.1 DESIGN GOALS**

The design of NammaMedic is guided by a set of fundamental goals that address both functional effectiveness and non-functional quality attributes. These goals ensure that the system delivers meaningful value to patients while maintaining high standards of security, performance, and usability.

### **5.1.1 Medication Adherence Enhancement**

The primary design goal is to improve medication adherence rates among patients managing chronic conditions. Studies indicate that approximately 50% of patients do not take medications as prescribed, leading to preventable complications and increased healthcare costs. The system addresses this through intelligent reminder mechanisms, visual progress tracking, and AI-powered medication guidance that adapts to individual patient behaviors and preferences.

The design incorporates psychological principles of behavior reinforcement through immediate feedback, streak tracking, and visual progress indicators. Notifications are designed to be non-intrusive yet persistent, with customizable snooze options that respect patient autonomy while maintaining adherence support.

### **5.1.2 Unified Health Data Access**

A critical design objective is the unification of fragmented health data from multiple sources into a single, coherent interface. Modern patients generate health data across various platforms—fitness trackers, smart scales, sleep monitors, and medical devices. NammaMedic implements the Android Health Connect API to aggregate this disparate information, providing patients with a comprehensive view of their health status without requiring manual data entry or switching between multiple applications.

The unified approach reduces cognitive load on patients, eliminates duplicate data entry, and ensures that both patients and healthcare providers have access to complete health information when making medical decisions.

### **5.1.3 Privacy and Security by Design**

Given the sensitive nature of medical information, privacy and security are not retrofitted features but fundamental design principles embedded at every architectural layer. The system implements defense-in-depth strategies with multiple security controls including biometric authentication, AES-256 encryption for data at rest, TLS 1.3 for data in transit, and time-limited access tokens for data sharing.

All AI processing occurs with explicit user consent, and personally identifiable information is never transmitted to third-party services without encryption and anonymization. The architecture complies with GDPR requirements for data protection and follows HIPAA security guidelines for healthcare applications.

### **5.1.4 Seamless User Experience**

The system prioritizes user experience through intuitive navigation, persistent health monitoring via home screen widgets, and voice-enabled interaction that reduces barriers for users with limited technical literacy or physical disabilities. The design philosophy emphasizes "calm technology" that remains in the background until needed, avoiding notification fatigue while ensuring critical health information is always accessible.

Cross-platform consistency is achieved through React Native, ensuring that users experience familiar interfaces regardless of device, while platform-specific optimizations leverage native capabilities for optimal performance.

### **5.1.5 Scalability and Extensibility**

The modular architecture is designed to accommodate future enhancements without requiring fundamental restructuring. Clear separation of concerns through layered architecture allows independent scaling of presentation, business logic, and data access layers. The abstraction of platform-specific health APIs through the `IHealthProvider` interface enables seamless integration of additional health data sources such as Apple HealthKit or third-party medical devices.

The system is architected to support horizontal scaling as user base grows, with stateless service design and efficient caching mechanisms that minimize redundant API calls and optimize battery consumption on mobile devices.

## **5.2 SYSTEM ARCHITECTURE**

The NammaMedic system follows a layered architecture pattern that separates concerns and promotes maintainability, testability, and scalability. This multi-tier design ensures that changes to one layer do not cascade into others, facilitating independent development and testing of system components.

### **5.2.1 Architectural Overview**

The system architecture consists of four primary layers: the Presentation Layer, Business Logic Layer, Data Access Layer, and External Services Layer. Each layer has distinct responsibilities and communicates through well-defined interfaces.

```mermaid
graph TB
    subgraph "Mobile Application Layer"
        UI[User Interface<br/>React Native + Expo]
        NAV[Navigation<br/>Expo Router]
        TABS[Tab Navigation<br/>Home, Health, Doctor, Profile]
    end
    
    subgraph "Business Logic Layer"
        MED[Medication Manager]
        HEALTH[Health Data Manager]
        AI[AI Services]
        SEC[Security Manager]
    end
    
    subgraph "Data Layer"
        ASYNC[AsyncStorage<br/>Medications, Profile]
        SECURE[SecureStore<br/>API Keys]
        HC[Health Connect<br/>Health Metrics]
    end
    
    subgraph "External Services"
        GEMINI[Google Gemini AI<br/>Prescription OCR]
        ELEVEN[ElevenLabs<br/>Voice Synthesis]
        WEBHOOK[Healthcare Provider<br/>Data Sharing]
    end
    
    UI --> NAV
    NAV --> TABS
    TABS --> MED
    TABS --> HEALTH
    TABS --> AI
    TABS --> SEC
    
    MED --> ASYNC
    HEALTH --> HC
    AI --> SECURE
    SEC --> SECURE
    
    AI --> GEMINI
    AI --> ELEVEN
    SEC --> WEBHOOK
```

**Figure 5.1: Enhanced System Architecture of Namma Medic**

The architecture implements the Model-View-Controller (MVC) pattern adapted for React Native's component-based paradigm. The Presentation Layer corresponds to Views, the Business Logic Layer acts as Controllers, and the Data Access Layer manages Models and persistent storage.

### **5.2.2 Presentation Layer**

The Presentation Layer encompasses all user-facing components built with React Native and Expo SDK. This layer is responsible for rendering UI elements, capturing user input, and presenting data in accessible formats. Components are organized using Expo Router's file-based routing system, which provides intuitive navigation structure and automatic deep linking.

The layer implements responsive design principles that adapt layouts based on screen dimensions and device capabilities. UI components follow Material Design guidelines for Android consistency while maintaining cross-platform compatibility. The presentation layer communicates with the business logic layer exclusively through React hooks, ensuring unidirectional data flow and predictable state management.

Key features of the presentation layer include:
- Tab-based navigation for primary app sections (Home, Health, Doctor, Profile)
- Modal screens for detailed interactions (medication editing, AI chat)
- Reusable UI components for consistent visual language
- Accessibility features including screen reader support and adjustable font sizes

### **5.2.3 Business Logic Layer**

The Business Logic Layer contains the core application intelligence, implementing domain-specific rules, calculations, and orchestration of data operations. This layer is implemented through custom React hooks and service classes that encapsulate complex operations.

**Medication Manager** handles all medication-related operations including addition, editing, deletion, reminder scheduling, and adherence tracking. It implements sophisticated algorithms for calculating optimal reminder times based on dosing frequency and user preferences.

**Health Data Manager** orchestrates interactions with health data sources, implementing the `IHealthProvider` interface that abstracts platform-specific APIs. It manages permission requests, data synchronization, caching strategies, and automatic widget updates.

**AI Services** coordinate interactions with external AI providers (Gemini Vision for OCR, Gemini Pro for conversational AI, ElevenLabs for voice synthesis). This module implements retry logic, error handling, response caching, and privacy-preserving data transformations before external API calls.

**Security Manager** enforces authentication policies, manages encryption operations, generates time-limited access tokens, and maintains audit logs for compliance purposes.

### **5.2.4 Data Access Layer**

The Data Access Layer abstracts persistence mechanisms, providing consistent interfaces for data storage and retrieval regardless of the underlying storage technology. This layer implements three primary storage strategies:

**AsyncStorage** is used for non-sensitive application data including medication lists, user preferences, and conversation history. Data is serialized as JSON and stored in key-value pairs optimized for quick retrieval.

**SecureStore** provides encrypted storage for sensitive information such as API keys, authentication tokens, and biometric authentication configurations. This storage leverages Android's Keystore system for hardware-backed encryption keys when available.

**Health Connect Integration** enables access to system-wide health data aggregated from multiple sources. The layer implements read and write permissions, automatic data type conversion, and error handling for scenarios where Health Connect is unavailable or access is denied.

**Table 5.1: Core System Modules and Responsibilities**

| **Module Name** | **Layer** | **Primary Responsibilities** | **Key Technologies** |
|-----------------|-----------|------------------------------|----------------------|
| Navigation System | Presentation | Route management, deep linking, screen transitions | Expo Router, React Navigation |
| Medication UI | Presentation | Display medication lists, forms, progress charts | React Native, React Native Paper |
| Health Dashboard | Presentation | Visualize health metrics, interactive charts | React Native Chart Kit, Custom components |
| AI Chat Interface | Presentation | Conversational UI, voice interaction controls | React Native Gifted Chat, Audio playback |
| Medication Manager | Business Logic | CRUD operations, reminder scheduling, adherence calculation | Custom hooks, AsyncStorage API |
| Health Data Manager | Business Logic | Health data aggregation, permission management, widget updates | useHealthData hook, IHealthProvider interface |
| AI Orchestrator | Business Logic | AI request coordination, response processing, caching | Axios, Custom middleware |
| Security Controller | Business Logic | Authentication, encryption, token generation | Expo Local Authentication, Crypto-JS |
| Local Storage | Data Access | Persistent storage of medications and preferences | AsyncStorage, JSON serialization |
| Secure Storage | Data Access | Encrypted storage of sensitive credentials | Expo SecureStore, Android Keystore |
| Health Provider | Data Access | Platform abstraction for health data APIs | React Native Health Connect |
| Widget Service | Data Access | Native Android widget communication | react-native-android-widget bridge |

### **5.2.5 Layered Architecture Design**

The layered design enforces strict communication protocols where each layer only interacts with adjacent layers, preventing tight coupling and promoting modularity.

```mermaid
graph LR
    subgraph "Presentation Layer"
        SCREENS[Screens & Components]
        WIDGETS[Android Widgets]
    end
    
    subgraph "Application Layer"
        HOOKS[Custom Hooks]
        SERVICES[Services]
    end
    
    subgraph "Data Access Layer"
        STORAGE[Local Storage]
        API[External APIs]
    end
    
    SCREENS --> HOOKS
    WIDGETS --> SERVICES
    HOOKS --> SERVICES
    SERVICES --> STORAGE
    SERVICES --> API
```

**Figure 5.2: Layered Architecture Design Pattern**

This separation provides several architectural benefits:
- **Testability**: Each layer can be tested independently with mock implementations of adjacent layers
- **Maintainability**: Changes to implementation details within a layer do not affect other layers
- **Scalability**: Individual layers can be optimized or replaced without system-wide refactoring
- **Security**: Sensitive operations are confined to specific layers with controlled access points

## **5.3 DATA FLOW ARCHITECTURE**

Data flow architecture defines how information moves through the system from user input to storage and external services, then back to presentation. NammaMedic implements unidirectional data flow patterns that ensure predictable state management and simplified debugging.

### **5.3.1 Comprehensive Data Flow Diagram**

```mermaid
flowchart TD
    START([User Action]) --> INPUT{Action Type?}
    
    INPUT -->|Add Medication| MED_FLOW[Medication Flow]
    INPUT -->|Track Health| HEALTH_FLOW[Health Flow]
    INPUT -->|AI Query| AI_FLOW[AI Flow]
    INPUT -->|Share Data| SHARE_FLOW[Share Flow]
    
    MED_FLOW --> ASYNC_SAVE[Save to AsyncStorage]
    MED_FLOW --> NOTIF[Schedule Notification]
    ASYNC_SAVE --> UPDATE_UI[Update UI]
    
    HEALTH_FLOW --> HC_WRITE[Write to Health Connect]
    HC_WRITE --> SYNC[Sync Widget Data]
    SYNC --> UPDATE_UI
    
    AI_FLOW --> GET_KEY[Get API Key from SecureStore]
    GET_KEY --> CALL_AI[Call Gemini API]
    CALL_AI --> PROCESS[Process Response]
    PROCESS --> UPDATE_UI
    
    SHARE_FLOW --> AUTH[Biometric Auth]
    AUTH --> ENCRYPT[Encrypt Data]
    ENCRYPT --> QR[Generate QR Code]
    QR --> UPDATE_UI
    
    UPDATE_UI --> END([Display Result])
```

**Figure 5.3: Data Flow Architecture Diagram**

### **5.3.2 Medication Management Data Flow**

When a user adds a new medication, the following sequence occurs:
1. User initiates medication addition through UI (manual entry or prescription scan)
2. If scanning, image is sent to Gemini Vision API for OCR processing
3. Extracted medication details are returned and presented for user confirmation
4. Upon confirmation, medication object is created with unique identifier
5. Medication data is serialized to JSON and persisted in AsyncStorage
6. Reminder schedule is calculated based on dosing frequency
7. Local notifications are registered with the operating system
8. UI state updates to reflect the new medication in the list
9. Adherence tracking is initialized with zero doses taken

This flow ensures data consistency through atomic operations—either all steps succeed or appropriate rollback occurs on failure.

### **5.3.3 Health Data Synchronization Flow**

Health data synchronization implements bidirectional flow between the application and Android Health Connect:

```mermaid
sequenceDiagram
    participant User
    participant App
    participant HealthConnect
    participant Widget
    
    User->>App: Open Health Dashboard
    App->>HealthConnect: Request Permissions
    HealthConnect-->>App: Grant Permissions
    
    App->>HealthConnect: Read Steps Data
    HealthConnect-->>App: Return Steps Count
    
    App->>HealthConnect: Read Hydration Data
    HealthConnect-->>App: Return Water Intake
    
    App->>App: Calculate Daily Progress
    App->>Widget: Update Widget Data
    Widget-->>User: Display on Home Screen
    
    User->>App: Add Water Intake
    App->>HealthConnect: Write Hydration Record
    HealthConnect-->>App: Confirm Write
    App->>Widget: Refresh Widget
```

**Figure 5.4: Health Data Synchronization Workflow**

The synchronization mechanism implements intelligent caching to minimize battery drain from frequent API calls. Data is cached for 30 minutes, with automatic invalidation when new records are written. Background synchronization runs every two hours to update widgets even when the app is not actively used.

### **5.3.4 Data Storage Strategy**

The system employs a multi-tier storage strategy based on data sensitivity and access patterns:

**Table 5.2: Data Storage Strategy and Key Conventions**

| **Data Category** | **Storage Mechanism** | **Access Pattern** | **Encryption** | **Backup Strategy** |
|-------------------|----------------------|-------------------|----------------|---------------------|
| User Profile | AsyncStorage | Read on app launch, write on profile updates | No (non-sensitive metadata) | User-initiated export |
| Medication List | AsyncStorage | Frequent read/write | No (already clinical data) | Daily auto-backup to Health Connect notes |
| Dose History | AsyncStorage | Write on dose taken, read for adherence reports | No | Included in QR data sharing |
| API Keys | SecureStore | Read on AI request, write once during setup | Yes (AES-256) | Never backed up (user re-enters) |
| Health Metrics | Health Connect | Read for dashboard, write on manual entry | Yes (Health Connect manages) | Handled by Health Connect |
| Conversation History | AsyncStorage | Append on each AI interaction | No (anonymized queries) | Auto-purge after 30 days |
| Temporary Tokens | In-memory only | Generated for QR sharing, 5-minute validity | Yes (AES-256) | Never persisted |

### **5.3.5 External API Integration Flow**

Integration with external services follows a consistent pattern:
1. **Authentication**: Retrieve API key from SecureStore
2. **Request Preparation**: Sanitize user input, remove PII when possible
3. **Network Call**: Execute HTTP request with timeout and retry logic
4. **Response Validation**: Verify response structure and error codes
5. **Data Transformation**: Convert API response to application data models
6. **State Update**: Update local state and persist if necessary
7. **Error Handling**: Display user-friendly messages and log technical details

For AI services specifically, the system implements response caching to avoid redundant API calls for identical queries, reducing costs and improving response times for common questions.

## **5.4 MODULE DESIGN**

This section provides detailed design specifications for each major functional module within the NammaMedic system. Module design focuses on internal structure, interfaces, algorithms, and interactions with other components.

### **5.4.1 Medication Management Module**

The Medication Management Module is responsible for the complete lifecycle of medication tracking from initial entry through long-term adherence monitoring.

**Core Components:**
- **MedicationModel**: Data structure representing medication entity with properties (name, dosage, frequency, timing, prescribedBy, startDate, endDate, reminderEnabled)
- **MedicationRepository**: Abstracts storage operations with async methods for CRUD operations
- **ReminderScheduler**: Calculates reminder times and registers local notifications
- **AdherenceCalculator**: Computes adherence percentages, streaks, and missed doses

**Key Algorithms:**

*Reminder Time Calculation:*
For medications taken "n times per day", the algorithm distributes doses evenly across waking hours (6 AM - 10 PM):
```
waking_hours = 16
interval = waking_hours / n
reminder_times = [6:00 AM + (i * interval) for i in range(n)]
```

For "every X hours" medications:
```
start_time = user_preferred_start_time or 8:00 AM
reminder_times = [start_time + (i * X hours) for i in range(24/X)]
```

*Adherence Score Calculation:*
```
adherence_percentage = (doses_taken / doses_scheduled) * 100
current_streak = consecutive_days_with_full_adherence
longest_streak = max_consecutive_days_historical
```

**Table 5.3: Module Communication Interfaces**

| **Module** | **Interface Method** | **Parameters** | **Return Type** | **Description** |
|------------|---------------------|----------------|-----------------|-----------------|
| Medication Manager | addMedication | medication: MedicationModel | Promise\<string\> | Saves medication and returns unique ID |
| Medication Manager | updateMedication | id: string, updates: Partial\<MedicationModel\> | Promise\<boolean\> | Updates specific fields, returns success status |
| Medication Manager | deleteMedication | id: string | Promise\<boolean\> | Removes medication and cancels reminders |
| Medication Manager | getMedications | filter?: MedicationFilter | Promise\<MedicationModel[]\> | Retrieves medications matching filter criteria |
| Medication Manager | recordDose | medicationId: string, timestamp: Date | Promise\<void\> | Logs dose as taken and updates adherence |
| Health Data Manager | requestPermissions | dataTypes: HealthDataType[] | Promise\<boolean\> | Requests user permission for health data access |
| Health Data Manager | readHealthData | dataType: HealthDataType, dateRange: DateRange | Promise\<HealthRecord[]\> | Reads health records from Health Connect |
| Health Data Manager | writeHealthData | record: HealthRecord | Promise\<boolean\> | Writes health data to Health Connect |
| Health Data Manager | syncWidgets | - | Promise\<void\> | Updates all registered widgets with current data |
| AI Services | analyzePrescrip | imageBase64: string | Promise\<MedicationData\> | Extracts medication info from prescription image |
| AI Services | chatWithAI | message: string, history: Message[] | Promise\<string\> | Generates AI response based on conversation context |
| AI Services | synthesizeVoice | text: string | Promise\<AudioBuffer\> | Converts text to natural speech audio |
| Security Manager | authenticateUser | reason: string | Promise\<boolean\> | Triggers biometric authentication |
| Security Manager | generateShareToken | data: PatientData | Promise\<ShareToken\> | Creates encrypted, time-limited sharing token |
| Security Manager | validateToken | token: string | Promise\<PatientData \| null\> | Decrypts and validates sharing token |

### **5.4.2 Health Data Integration Module**

This module bridges the gap between NammaMedic's application logic and platform-specific health APIs through the `IHealthProvider` abstraction.

**Architecture:**

The module implements the Strategy pattern where `AndroidHealthProvider` and (future) `iOSHealthProvider` are interchangeable implementations of the `IHealthProvider` interface. The application code depends only on the interface, enabling platform-agnostic health data operations.

**Health Data Types Supported:**

**Table 5.4: Health Data Types and Integration Details**

| **Data Type** | **Health Connect Type** | **Read Frequency** | **Write Capability** | **Widget Display** |
|---------------|------------------------|-------------------|----------------------|-------------------|
| Steps Count | StepsRecord | Every app focus | No (from external trackers) | Yes - 2x2 widget |
| Heart Rate | HeartRateRecord | On dashboard view | No | No |
| Water Intake | HydrationRecord | Every app focus | Yes | Yes - 3x2 widget |
| Body Temperature | BodyTemperatureRecord | Manual refresh | Yes | No |
| Sleep Duration | SleepSessionRecord | Daily sync | No | Future enhancement |
| Active Calories | ActiveCaloriesBurnedRecord | Dashboard view | No | No |

**Permission Management:**

The module implements graduated permission requests, asking for permissions only when features requiring them are accessed. This respects user privacy and reduces permission fatigue.

```
Initial Launch: No permissions requested
First Health Tab Access: Request read permissions for Steps, Hydration, Heart Rate
First Manual Entry: Request write permissions for Hydration, Temperature
```

**Caching Strategy:**

To optimize performance and battery life, health data is cached with time-based invalidation:
- Steps, Hydration, Heart Rate: 30-minute cache
- Temperature readings: 6-hour cache
- Historical data for charts: 24-hour cache

Cache is invalidated immediately when new data is written by the application.

### **5.4.3 AI-Powered Features Module**

The AI module integrates three distinct AI services: Gemini Vision for prescription OCR, Gemini Pro for conversational assistance, and ElevenLabs for voice synthesis.

**Prescription OCR Pipeline:**

The prescription analysis follows a multi-stage pipeline:
1. Image Capture: User captures or selects prescription image
2. Image Compression: Reduce file size while maintaining readability (max 1MB)
3. Base64 Encoding: Convert image to base64 for API transmission
4. Gemini Vision API: Send encoded image with structured prompt
5. JSON Parsing: Extract medication details from API response
6. Data Validation: Verify completeness and flag uncertain fields
7. Present to User: Display extracted information for confirmation

**AI Prompt Engineering:**

The system uses carefully engineered prompts to ensure structured, actionable responses from Gemini:

```
For Prescription OCR:
"Analyze this prescription image and extract medication details in JSON format with fields: 
medicationName, dosage, frequency, duration, prescribedBy, specialInstructions. 
If any field is unclear, use 'UNCLEAR' as the value."

For Medical Assistance:
"You are a medical information assistant. Provide helpful information about medications, 
but always remind users to consult healthcare providers for medical decisions. 
Keep responses concise (under 150 words) and empathetic."
```

**Voice Synthesis Integration:**

ElevenLabs API is invoked for converting AI text responses to natural speech:
- Voice Model: "Rachel" (friendly, professional female voice)
- Stability: 0.75 (good balance between consistency and expressiveness)
- Similarity Boost: 0.85 (close to reference voice)
- Audio Format: MP3 (for compatibility and file size)

Audio responses are cached based on text hash to avoid regenerating identical responses.

### **5.4.4 Widget System Module**

Android widgets provide persistent health monitoring on the device home screen without requiring app launches.

**Widget Architecture:**

```mermaid
graph TB
    subgraph "React Native App"
        APP[Main Application]
        HOOK[useHealthData Hook]
        SERVICE[Widget Update Service]
    end
    
    subgraph "Android Widget Layer"
        STEPS_WIDGET[Steps Widget 2x2]
        HYDRATION_WIDGET[Hydration Widget 3x2]
    end
    
    subgraph "Data Sources"
        HC_DATA[Health Connect API]
        CACHE[Weekly Data Cache]
    end
    
    APP --> HOOK
    HOOK --> HC_DATA
    HC_DATA --> CACHE
    
    SERVICE --> STEPS_WIDGET
    SERVICE --> HYDRATION_WIDGET
    
    CACHE --> SERVICE
    
    STEPS_WIDGET -.->|30 min refresh| SERVICE
    HYDRATION_WIDGET -.->|30 min refresh| SERVICE
```

**Figure 5.7: Widget System Architecture Diagram**

**Widget Update Mechanisms:**
1. **App Focus**: When user opens app, widgets refresh with latest data
2. **Periodic Refresh**: Every 30 minutes, background service updates widgets
3. **Manual Write**: When user logs water or medication, immediate widget update
4. **System Boot**: Widgets restore last known state on device restart

**Widget Configuration:**

**Table 5.5: Widget Specifications and Behavior**

| **Widget Name** | **Size** | **Update Frequency** | **Data Displayed** | **User Interaction** |
|-----------------|----------|---------------------|-------------------|---------------------|
| Steps Counter | 2x2 | 30 minutes | Today's steps, weekly average, progress bar | Tap to open Health tab |
| Hydration Tracker | 3x2 | On data write | Water intake progress, goal completion, last entry time | Tap to quick-add water |
| Medication Reminder | 2x1 | On medication time | Next medication name and time | Tap to mark as taken |

## **5.5 SECURITY ARCHITECTURE**

Security architecture is foundational to NammaMedic, implementing multiple layers of protection to ensure confidentiality, integrity, and availability of sensitive health information.

### **5.5.1 Security Principles**

The security design follows established principles:
- **Defense in Depth**: Multiple independent security controls
- **Least Privilege**: Minimal permissions requested and granted
- **Secure by Default**: Secure configurations without user intervention
- **Privacy by Design**: Data minimization and purpose limitation
- **Fail Securely**: System defaults to secure state on errors

### **5.5.2 Authentication and Authorization**

**Biometric Authentication:**
The system leverages Expo Local Authentication for biometric security:
```
Authentication Methods Supported:
- Fingerprint (Android 6.0+)
- Face Recognition (Android 10+)
- PIN/Pattern (fallback)
```

Biometric authentication is required for:
- Generating QR codes for data sharing
- Accessing sensitive settings (API key entry)
- Viewing detailed conversation history with AI

### **5.5.3 Encryption Architecture**

**Data at Rest:**
- API Keys: AES-256 encryption via Expo SecureStore (hardware-backed when available)
- QR Payload: AES-256-GCM encryption with randomly generated per-session keys
- Health Connect Data: Encrypted by Android Health Connect framework

**Data in Transit:**
- All network communications use TLS 1.3
- Certificate pinning for critical API endpoints (Gemini, ElevenLabs)
- Request/response integrity verified via HMAC signatures

**Encryption Flow Diagram:**

```mermaid
flowchart TD
    START([User Initiates Data Sharing]) --> BIOMETRIC{Biometric<br/>Authentication}
    
    BIOMETRIC -->|Success| COLLECT[Collect User Data]
    BIOMETRIC -->|Fail| DENY[Deny Access]
    
    COLLECT --> PROFILE[Get Profile from AsyncStorage]
    COLLECT --> MEDS[Get Medications from AsyncStorage]
    COLLECT --> HEALTH_DATA[Get Health Data from Health Connect]
    
    PROFILE --> COMBINE[Combine Data]
    MEDS --> COMBINE
    HEALTH_DATA --> COMBINE
    
    COMBINE --> ENCRYPT[AES-256 Encryption]
    ENCRYPT --> SIGN[HMAC-SHA256 Signature]
    SIGN --> TOKEN[Generate Time-Limited Token]
    TOKEN --> QR_GEN[Generate QR Code]
    
    QR_GEN --> DISPLAY[Display QR to User]
    DISPLAY --> SCAN[Doctor Scans QR]
    SCAN --> WEBHOOK[Webhook Validates Token]
    
    WEBHOOK --> VALIDATE{Token Valid<br/>& Not Expired?}
    
    VALIDATE -->|Yes| DECRYPT[Decrypt Data]
    VALIDATE -->|No| EXPIRE[Token Expired]
    
    DECRYPT --> VERIFY_SIG{Signature<br/>Valid?}
    
    VERIFY_SIG -->|No| TAMPERED[Data Tampered]
    VERIFY_SIG -->|Yes| SHOW_DATA[Display Patient Data]
    
    SHOW_DATA --> LOG[Audit Log Entry]
    LOG --> CLEANUP[Auto-Delete After View]
    
    EXPIRED --> END([End])
    TAMPERED --> END
    CLEANUP --> END
```

**Figure 5.5: Security Architecture - Encryption and Authentication Flow**

### **5.5.4 Secure Data Sharing Mechanism**

The QR code-based data sharing implements time-limited, single-use tokens with end-to-end encryption:

**Token Structure:**
```json
{
  "version": "1.0",
  "tokenId": "uuid-v4",
  "issuedAt": "ISO-8601 timestamp",
  "expiresAt": "issuedAt + 5 minutes",
  "encryptedPayload": "base64-encoded AES-256-GCM ciphertext",
  "signature": "HMAC-SHA256 signature",
  "publicKey": "ephemeral key for payload decryption"
}
```

**Security Properties:**
1. **Time Limitation**: Tokens expire after 5 minutes, preventing replay attacks
2. **Single Use**: Webhook marks token as consumed after first successful decryption
3. **Tamper Evidence**: HMAC signature detects any modification of payload
4. **Forward Secrecy**: Each session uses unique encryption keys
5. **Audit Trail**: All sharing events logged with timestamp and recipient information

### **5.5.5 API Security**

**API Key Management:**
- Keys stored in Expo SecureStore, never in code or version control
- Keys retrieved only when needed, never cached in memory longer than request duration
- Separate keys for development and production environments
- Automatic key rotation capability (user re-enters new key when rotated)

**Request Security:**
- API requests include request IDs for tracking and replay prevention
- Rate limiting on client side to prevent accidental API quota exhaustion
- Sensitive data stripped from requests before sending to external services
- Response validation ensures data integrity before processing

### **5.5.6 Security Testing and Compliance**

**Table 5.6: Security Mechanisms and Implementation Details**

| **Security Control** | **Implementation** | **Compliance** | **Testing Method** |
|---------------------|-------------------|----------------|-------------------|
| Biometric Authentication | Expo Local Authentication API | NIST 800-63B Level 2 | Manual penetration testing |
| Data Encryption (Rest) | AES-256 via SecureStore | FIPS 140-2 | Automated unit tests |
| Data Encryption (Transit) | TLS 1.3 with cert pinning | PCI DSS 4.0 | Network traffic analysis |
| Session Management | 5-minute time-limited tokens | OWASP ASVS Level 2 | Token expiration tests |
| Input Validation | Sanitization of all user inputs | CWE Top 25 | Fuzzing and injection tests |
| Audit Logging | Immutable logs of security events | HIPAA Security Rule | Log review and analysis |
| Secure Code Practices | ESLint security rules, code review | CERT Secure Coding | Static analysis (Semgrep) |
| Dependency Management | Automated vulnerability scanning | OWASP Dependency Check | CI/CD pipeline checks |

**Compliance Considerations:**

While NammaMedic is designed with healthcare standards in mind, formal compliance certification requires organizational processes beyond the application:

- **HIPAA Compliance**: Implemented technical safeguards (encryption, access controls, audit logs) per HIPAA Security Rule
- **GDPR Compliance**: Data minimization, user consent, right to erasure (data export/delete features)
- **FDA Regulations**: As a wellness application providing medication reminders (not medical diagnosis), NammaMedic falls under FDA's "enforcement discretion" category

### **5.5.7 Privacy Preserving AI Integration**

AI services integration implements privacy-preserving techniques:

1. **Data Minimization**: Only necessary data sent to AI APIs (no PII unless essential)
2. **Local Processing First**: Conversation history stored locally, not sent to AI
3. **Anonymization**: User names replaced with "Patient" in AI queries
4. **Explicit Consent**: Users must enable AI features and accept terms
5. **Transparency**: Clear disclosure of what data is sent to which AI services
6. **User Control**: Ability to delete conversation history and disable AI features

**AI Data Flow Privacy:**
```
User Query → Local Sanitization → Remove PII → Send to Gemini API
Gemini Response → Local Storage (encrypted) → Display to User
Voice Synthesis → ElevenLabs API (text only, no metadata) → Audio returned
```

## **5.6 USER INTERACTION FLOWS**

This section presents detailed user flows for primary application features, illustrating how users interact with the system and how different modules collaborate to fulfill user goals.

### **5.6.1 Medication Management User Flow**

```mermaid
flowchart TD
    START([User Opens App]) --> HOME[Home Screen]
    HOME --> ADD{Add New<br/>Medication?}
    
    ADD -->|Yes| SCAN[Scan Prescription]
    ADD -->|No| VIEW[View Medications]
    
    SCAN --> AI_PROCESS[AI Extracts Data]
    AI_PROCESS --> REVIEW[Review & Edit]
    REVIEW --> SAVE[Save Medication]
    
    SAVE --> SCHEDULE[Set Reminder Schedule]
    SCHEDULE --> NOTIF_SET[Notification Scheduled]
    NOTIF_SET --> VIEW
    
    VIEW --> REMINDER[Receive Reminder]
    REMINDER --> TAKE{Take<br/>Medication?}
    
    TAKE -->|Yes| MARK_DONE[Mark as Taken]
    TAKE -->|No| SNOOZE[Snooze Reminder]
    
    MARK_DONE --> UPDATE_PROGRESS[Update Progress]
    SNOOZE --> REMINDER
    
    UPDATE_PROGRESS --> END([End])
```

**Figure 5.8: User Flow Diagram - Medication Management**

### **5.6.2 Health Data Integration User Flow**

```mermaid
flowchart TD
    START([User Opens Health Tab]) --> PERM{Permissions<br/>Granted?}
    
    PERM -->|No| REQUEST[Request Health Connect Permissions]
    REQUEST --> GRANT{User<br/>Grants?}
    GRANT -->|Yes| SYNC
    GRANT -->|No| MANUAL[Manual Entry Only]
    
    PERM -->|Yes| SYNC[Sync Health Data]
    
    SYNC --> DISPLAY[Display Dashboard]
    DISPLAY --> METRICS[Show Steps, Heart Rate,<br/>Hydration, Temperature]
    
    METRICS --> ACTION{User Action?}
    
    ACTION -->|Add Water| WATER[Log Water Intake]
    ACTION -->|Add Temp| TEMP[Log Temperature]
    ACTION -->|View Details| DETAILS[View Detailed Charts]
    
    WATER --> WRITE_HC[Write to Health Connect]
    TEMP --> WRITE_HC
    
    WRITE_HC --> REFRESH[Refresh Dashboard]
    REFRESH --> UPDATE_WIDGET[Update Home Screen Widget]
    
    DETAILS --> CHARTS[Show Weekly Trends]
    
    UPDATE_WIDGET --> END([End])
    CHARTS --> END
```

**Figure 5.9: User Flow Diagram - Health Data Integration**

### **5.6.3 AI Doctor Interaction Flow**

```mermaid
flowchart TD
    START([User Opens Doctor Tab]) --> CHAT[Chat Interface]
    CHAT --> INPUT{Input Type?}
    
    INPUT -->|Text| TYPE_TEXT[Type Question]
    INPUT -->|Voice| SPEAK[Speak Question]
    INPUT -->|Image| UPLOAD[Upload Prescription]
    
    TYPE_TEXT --> SEND[Send to AI]
    SPEAK --> TRANSCRIBE[Speech to Text]
    TRANSCRIBE --> SEND
    
    UPLOAD --> OCR[Gemini Vision OCR]
    OCR --> EXTRACT[Extract Medication Info]
    EXTRACT --> CONFIRM[Confirm Extraction]
    
    SEND --> GEMINI_API[Gemini API Processing]
    GEMINI_API --> RESPONSE[Generate Response]
    
    RESPONSE --> VOICE_OUT{Voice Output<br/>Enabled?}
    
    VOICE_OUT -->|Yes| TTS[ElevenLabs TTS]
    VOICE_OUT -->|No| TEXT_ONLY[Display Text Only]
    
    TTS --> DISPLAY_CHAT[Display in Chat]
    TEXT_ONLY --> DISPLAY_CHAT
    
    CONFIRM --> SAVE_MED[Save to Medications]
    SAVE_MED --> DISPLAY_CHAT
    
    DISPLAY_CHAT --> HISTORY[Save to Conversation History]
    HISTORY --> END([End])
```

**Figure 5.10: User Flow Diagram - AI Doctor Interaction**

### **5.6.4 Secure Data Sharing Flow**

```mermaid
flowchart TD
    START([User Clicks Share Button]) --> AUTH[Biometric Authentication]
    
    AUTH --> VERIFY{Authentication<br/>Success?}
    
    VERIFY -->|No| FAIL[Show Error Message]
    FAIL --> END([End])
    
    VERIFY -->|Yes| COLLECT[Collect Medical Data]
    
    COLLECT --> PROFILE[User Profile]
    COLLECT --> MEDS[Medications List]
    COLLECT --> HEALTH[Health Metrics]
    COLLECT --> HISTORY[Dose History]
    
    PROFILE --> PACKAGE[Package Data]
    MEDS --> PACKAGE
    HEALTH --> PACKAGE
    HISTORY --> PACKAGE
    
    PACKAGE --> ENCRYPT[AES-256 Encrypt]
    ENCRYPT --> SIGN[Generate HMAC Signature]
    SIGN --> TOKEN[Create 5-Min Token]
    
    TOKEN --> QR_GEN[Generate QR Code]
    QR_GEN --> DISPLAY[Display QR to User]
    
    DISPLAY --> DOCTOR[Doctor Scans QR]
    DOCTOR --> WEBHOOK[Webhook Receives Request]
    
    WEBHOOK --> VALIDATE{Token Valid<br/>& Not Expired?}
    
    VALIDATE -->|No| EXPIRED[Show Expired Message]
    VALIDATE -->|Yes| DECRYPT[Decrypt Data]
    
    DECRYPT --> VERIFY_SIG{Signature<br/>Valid?}
    
    VERIFY_SIG -->|No| TAMPERED[Data Tampered]
    VERIFY_SIG -->|Yes| SHOW_DATA[Display Patient Data]
    
    SHOW_DATA --> LOG[Audit Log Entry]
    LOG --> CLEANUP[Auto-Delete After View]
    
    EXPIRED --> END
    TAMPERED --> END
    CLEANUP --> END
```

**Figure 5.11: User Flow Diagram - Secure Data Sharing**

## **5.7 DESIGN PATTERNS AND BEST PRACTICES**

The NammaMedic system implements several established design patterns to ensure code maintainability, testability, and extensibility:

**Strategy Pattern**: `IHealthProvider` interface with platform-specific implementations (AndroidHealthProvider, future iOSHealthProvider)

**Observer Pattern**: React Context API for state management with subscribers notified of state changes

**Repository Pattern**: Data access abstraction (MedicationRepository) separating business logic from storage mechanisms

**Singleton Pattern**: Security Manager ensures single instance for consistent audit logging and encryption key management

**Factory Pattern**: Widget creation based on type and configuration parameters

**Facade Pattern**: Complex AI integration simplified through high-level service interfaces

These architectural decisions create a system that balances performance, security, usability, and maintainability while remaining extensible for future enhancements such as machine learning-based adherence prediction, integration with electronic health records, and support for additional wearable devices.

---

**End of Chapter 5**
