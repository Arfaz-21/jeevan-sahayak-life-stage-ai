# Requirements Document

## Introduction

Jeevan Sahayak is a context-aware life-event based welfare navigator that helps users discover and access government welfare schemes. The system accepts natural language descriptions of life situations, classifies intent, extracts eligibility parameters through minimal questioning, matches users against verified schemes, and presents actionable guidance in a clear, empathetic manner.

## Glossary

- **Navigator**: The Jeevan Sahayak system that guides users to welfare schemes
- **Life_Event**: A significant situation in a user's life (e.g., farm loss, health emergency, financial distress)
- **Intent_Classifier**: Component that determines the user's situation category from free-text input
- **Eligibility_Extractor**: Component that gathers required parameters through constraint-based questioning
- **Scheme_Registry**: Verified database of welfare schemes with structured eligibility criteria and benefits
- **Three_Ws_Framework**: Output format showing What you get, What to carry, Where to go
- **Confidence_Score**: Numerical measure of intent classification certainty
- **Clarification_Prompt**: Follow-up question to disambiguate unclear user intent
- **Benefit_Calculator**: Component that deterministically computes total estimated benefits

## Requirements

### Requirement 1: Natural Language Input Processing

**User Story:** As a user in distress, I want to describe my situation in my own words, so that I can get help without navigating complex forms.

#### Acceptance Criteria

1. WHEN a user submits free-text input describing their life situation, THE Navigator SHALL accept and process the input
2. THE Navigator SHALL support input in English and Hindi languages
3. WHEN processing input, THE Navigator SHALL preserve the user's original context and details

### Requirement 2: Intent Classification with Confidence Scoring

**User Story:** As a user, I want the system to understand my situation accurately, so that I receive relevant scheme recommendations.

#### Acceptance Criteria

1. WHEN free-text input is received, THE Intent_Classifier SHALL categorize it into a life event type
2. WHEN classifying intent, THE Intent_Classifier SHALL generate a confidence score between 0 and 1
3. WHEN the confidence score is below 0.7, THE Navigator SHALL trigger clarification prompts
4. THE Intent_Classifier SHALL support multiple life event categories including farm loss, health emergency, financial distress, education needs, and housing needs

### Requirement 3: Clarification and Disambiguation

**User Story:** As a user with an ambiguous situation, I want the system to ask clarifying questions, so that I get accurate recommendations.

#### Acceptance Criteria

1. WHEN confidence score is below 0.7, THE Navigator SHALL present clarification prompts to the user
2. THE Navigator SHALL limit clarification to a maximum of 3 follow-up questions
3. WHEN presenting clarification options, THE Navigator SHALL offer specific life event categories relevant to the user's input
4. WHEN a user selects a clarification option, THE Navigator SHALL update the intent classification accordingly

### Requirement 4: Eligibility Parameter Extraction

**User Story:** As a user, I want to answer only essential questions, so that I can quickly find out what help is available.

#### Acceptance Criteria

1. WHEN intent is classified, THE Eligibility_Extractor SHALL identify required parameters for scheme matching
2. THE Eligibility_Extractor SHALL use constraint-based questioning to gather parameters
3. THE Eligibility_Extractor SHALL limit follow-up questions to a maximum of 3 questions
4. WHEN asking questions, THE Eligibility_Extractor SHALL only request parameters necessary for eligibility determination
5. THE Eligibility_Extractor SHALL validate user responses against expected parameter types and ranges

### Requirement 5: Scheme Matching Against Verified Registry

**User Story:** As a user, I want to see only schemes I'm actually eligible for, so that I don't waste time on irrelevant options.

#### Acceptance Criteria

1. THE Navigator SHALL maintain a Scheme_Registry with verified welfare scheme data
2. WHEN eligibility parameters are collected, THE Navigator SHALL match the user against schemes in the Scheme_Registry
3. THE Navigator SHALL only return schemes where all eligibility criteria are satisfied
4. WHEN no schemes match, THE Navigator SHALL inform the user clearly and suggest alternative resources
5. THE Scheme_Registry SHALL include structured data for each scheme: name, eligibility criteria, benefits, required documents, application locations, and source references

### Requirement 6: Deterministic Benefit Calculation

**User Story:** As a user, I want to know the total value of benefits I can receive, so that I can understand the financial support available.

#### Acceptance Criteria

1. WHEN schemes are matched, THE Benefit_Calculator SHALL compute total estimated benefits deterministically
2. THE Benefit_Calculator SHALL sum monetary benefits across all matched schemes
3. THE Benefit_Calculator SHALL handle non-monetary benefits by listing them separately
4. WHEN benefits depend on variable factors, THE Benefit_Calculator SHALL use conservative estimates and clearly indicate assumptions

### Requirement 7: Three Ws Framework Output

**User Story:** As a user, I want clear actionable guidance, so that I know exactly what to do next.

#### Acceptance Criteria

1. WHEN presenting scheme information, THE Navigator SHALL use the Three_Ws_Framework format
2. THE Navigator SHALL display "What you get" showing all benefits for each scheme
3. THE Navigator SHALL display "What to carry" listing all required documents for each scheme
4. THE Navigator SHALL display "Where to go" providing specific application locations or processes for each scheme
5. WHEN displaying multiple schemes, THE Navigator SHALL present each scheme separately with its own Three Ws information

### Requirement 8: Source Attribution and Transparency

**User Story:** As a user, I want to verify the information provided, so that I can trust the guidance.

#### Acceptance Criteria

1. WHEN displaying scheme information, THE Navigator SHALL include a source reference field for each scheme
2. THE Navigator SHALL provide official government source URLs or document references where available
3. THE Navigator SHALL indicate the last verification date for scheme information

### Requirement 9: Multilingual Support

**User Story:** As a user who prefers Hindi, I want to interact in my preferred language, so that I can understand the guidance clearly.

#### Acceptance Criteria

1. THE Navigator SHALL support user interaction in English and Hindi
2. WHEN a user selects a language, THE Navigator SHALL present all prompts, questions, and output in that language
3. THE Navigator SHALL translate scheme information into the selected language while preserving accuracy
4. THE Navigator SHALL allow users to switch languages at any point in the interaction

### Requirement 10: Informational Disclaimer

**User Story:** As a user, I want to understand the limitations of the system, so that I have appropriate expectations.

#### Acceptance Criteria

1. WHEN a user first interacts with the Navigator, THE Navigator SHALL display a clear disclaimer
2. THE Navigator SHALL state that guidance is informational and not a guarantee of eligibility
3. THE Navigator SHALL advise users to verify information with official sources
4. THE Navigator SHALL indicate that final eligibility is determined by scheme administrators

### Requirement 11: Mobile-First User Experience

**User Story:** As a mobile user, I want a smooth experience on my phone, so that I can access help wherever I am.

#### Acceptance Criteria

1. THE Navigator SHALL be optimized for mobile screen sizes
2. THE Navigator SHALL use touch-friendly interface elements with minimum 44px touch targets
3. THE Navigator SHALL minimize text input requirements through selection-based interactions where possible
4. WHEN displaying information, THE Navigator SHALL use progressive disclosure to avoid overwhelming mobile screens

### Requirement 12: Empathy-First Interaction Design

**User Story:** As a user in a difficult situation, I want to feel understood and supported, so that I have confidence in seeking help.

#### Acceptance Criteria

1. THE Navigator SHALL use empathetic language in all user-facing messages
2. THE Navigator SHALL acknowledge the user's situation before requesting information
3. WHEN users face challenges, THE Navigator SHALL provide encouraging and supportive messaging
4. THE Navigator SHALL avoid bureaucratic or technical jargon in user communications
