# Design Document

## Overview

KarmNet AI is designed as a multi-channel, AI-powered coordination platform that addresses the unique challenges of India's informal labor market. The system employs intelligent matching algorithms, trust-based reputation systems, and accessible interfaces to connect workers with employers efficiently while ensuring safety and fair compensation.

The platform operates on three core principles:
1. **Accessibility First**: Supporting voice, SMS, and basic phone interfaces for workers without smartphones
2. **Trust Through Transparency**: Building reputation systems that protect both workers and employers
3. **AI-Powered Efficiency**: Using machine learning to optimize job matching and reduce search time

## Architecture

The system follows a microservices architecture with clear separation between interface layers, business logic, and data persistence:

```mermaid
graph TB
    subgraph "Interface Layer"
        A[Voice Interface Service]
        B[SMS Gateway Service]
        C[Mobile App Service]
        D[Web Portal Service]
    end
    
    subgraph "API Gateway"
        E[Authentication & Rate Limiting]
    end
    
    subgraph "Core Services"
        F[AI Coordinator Service]
        G[Trust & Reputation Service]
        H[Job Management Service]
        I[User Management Service]
        J[Payment Verification Service]
        K[Location Service]
    end
    
    subgraph "Data Layer"
        L[User Database]
        M[Job Database]
        N[Trust Score Database]
        O[Location Database]
        P[Analytics Database]
    end
    
    subgraph "External Services"
        Q[SMS Provider]
        R[Voice Provider]
        S[Payment Gateway]
        T[Maps API]
    end
    
    A --> E
    B --> E
    C --> E
    D --> E
    E --> F
    E --> G
    E --> H
    E --> I
    E --> J
    E --> K
    
    F --> L
    F --> M
    F --> N
    F --> O
    G --> N
    H --> M
    I --> L
    J --> S
    K --> O
    K --> T
    
    A --> R
    B --> Q
    
    F --> P
    G --> P
    H --> P
```

## Components and Interfaces

### AI Coordinator Service

The central intelligence component responsible for job matching and optimization:

**Core Functions:**
- **Skill-Job Matching**: Uses natural language processing to match worker skills with job requirements
- **Location Optimization**: Calculates optimal worker-job pairs based on proximity and transportation
- **Demand Prediction**: Analyzes historical patterns to predict job availability
- **Dynamic Pricing**: Suggests fair wage rates based on market conditions

**Machine Learning Models:**
- **Matching Algorithm**: Collaborative filtering combined with content-based filtering
- **Trust Prediction**: Gradient boosting model using historical interaction data
- **Demand Forecasting**: Time series analysis with seasonal adjustments
- **Wage Recommendation**: Regression model incorporating location, skill, and market factors

**Interface:**
```
POST /api/v1/match-jobs
{
  "worker_id": "string",
  "skills": ["string"],
  "location": {"lat": float, "lng": float},
  "availability": "datetime_range",
  "max_distance_km": int
}

Response:
{
  "matches": [
    {
      "job_id": "string",
      "employer_id": "string",
      "match_score": float,
      "distance_km": float,
      "estimated_travel_time": int,
      "trust_score": float,
      "wage_rate": float
    }
  ]
}
```

### Multi-Channel Interface System

**Voice Interface Service:**
- **Speech Recognition**: Supports Hindi, English, and 5 regional languages
- **Natural Language Understanding**: Processes job search queries and responses
- **Text-to-Speech**: Provides job details and confirmations
- **Call Flow Management**: Handles multi-step conversations

**SMS Interface Service:**
- **Keyword Processing**: Interprets skill-based job search keywords
- **Message Optimization**: Fits job details within 160-character SMS limits
- **Batch Notifications**: Sends job alerts to multiple workers efficiently
- **Two-Way Communication**: Handles job interest confirmations

**Interface Design Principles:**
- **Language Localization**: All interfaces support local languages
- **Error Recovery**: Clear error messages and retry mechanisms
- **Accessibility**: Compatible with basic phones and low-literacy users
- **Offline Capability**: Core functions work without internet connectivity

### Trust and Reputation Service

