# Requirements Document

## Introduction

KarmNet AI is a public AI utility designed to coordinate informal labor in India, where approximately 90% of the workforce consists of daily wage workers, migrant laborers, and short-term workers. The system addresses critical challenges in job discovery, trust, safety, and accessibility for workers who traditionally rely on physical labor chowks, middlemen, and direct contractor relationships.

## Glossary

- **KarmNet_System**: The complete AI-powered platform for informal labor coordination
- **Worker**: Daily wage laborers, migrant workers, helpers, construction workers, cleaners, loaders, farm workers seeking employment
- **Employer**: Contractors, shop owners, farmers, households, or businesses seeking to hire informal workers
- **Labor_Chowk**: Traditional physical gathering places where workers wait for employment opportunities
- **Middleman**: Intermediary who connects workers with employers, often taking a commission
- **Job_Posting**: A request for workers posted by an employer with specific requirements and compensation
- **Trust_Score**: A reputation metric calculated for both workers and employers based on past interactions
- **Voice_Interface**: Audio-based interaction system for workers without smartphone access
- **SMS_Interface**: Text message-based system for basic feature access
- **AI_Coordinator**: The intelligent matching system that pairs workers with suitable job opportunities

## Requirements

### Requirement 1: Job Discovery and Matching

**User Story:** As a worker, I want to find suitable job opportunities quickly without wasting hours searching, so that I can maximize my earning potential and reduce time spent looking for work.

#### Acceptance Criteria

1. WHEN a worker provides their skills and location, THE AI_Coordinator SHALL return relevant job matches within 30 seconds
2. WHEN multiple workers are suitable for a job, THE AI_Coordinator SHALL prioritize based on proximity, skills match, and Trust_Score
3. WHEN no exact matches exist, THE AI_Coordinator SHALL suggest similar opportunities within 5km radius
4. WHEN a job is filled, THE KarmNet_System SHALL immediately remove it from active listings and notify other interested workers
5. THE AI_Coordinator SHALL learn from successful matches to improve future recommendations

### Requirement 2: Multi-Channel Access

**User Story:** As a worker without a smartphone, I want to access job opportunities through voice calls or SMS, so that I can participate in the job market despite limited technology access.

#### Acceptance Criteria

1. WHEN a worker calls the system phone number, THE Voice_Interface SHALL provide job listings in their local language
2. WHEN a worker sends an SMS with their skill keyword, THE SMS_Interface SHALL respond with up to 3 relevant job opportunities
3. WHEN using voice interface, THE KarmNet_System SHALL support Hindi, English, and at least 5 regional languages
4. THE Voice_Interface SHALL allow workers to express interest in jobs through voice commands
5. THE SMS_Interface SHALL provide job details including location, pay, and contact information within 160 characters

### Requirement 3: Trust and Safety System

**User Story:** As a worker, I want to know which employers are trustworthy and pay fairly, so that I can avoid fake job offers and ensure I get paid for my work.

#### Acceptance Criteria

1. WHEN an employer posts a job, THE KarmNet_System SHALL display their Trust_Score and payment history
2. WHEN a job is completed, THE KarmNet_System SHALL collect feedback from both worker and employer
3. WHEN an employer has multiple non-payment complaints, THE KarmNet_System SHALL flag them as high-risk
4. THE Trust_Score SHALL be calculated based on payment reliability, job accuracy, and worker feedback
5. WHEN a worker reports non-payment, THE KarmNet_System SHALL investigate and update employer Trust_Score accordingly

### Requirement 4: Real-Time Job Posting

**User Story:** As an employer, I want to post urgent job requirements and get worker responses quickly, so that I can fill positions when I need immediate help.

#### Acceptance Criteria

1. WHEN an employer posts a job, THE KarmNet_System SHALL make it visible to relevant workers within 2 minutes
2. WHEN a job is urgent (same-day), THE KarmNet_System SHALL prioritize it in worker notifications
3. WHEN workers express interest, THE KarmNet_System SHALL notify the employer immediately
4. THE KarmNet_System SHALL allow employers to specify exact requirements including skills, duration, and pay
5. WHEN posting jobs, THE KarmNet_System SHALL require employers to specify payment terms and method

