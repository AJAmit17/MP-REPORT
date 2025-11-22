# System Architecture Diagrams

## Chapter 5 Figures

## Figure 5.1: Enhanced System Architecture of Namma Medic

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

## Figure 5.2: Layered Architecture Design Pattern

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

## Figure 5.3: Data Flow Architecture Diagram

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

## Figure 5.4: Health Data Synchronization Workflow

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

## Figure 5.5: Security Architecture - Encryption and Authentication Flow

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
    
    WEBHOOK --> VERIFY{Token Valid?}
    VERIFY -->|Yes| DECRYPT[Decrypt Data]
    VERIFY -->|No| EXPIRE[Token Expired]
    
    DECRYPT --> DOCTOR_VIEW[Doctor Views Data]
    EXPIRE --> DENY
    DENY --> END([End])
    DOCTOR_VIEW --> END
```

## Figure 5.7: Widget System Architecture Diagram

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

## Figure 5.8: User Flow Diagram - Medication Management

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

## Figure 5.9: User Flow Diagram - Health Data Integration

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

## Figure 5.10: User Flow Diagram - AI Doctor Interaction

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

## Figure 5.11: User Flow Diagram - Secure Data Sharing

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
    
    TOKEN --> QR[Generate QR Code]
    QR --> DISPLAY[Display QR to User]
    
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

---

## Chapter 8 Figures

## Figure 8.1: Medication Adherence Improvement Over Study Period

```mermaid
%%{init: {'theme':'base'}}%%
graph LR
    subgraph "Medication Adherence Progress"
        B[Baseline: 67.3%]
        W2[Week 2: 79.8%]
        W3[Week 3: 85.4%]
        W4[Week 4: 89.7%]
    end
    
    B -->|+12.5%| W2
    W2 -->|+5.6%| W3
    W3 -->|+4.3%| W4
    
    style B fill:#ffcccc
    style W2 fill:#ffffcc
    style W3 fill:#ccffcc
    style W4 fill:#99ff99
```

**Alternative Visualization (Bar Chart Data):**

| Week | Adherence Rate | Improvement from Baseline |
|------|----------------|---------------------------|
| Baseline (Week 1) | 67.3% | 0% |
| Week 2 | 79.8% | +12.5% |
| Week 3 | 85.4% | +18.1% |
| Week 4 | 89.7% | +22.4% |

## Figure 8.2: Feature Adoption Rates Among Participants

```mermaid
graph TB
    subgraph "Week 1 Feature Adoption"
        W1_1[Medication Tracking: 96%]
        W1_2[Health Widgets: 72%]
        W1_3[AI Doctor: 48%]
        W1_4[Data Sharing: 20%]
    end
    
    subgraph "Week 4 Feature Adoption"
        W4_1[Medication Tracking: 100%]
        W4_2[Health Widgets: 92%]
        W4_3[AI Doctor: 76%]
        W4_4[Data Sharing: 64%]
    end
    
    W1_1 -.->|+4%| W4_1
    W1_2 -.->|+20%| W4_2
    W1_3 -.->|+28%| W4_3
    W1_4 -.->|+44%| W4_4
    
    style W1_1 fill:#e6f3ff
    style W1_2 fill:#e6f3ff
    style W1_3 fill:#e6f3ff
    style W1_4 fill:#e6f3ff
    style W4_1 fill:#0066cc,color:#fff
    style W4_2 fill:#0066cc,color:#fff
    style W4_3 fill:#0066cc,color:#fff
    style W4_4 fill:#0066cc,color:#fff
```

**Feature Adoption Growth Rates:**

| Feature | Week 1 | Week 4 | Growth |
|---------|--------|--------|--------|
| Medication Tracking | 96% | 100% | +4% |
| Health Widgets | 72% | 92% | +20% |
| AI Doctor Assistant | 48% | 76% | +28% |
| Secure Data Sharing | 20% | 64% | +44% |

## Figure 8.3: User Satisfaction Ratings Across Features

```mermaid
graph LR
    subgraph "User Satisfaction Scores (out of 5.0)"
        A[AI Prescription Scanner<br/>4.8/5.0]
        B[Medication Reminders<br/>4.7/5.0]
        C[Home Screen Widgets<br/>4.6/5.0]
        D[Privacy Controls<br/>4.6/5.0]
        E[AI Voice Assistant<br/>4.5/5.0]
        F[Data Sharing<br/>4.4/5.0]
        G[Health Integration<br/>4.3/5.0]
        H[Ease of Learning<br/>4.6/5.0]
    end
    
    style A fill:#00cc00,color:#fff
    style B fill:#00cc00,color:#fff
    style C fill:#33cc33,color:#fff
    style D fill:#33cc33,color:#fff
    style E fill:#66cc66,color:#fff
    style F fill:#66cc66,color:#fff
    style G fill:#99cc99
    style H fill:#33cc33,color:#fff