**Trust Score Calculation:**
```
Trust_Score = (Payment_Reliability * 0.4) + 
              (Job_Accuracy * 0.3) + 
              (Communication_Quality * 0.2) + 
              (Response_Time * 0.1)
```

**Components:**
- **Payment Tracking**: Monitors payment completion and timeliness
- **Feedback Aggregation**: Collects and processes worker-employer ratings
- **Fraud Detection**: Identifies suspicious patterns and fake accounts
- **Dispute Resolution**: Provides mediation support for conflicts

**Risk Assessment:**
- **High Risk**: Trust score < 3.0, multiple non-payment reports
- **Medium Risk**: Trust score 3.0-4.0, occasional payment delays
- **Low Risk**: Trust score > 4.0, consistent positive feedback

### Job Management Service

**Job Lifecycle:**
1. **Creation**: Employer posts job with requirements and compensation
2. **Validation**: System verifies job details and employer trust score
3. **Distribution**: AI Coordinator matches and notifies relevant workers
4. **Selection**: Workers express interest, employer selects candidates
5. **Execution**: Work is performed with system monitoring
6. **Completion**: Payment verification and feedback collection

**Job Categories:**
- **Construction**: Masonry, carpentry, painting, general labor
- **Domestic**: Cleaning, cooking, childcare, elderly care
- **Transportation**: Loading, delivery, moving assistance
- **Agriculture**: Harvesting, planting, farm maintenance
- **Events**: Setup, catering assistance, crowd management

## Data Models

### User Model
```json
{
  "user_id": "uuid",
  "user_type": "worker|employer",
  "profile": {
    "name": "string",
    "phone": "string",
    "languages": ["string"],
    "location": {
      "lat": "float",
      "lng": "float",
      "address": "string"
    }
  },
  "worker_profile": {
    "skills": ["string"],
    "experience_years": "int",
    "availability": "schedule",
    "preferred_job_types": ["string"],
    "max_travel_distance": "int"
  },
  "employer_profile": {
    "business_type": "string",
    "verification_status": "verified|pending|unverified",
    "payment_methods": ["string"]
  },
  "trust_metrics": {
    "trust_score": "float",
    "total_jobs": "int",
    "completion_rate": "float",
    "payment_reliability": "float",
    "last_updated": "datetime"
  }
}
```