### Requirement 5: Location-Based Coordination

**User Story:** As a worker, I want to find jobs near my current location, so that I can minimize travel time and costs.

#### Acceptance Criteria

1. WHEN a worker searches for jobs, THE AI_Coordinator SHALL prioritize opportunities within 2km radius
2. WHEN no nearby jobs exist, THE AI_Coordinator SHALL suggest jobs within reasonable commuting distance
3. THE KarmNet_System SHALL provide estimated travel time and cost for each job opportunity
4. WHEN workers are in labor chowks, THE KarmNet_System SHALL identify high-concentration areas for targeted job distribution
5. THE AI_Coordinator SHALL consider public transportation routes when calculating job accessibility

### Requirement 6: Payment Verification

**User Story:** As a worker, I want assurance that I will be paid for completed work, so that I can work with confidence and avoid financial losses.

#### Acceptance Criteria

1. WHEN an employer posts a job, THE KarmNet_System SHALL verify their payment capability through previous history or deposit
2. WHEN work is completed, THE KarmNet_System SHALL facilitate payment confirmation between worker and employer
3. WHEN payment disputes arise, THE KarmNet_System SHALL provide mediation support and evidence tracking
4. THE KarmNet_System SHALL maintain payment records for both workers and employers
5. WHEN employers consistently delay payments, THE KarmNet_System SHALL reduce their job posting priority

### Requirement 7: Skill-Based Matching

**User Story:** As an employer, I want to find workers with specific skills for my job requirements, so that I can ensure quality work and avoid mismatched expectations.

#### Acceptance Criteria

1. WHEN posting a job, THE KarmNet_System SHALL allow employers to specify required skills and experience level
2. WHEN workers register, THE KarmNet_System SHALL capture their skills, experience, and work preferences
3. THE AI_Coordinator SHALL match jobs based on skill compatibility and worker availability
4. WHEN skill verification is needed, THE KarmNet_System SHALL use employer feedback to validate worker capabilities
5. THE KarmNet_System SHALL suggest skill development opportunities to workers based on market demand

### Requirement 8: Offline Capability

**User Story:** As a worker in areas with poor internet connectivity, I want to access basic job information even when offline, so that I don't miss opportunities due to connectivity issues.

#### Acceptance Criteria

1. WHEN internet connectivity is poor, THE KarmNet_System SHALL cache recent job listings for offline access
2. WHEN workers are offline, THE SMS_Interface SHALL continue to function for basic job notifications
3. THE KarmNet_System SHALL sync worker actions and job updates when connectivity is restored
4. WHEN using voice interface, THE KarmNet_System SHALL work over basic phone networks without internet requirement
5. THE KarmNet_System SHALL prioritize essential information for offline storage to minimize data usage

### Requirement 9: Fair Wage Intelligence

**User Story:** As a worker, I want to know fair wage rates for different types of work in my area, so that I can negotiate appropriate compensation and avoid exploitation.

#### Acceptance Criteria

1. THE KarmNet_System SHALL track and analyze wage rates across different job types and locations
2. WHEN a job is posted with below-market wages, THE KarmNet_System SHALL flag it to workers
3. THE AI_Coordinator SHALL provide wage recommendations to employers based on local market rates
4. WHEN wage disputes occur, THE KarmNet_System SHALL provide market rate data for reference
5. THE KarmNet_System SHALL publish anonymous wage trend reports to promote transparency

### Requirement 10: Emergency Job Broadcasting

**User Story:** As an employer with urgent needs, I want to broadcast job requirements to many workers simultaneously, so that I can quickly fill critical positions during emergencies or peak demand.

#### Acceptance Criteria

1. WHEN an employer marks a job as emergency, THE KarmNet_System SHALL broadcast it to all relevant workers within 10km
2. THE KarmNet_System SHALL use multiple channels (voice, SMS, app) simultaneously for emergency broadcasts
3. WHEN workers respond to emergency jobs, THE KarmNet_System SHALL prioritize first-come-first-served selection
4. THE KarmNet_System SHALL charge premium rates for emergency broadcasting to prevent misuse
5. WHEN emergency jobs are posted, THE KarmNet_System SHALL require immediate payment confirmation from employers