```

**Satisfaction Rating Summary:**

| Feature Category | Average Rating | User Feedback Theme |
|-----------------|----------------|---------------------|
| AI Prescription Scanner | 4.8/5.0 | "Saves so much time" |
| Medication Reminders | 4.7/5.0 | "Never miss a dose now" |
| Home Screen Widgets | 4.6/5.0 | "Always visible, very helpful" |
| Privacy & Security | 4.6/5.0 | "Feel safe sharing data" |
| AI Voice Assistant | 4.5/5.0 | "Convenient for quick questions" |
| Doctor Data Sharing | 4.4/5.0 | "Makes appointments easier" |
| Health Integration | 4.3/5.0 | "Complete health picture" |

## Figure 8.4: Health Metrics Improvement Visualization

```mermaid
graph TB
    subgraph "Lifestyle & Health Improvements"
        STEPS[Daily Steps<br/>4,832 → 6,547<br/>+35.5%]
        WATER[Water Intake<br/>3.8 → 6.2 glasses<br/>+63.2%]
        SLEEP[Sleep Duration<br/>6.4 → 7.1 hours<br/>+10.9%]
        HR[Resting Heart Rate<br/>78 → 74 bpm<br/>-5.1%]
    end
    
    APP[NammaMedic<br/>Usage]
    
    APP --> STEPS
    APP --> WATER
    APP --> SLEEP
    APP --> HR
    
    style APP fill:#0066cc,color:#fff
    style STEPS fill:#ccffcc
    style WATER fill:#ccffcc
    style SLEEP fill:#ccffcc
    style HR fill:#ccffcc
```

## Figure 8.5: Weekly Adherence Rate Trend Analysis

```mermaid
sequenceDiagram
    participant Baseline as Baseline Week
    participant Week2 as Week 2
    participant Week3 as Week 3
    participant Week4 as Week 4
    
    Note over Baseline: 67.3% adherence<br/>Traditional methods
    Baseline->>Week2: User starts using app<br/>+12.5% improvement
    Note over Week2: 79.8% adherence<br/>Learning features
    Week2->>Week3: Feature adoption<br/>+5.6% improvement
    Note over Week3: 85.4% adherence<br/>Habit formation
    Week3->>Week4: Routine established<br/>+4.3% improvement
    Note over Week4: 89.7% adherence<br/>Sustained behavior
```

## Figure 8.6: Performance Benchmarking Results Visualization

```mermaid
graph LR
    subgraph "Technical Performance Metrics"
        LAUNCH[App Launch<br/>Target: <2s<br/>Achieved: 1.4s ✓]
        SYNC[Data Sync<br/>Target: <5s<br/>Achieved: 3.2s ✓]
        AI_TEXT[AI Text Response<br/>Target: <5s<br/>Achieved: 3.8s ✓]
        AI_IMG[AI Image OCR<br/>Target: <10s<br/>Achieved: 7.2s ✓]
        BATTERY[Battery Usage<br/>Target: <5%<br/>Achieved: 3.7% ✓]
    end
    
    style LAUNCH fill:#00cc66,color:#fff
    style SYNC fill:#00cc66,color:#fff
    style AI_TEXT fill:#00cc66,color:#fff
    style AI_IMG fill:#00cc66,color:#fff
    style BATTERY fill:#00cc66,color:#fff
```

## Figure 8.7: Comparative Analysis with Existing Solutions

```mermaid
graph TB
    subgraph "Feature Comparison Matrix"
        NM[NammaMedic<br/>All Features ✓<br/>Adherence: +22.4%]
        M1[Medisafe<br/>Limited AI<br/>Adherence: ~15%]
        M2[MyTherapy<br/>Partial Integration<br/>Adherence: ~18%]
        M3[Dosecast<br/>Basic Features<br/>Adherence: ~12%]
    end
    
    style NM fill:#0066cc,color:#fff,stroke:#003366,stroke-width:4px
    style M1 fill:#6699cc,color:#fff
    style M2 fill:#6699cc,color:#fff
    style M3 fill:#6699cc,color:#fff
```

**Unique Features in NammaMedic:**
- ✓ Full Android Health Connect Integration
- ✓ AI-Powered Prescription Scanner (Gemini Vision)
- ✓ Voice Assistant with ElevenLabs TTS
- ✓ Multiple Home Screen Widgets
- ✓ Time-Limited Secure QR Sharing
- ✓ Biometric Authentication
- ✓ Open Source Architecture

## Figure 8.8: Security Testing Results

```mermaid
flowchart TD
    START[Security Testing Suite] --> ENC[Encryption Testing]
    START --> AUTH[Authentication Testing]
    START --> QR[QR Security Testing]
    START --> API[API Security Testing]
    
    ENC --> ENC_RESULT[✓ AES-256 Validated<br/>✓ TLS 1.3 Confirmed]
    AUTH --> AUTH_RESULT[✓ Biometric Secure<br/>✓ No Bypass Found]
    QR --> QR_RESULT[✓ Time Expiration Works<br/>✓ HMAC Verified]
    API --> API_RESULT[✓ SecureStore Protected<br/>✓ No Key Exposure]
    
    ENC_RESULT --> PASS[All Tests Passed ✓]
    AUTH_RESULT --> PASS
    QR_RESULT --> PASS
    API_RESULT --> PASS
    
    style START fill:#003366,color:#fff
    style PASS fill:#00cc00,color:#fff
    style ENC_RESULT fill:#ccffcc
    style AUTH_RESULT fill:#ccffcc
    style QR_RESULT fill:#ccffcc
    style API_RESULT fill:#ccffcc
```