### Job Model
```json
{
  "job_id": "uuid",
  "employer_id": "uuid",
  "title": "string",
  "description": "string",
  "category": "string",
  "required_skills": ["string"],
  "location": {
    "lat": "float",
    "lng": "float",
    "address": "string"
  },
  "compensation": {
    "amount": "float",
    "currency": "INR",
    "payment_type": "hourly|daily|fixed",
    "payment_method": "cash|digital"
  },
  "schedule": {
    "start_date": "datetime",
    "end_date": "datetime",
    "duration_hours": "int",
    "urgency": "low|medium|high|emergency"
  },
  "requirements": {
    "worker_count": "int",
    "experience_level": "beginner|intermediate|expert",
    "physical_requirements": ["string"]
  },
  "status": "posted|matched|in_progress|completed|cancelled",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### Trust Score Model
```json
{
  "user_id": "uuid",
  "trust_score": "float",
  "components": {
    "payment_reliability": "float",
    "job_accuracy": "float",
    "communication_quality": "float",
    "response_time": "float"
  },
  "history": [
    {
      "job_id": "uuid",
      "rating": "float",
      "feedback": "string",
      "date": "datetime"
    }
  ],
  "flags": {
    "non_payment_reports": "int",
    "fake_job_reports": "int",
    "harassment_reports": "int"
  },
  "last_calculated": "datetime"
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: AI Coordinator Response Time
*For any* worker profile with skills and location, the AI_Coordinator should return relevant job matches within 30 seconds and make posted jobs visible to relevant workers within 2 minutes.
**Validates: Requirements 1.1, 4.1**

### Property 2: Job Matching Prioritization
*For any* set of workers suitable for a job, the AI_Coordinator should rank them based on proximity, skills match, and Trust_Score, with closer workers having higher priority when other factors are equal.
**Validates: Requirements 1.2**

### Property 3: Fallback Job Suggestions
*For any* worker search with no exact skill matches, the AI_Coordinator should suggest similar opportunities within 5km radius, and when no nearby jobs exist, suggest jobs within reasonable commuting distance.
**Validates: Requirements 1.3, 5.2**

### Property 4: Job State Management
*For any* job that gets filled, the system should immediately remove it from active listings and notify all other interested workers.
**Validates: Requirements 1.4**

### Property 5: Multi-Language Voice Interface
*For any* supported language (Hindi, English, and regional languages), the Voice_Interface should provide job listings and allow workers to express interest through voice commands in that language.
**Validates: Requirements 2.1, 2.3, 2.4**

### Property 6: SMS Interface Constraints
*For any* SMS with skill keywords, the SMS_Interface should respond with up to 3 relevant job opportunities, and all job details should fit within 160 characters including location, pay, and contact information.
**Validates: Requirements 2.2, 2.5**

### Property 7: Trust Score Calculation and Updates
*For any* user interaction, the Trust_Score should be calculated based on payment reliability, job accuracy, and worker feedback, and should be updated when non-payment reports are submitted.
**Validates: Requirements 3.4, 3.5**

### Property 8: Trust Information Display
*For any* job posting, the system should display the employer's Trust_Score and payment history, and flag employers as high-risk when they have multiple non-payment complaints.
**Validates: Requirements 3.1, 3.3**

### Property 9: Feedback Collection
*For any* completed job, the system should collect feedback from both worker and employer.
**Validates: Requirements 3.2**

### Property 10: Job Posting Requirements
*For any* job posting attempt, the system should require employers to specify payment terms, method, skills, duration, and pay, and should validate these fields before allowing the job to be posted.
**Validates: Requirements 4.4, 4.5**

### Property 11: Notification Timing
*For any* worker expressing interest in a job, the system should notify the employer immediately, and urgent same-day jobs should be prioritized in worker notifications.
**Validates: Requirements 4.2, 4.3**

### Property 12: Location-Based Job Prioritization
*For any* worker job search, opportunities within 2km radius should be prioritized, and the system should provide estimated travel time and cost for each job opportunity.
**Validates: Requirements 5.1, 5.3**

### Property 13: Labor Chowk Targeting
*For any* high-concentration area of workers (labor chowks), the system should identify these areas for targeted job distribution and consider public transportation routes when calculating job accessibility.
**Validates: Requirements 5.4, 5.5**

### Property 14: Payment Verification and Tracking
*For any* job posting, the system should verify employer payment capability through history or deposit, maintain payment records for both parties, and facilitate payment confirmation when work is completed.
**Validates: Requirements 6.1, 6.2, 6.4**

### Property 15: Payment Dispute Handling
*For any* payment dispute, the system should provide mediation support and evidence tracking, and reduce job posting priority for employers who consistently delay payments.
**Validates: Requirements 6.3, 6.5**

### Property 16: Skill-Based Matching and Development
*For any* worker registration, the system should capture skills, experience, and preferences, match jobs based on skill compatibility and availability, and suggest skill development opportunities based on market demand.
**Validates: Requirements 7.2, 7.3, 7.5**

### Property 17: Skill Verification
*For any* skill verification need, the system should use employer feedback to validate worker capabilities.
**Validates: Requirements 7.4**

### Property 18: Offline Functionality and Sync
*For any* poor connectivity situation, the system should cache recent job listings for offline access, sync worker actions when connectivity is restored, and prioritize essential information for offline storage.
**Validates: Requirements 8.1, 8.3, 8.5**

### Property 19: SMS Offline Operation
*For any* offline worker, the SMS_Interface should continue to function for basic job notifications, and voice interface should work over basic phone networks without internet requirement.
**Validates: Requirements 8.2, 8.4**

### Property 20: Wage Intelligence and Transparency
*For any* job type and location, the system should track and analyze wage rates, flag jobs posted with below-market wages, provide wage recommendations to employers, and publish anonymous wage trend reports.
**Validates: Requirements 9.1, 9.2, 9.3, 9.5**

### Property 21: Wage Dispute Reference
*For any* wage dispute, the system should provide market rate data for reference.
**Validates: Requirements 9.4**

### Property 22: Emergency Job Broadcasting
*For any* job marked as emergency, the system should broadcast it to all relevant workers within 10km using multiple channels (voice, SMS, app) simultaneously, and charge premium rates to prevent misuse.
**Validates: Requirements 10.1, 10.2, 10.4**

### Property 23: Emergency Job Selection and Payment
*For any* emergency job, workers should be selected on a first-come-first-served basis, and immediate payment confirmation should be required from employers.
**Validates: Requirements 10.3, 10.5**

## Error Handling

The system implements comprehensive error handling across all components:

### Network and Connectivity Errors
- **Graceful Degradation**: When internet connectivity is poor, the system falls back to SMS and voice interfaces
- **Retry Mechanisms**: Failed API calls are retried with exponential backoff
- **Circuit Breakers**: Prevent cascade failures when external services are unavailable
- **Offline Mode**: Critical functions continue to work without internet connectivity

### Data Validation Errors
- **Input Sanitization**: All user inputs are validated and sanitized before processing
- **Schema Validation**: API requests are validated against defined schemas
- **Business Rule Validation**: Job postings and worker registrations are validated against business rules
- **Error Messages**: Clear, localized error messages are provided to users

### Trust and Security Errors
- **Fraud Detection**: Suspicious patterns trigger additional verification steps
- **Rate Limiting**: Prevents abuse of SMS and voice interfaces
- **Authentication Failures**: Secure handling of authentication errors with appropriate lockout mechanisms
- **Data Privacy**: Ensures personal information is protected during error scenarios

### Payment and Transaction Errors
- **Payment Failures**: Graceful handling of payment gateway failures with retry mechanisms
- **Dispute Escalation**: Automatic escalation of unresolved payment disputes
- **Refund Processing**: Automated refund processing for cancelled or disputed jobs
- **Audit Trails**: Complete audit trails for all financial transactions

## Testing Strategy

The testing strategy employs a dual approach combining unit tests for specific scenarios and property-based tests for comprehensive validation:

### Unit Testing Approach
Unit tests focus on:
- **Specific Examples**: Concrete scenarios that demonstrate correct behavior
- **Edge Cases**: Boundary conditions and error scenarios
- **Integration Points**: Interfaces between different system components
- **Error Conditions**: Specific error handling scenarios

### Property-Based Testing Approach
Property tests validate universal properties across all inputs using **fast-check** (JavaScript/TypeScript property-based testing library):

- **Minimum 100 iterations** per property test to ensure comprehensive coverage
- **Random Input Generation**: Generates diverse test cases automatically
- **Universal Property Validation**: Verifies properties hold for all valid inputs
- **Regression Prevention**: Catches edge cases that manual testing might miss

### Property Test Configuration
Each property-based test must:
- Run minimum 100 iterations due to randomization
- Reference its corresponding design document property
- Use the tag format: **Feature: karmnet-ai-platform, Property {number}: {property_text}**
- Generate realistic test data that reflects actual usage patterns

### Test Coverage Requirements
- **Core Matching Algorithm**: Property tests for job-worker matching logic
- **Trust Score Calculation**: Property tests for reputation system accuracy
- **Multi-Channel Interfaces**: Property tests for voice and SMS functionality
- **Payment Verification**: Property tests for payment handling and dispute resolution
- **Location Services**: Property tests for proximity-based matching
- **Offline Functionality**: Property tests for data synchronization and caching

### Integration Testing
- **End-to-End Workflows**: Complete job posting to completion cycles
- **Multi-Channel Coordination**: Testing across voice, SMS, and app interfaces simultaneously
- **External Service Integration**: Testing with SMS providers, payment gateways, and map services
- **Load Testing**: Performance validation under high worker and job volumes

The combination of unit tests and property-based tests ensures both specific correctness and universal property validation, providing comprehensive coverage for the complex informal labor coordination system.