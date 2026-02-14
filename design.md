# Design Document: Jeevan Sahayak – Life-Stage AI Navigator

## Overview

Jeevan Sahayak is a conversational welfare navigator that bridges the gap between citizens in distress and government support schemes. The system uses natural language processing to understand user situations, minimal questioning to extract eligibility parameters, and deterministic matching to connect users with verified welfare schemes.

The architecture follows a pipeline approach: Input → Classification → Extraction → Matching → Calculation → Presentation. Each stage is designed for clarity, accuracy, and empathy, ensuring users receive actionable guidance without hallucinated information.

Key design principles:
- **Empathy-first**: Language and flow acknowledge user distress
- **Minimal friction**: Maximum 3 follow-up questions
- **No hallucination**: All schemes from verified registry
- **Deterministic**: Reproducible matching and calculation
- **Mobile-optimized**: Touch-friendly, progressive disclosure
- **Bilingual**: Full English and Hindi support

## Architecture

The system consists of six core components arranged in a sequential pipeline:

```
User Input → Intent Classifier → Eligibility Extractor → Scheme Matcher → Benefit Calculator → Output Presenter
                                                              ↑
                                                      Scheme Registry (Data Store)
```

### Component Flow

1. **User Input Handler**: Accepts free-text in English or Hindi
2. **Intent Classifier**: Categorizes life event with confidence scoring
3. **Clarification Engine**: Triggers when confidence < 0.7
4. **Eligibility Extractor**: Gathers required parameters (max 3 questions)
5. **Scheme Matcher**: Queries registry with eligibility criteria
6. **Benefit Calculator**: Computes total estimated benefits
7. **Output Presenter**: Formats results using Three Ws framework

### Data Flow

```mermaid
graph TD
    A[User Input] --> B[Language Detection]
    B --> C[Intent Classification]
    C --> D{Confidence >= 0.7?}
    D -->|No| E[Clarification Prompts]
    E --> C
    D -->|Yes| F[Eligibility Extraction]
    F --> G{All Parameters Collected?}
    G -->|No| H[Constraint-Based Question]
    H --> F
    G -->|Yes| I[Scheme Matching]
    I --> J[Benefit Calculation]
    J --> K[Three Ws Presentation]
    K --> L[User Output]
```

## Components and Interfaces

### 1. User Input Handler

**Responsibility**: Accept and normalize user input

**Interface**:
```typescript
interface UserInputHandler {
  acceptInput(text: string): ProcessedInput
  detectLanguage(text: string): Language
}

type Language = 'en' | 'hi'

interface ProcessedInput {
  originalText: string
  language: Language
  normalizedText: string
}
```

**Implementation Notes**:
- Detect language using character set analysis (Devanagari vs Latin)
- Normalize text: trim whitespace, lowercase for English
- Preserve original text for context

### 2. Intent Classifier

**Responsibility**: Categorize user situation into life event types

**Interface**:
```typescript
interface IntentClassifier {
  classify(input: ProcessedInput): IntentResult
}

interface IntentResult {
  lifeEvent: LifeEventType
  confidence: number // 0.0 to 1.0
  alternativeEvents?: LifeEventType[] // if confidence < 0.7
}

enum LifeEventType {
  FARM_LOSS = 'farm_loss',
  HEALTH_EMERGENCY = 'health_emergency',
  FINANCIAL_DISTRESS = 'financial_distress',
  EDUCATION_NEEDS = 'education_needs',
  HOUSING_NEEDS = 'housing_needs',
  DISABILITY_SUPPORT = 'disability_support',
  ELDERLY_CARE = 'elderly_care',
  UNEMPLOYMENT = 'unemployment'
}
```

**Implementation Strategy**:
- Use keyword matching with weighted scoring
- Keywords mapped to life events with confidence weights
- Multiple keyword matches increase confidence
- Return top 3 alternative events when confidence < 0.7

**Example Keywords**:
- Farm loss: "crop", "farm", "drought", "harvest", "agriculture"
- Health emergency: "hospital", "medical", "illness", "treatment", "surgery"
- Financial distress: "debt", "loan", "money", "income", "poverty"

### 3. Clarification Engine

**Responsibility**: Disambiguate unclear intent through targeted questions

**Interface**:
```typescript
interface ClarificationEngine {
  needsClarification(result: IntentResult): boolean
  generatePrompt(result: IntentResult, language: Language): ClarificationPrompt
  processResponse(response: string, prompt: ClarificationPrompt): LifeEventType
}

interface ClarificationPrompt {
  question: string
  options: Array<{
    label: string
    value: LifeEventType
  }>
}
```

**Implementation Notes**:
- Trigger when confidence < 0.7
- Present top 3 alternative events as options
- Use empathetic framing: "I want to help you find the right support. Which situation best describes yours?"
- Single-choice selection for clarity

### 4. Eligibility Extractor

**Responsibility**: Gather required parameters through minimal questioning

**Interface**:
```typescript
interface EligibilityExtractor {
  identifyRequiredParams(lifeEvent: LifeEventType): EligibilityParameter[]
  extractFromInput(input: ProcessedInput, params: EligibilityParameter[]): PartialEligibility
  generateQuestion(param: EligibilityParameter, language: Language): Question
  validateResponse(response: string, param: EligibilityParameter): ValidationResult
}

interface EligibilityParameter {
  name: string
  type: 'number' | 'boolean' | 'enum' | 'string'
  required: boolean
  constraints?: {
    min?: number
    max?: number
    options?: string[]
  }
}

interface PartialEligibility {
  [key: string]: any
  missingParams: EligibilityParameter[]
}

interface Question {
  text: string
  inputType: 'text' | 'number' | 'select' | 'boolean'
  options?: string[]
  validation: ValidationRule
}

interface ValidationResult {
  valid: boolean
  value?: any
  error?: string
}
```

**Implementation Strategy**:
- Define parameter requirements per life event type
- Attempt to extract parameters from original input first
- Only ask questions for missing required parameters
- Limit to 3 questions maximum
- Use constraint-based validation (ranges, enums)
- Provide clear error messages for invalid inputs

**Common Parameters**:
- Age (number, 0-120)
- Income (number, >= 0)
- State/District (enum)
- Family size (number, >= 1)
- BPL card holder (boolean)
- Disability status (boolean)

### 5. Scheme Registry

**Responsibility**: Store and query verified welfare schemes

**Data Structure**:
```typescript
interface SchemeRegistry {
  getAllSchemes(): Scheme[]
  matchSchemes(eligibility: Eligibility, lifeEvent: LifeEventType): Scheme[]
}

interface Scheme {
  id: string
  name: {
    en: string
    hi: string
  }
  description: {
    en: string
    hi: string
  }
  lifeEvents: LifeEventType[]
  eligibilityCriteria: EligibilityCriteria
  benefits: Benefit[]
  requiredDocuments: Document[]
  applicationProcess: ApplicationProcess
  sourceReference: SourceReference
  lastVerified: Date
}

interface EligibilityCriteria {
  rules: EligibilityRule[]
}

interface EligibilityRule {
  parameter: string
  operator: 'eq' | 'lt' | 'lte' | 'gt' | 'gte' | 'in' | 'contains'
  value: any
}

interface Benefit {
  type: 'monetary' | 'service' | 'subsidy' | 'insurance'
  description: {
    en: string
    hi: string
  }
  amount?: number // for monetary benefits
  unit?: string // e.g., "INR", "per month"
}

interface Document {
  name: {
    en: string
    hi: string
  }
  required: boolean
  alternatives?: string[] // alternative documents
}

interface ApplicationProcess {
  locations: Location[]
  onlineUrl?: string
  steps: {
    en: string[]
    hi: string[]
  }
}

interface Location {
  type: 'office' | 'online' | 'bank' | 'post_office'
  name: {
    en: string
    hi: string
  }
  address?: string
}

interface SourceReference {
  url?: string
  documentName?: string
  issuingAuthority: string
}

interface Eligibility {
  [key: string]: any
}
```

**Implementation Notes**:
- Store schemes as structured JSON data
- Implement rule-based matching engine
- All rules must be satisfied for a match (AND logic)
- Support multiple life events per scheme
- Hardcoded data for MVP (no database)

### 6. Scheme Matcher

**Responsibility**: Find schemes matching user eligibility

**Interface**:
```typescript
interface SchemeMatcher {
  match(eligibility: Eligibility, lifeEvent: LifeEventType): MatchResult
}

interface MatchResult {
  matchedSchemes: Scheme[]
  totalSchemes: number
}
```

**Implementation Strategy**:
- Filter schemes by life event type first
- Evaluate each eligibility rule against user data
- Use deterministic rule evaluation
- Return only schemes where ALL rules pass
- Sort results by benefit amount (monetary schemes first)

**Rule Evaluation Logic**:
```typescript
function evaluateRule(rule: EligibilityRule, userData: Eligibility): boolean {
  const userValue = userData[rule.parameter]
  
  switch (rule.operator) {
    case 'eq': return userValue === rule.value
    case 'lt': return userValue < rule.value
    case 'lte': return userValue <= rule.value
    case 'gt': return userValue > rule.value
    case 'gte': return userValue >= rule.value
    case 'in': return rule.value.includes(userValue)
    case 'contains': return userValue.includes(rule.value)
    default: return false
  }
}
```

### 7. Benefit Calculator

**Responsibility**: Compute total estimated benefits

**Interface**:
```typescript
interface BenefitCalculator {
  calculate(schemes: Scheme[]): BenefitSummary
}

interface BenefitSummary {
  totalMonetary: number
  monetaryBreakdown: MonetaryBenefit[]
  nonMonetaryBenefits: NonMonetaryBenefit[]
  assumptions: string[]
}

interface MonetaryBenefit {
  schemeName: string
  amount: number
  unit: string
  frequency?: string // "one-time", "monthly", "annual"
}

interface NonMonetaryBenefit {
  schemeName: string
  description: string
}
```

**Implementation Strategy**:
- Sum all monetary benefits
- Normalize to common unit (INR)
- Handle one-time vs recurring benefits separately
- List non-monetary benefits without aggregation
- Document assumptions for variable benefits
- Use conservative estimates when ranges exist

### 8. Output Presenter

**Responsibility**: Format results using Three Ws framework

**Interface**:
```typescript
interface OutputPresenter {
  present(
    schemes: Scheme[],
    benefitSummary: BenefitSummary,
    language: Language
  ): FormattedOutput
}

interface FormattedOutput {
  disclaimer: string
  summary: string
  schemes: SchemeOutput[]
}

interface SchemeOutput {
  name: string
  whatYouGet: string[] // benefits
  whatToCarry: string[] // documents
  whereToGo: string[] // locations and process
  sourceReference: string
}
```

**Implementation Strategy**:
- Present disclaimer first
- Show benefit summary
- Display each scheme with Three Ws structure
- Use bullet points for readability
- Include source references
- Translate all content to selected language
- Use empathetic, encouraging language

## Data Models

### Hardcoded Scheme Registry (MVP)

For the MVP, we'll include representative schemes across life event categories:

**Example Schemes**:

1. **PM-KISAN (Farmer Support)**
   - Life Event: Farm Loss
   - Eligibility: Farmer, landholding <= 2 hectares
   - Benefit: ₹6,000 per year (₹2,000 per installment, 3 times)
   - Documents: Aadhaar, land records
   - Where: Online portal or local agriculture office

2. **Ayushman Bharat (Health Insurance)**
   - Life Event: Health Emergency
   - Eligibility: BPL card holder OR income < ₹1,00,000/year
   - Benefit: Health insurance up to ₹5,00,000 per family per year
   - Documents: Aadhaar, BPL card or income certificate
   - Where: Empanelled hospitals

3. **PM-SVANidhi (Street Vendor Support)**
   - Life Event: Financial Distress, Unemployment
   - Eligibility: Street vendor with vending certificate
   - Benefit: Working capital loan up to ₹10,000
   - Documents: Aadhaar, vending certificate
   - Where: Designated banks

4. **National Social Assistance Programme - Widow Pension**
   - Life Event: Financial Distress
   - Eligibility: Widow, age 40-59, BPL
   - Benefit: ₹300 per month
   - Documents: Aadhaar, husband's death certificate, BPL card
   - Where: Local panchayat or municipal office

5. **Pradhan Mantri Awas Yojana (Housing)**
   - Life Event: Housing Needs
   - Eligibility: No pucca house, income < ₹18,000/month
   - Benefit: Subsidy up to ₹2,50,000
   - Documents: Aadhaar, income certificate, property documents
   - Where: Online portal or local housing board

### Language Support Data

**Translation Strategy**:
- Store all user-facing strings in both English and Hindi
- Use language code to select appropriate strings
- Maintain parallel data structures for scheme information
- Ensure cultural appropriateness in Hindi translations

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Input Acceptance

*For any* string input (including empty strings, special characters, and multilingual text), the Navigator should accept and process it without throwing errors.

**Validates: Requirements 1.1**

### Property 2: Original Context Preservation

*For any* user input, after processing, the original text should be preserved exactly in the ProcessedInput structure.

**Validates: Requirements 1.3**

### Property 3: Intent Classification Returns Valid Life Event

*For any* processed input, the Intent_Classifier should return a life event type that exists in the defined LifeEventType enum.

**Validates: Requirements 2.1**

### Property 4: Confidence Score Range Invariant

*For any* classification result, the confidence score should be between 0.0 and 1.0 (inclusive).

**Validates: Requirements 2.2**

### Property 5: Low Confidence Triggers Clarification

*For any* classification result where confidence < 0.7, the Navigator should generate clarification prompts.

**Validates: Requirements 2.3**

### Property 6: Clarification Question Limit

*For any* user interaction session, the total number of clarification questions asked should never exceed 3.

**Validates: Requirements 3.2**

### Property 7: Clarification Options Are Valid Life Events

*For any* clarification prompt, all offered options should be valid LifeEventType values.

**Validates: Requirements 3.3**

### Property 8: Clarification Selection Updates Intent

*For any* clarification response, the updated intent classification should match the user's selected option.

**Validates: Requirements 3.4**

### Property 9: Eligibility Extraction Question Limit

*For any* eligibility extraction session, the total number of follow-up questions should never exceed 3.

**Validates: Requirements 4.3**

### Property 10: Asked Parameters Are Required

*For any* question asked by the Eligibility_Extractor, the parameter being requested should be in the list of required parameters for the classified life event.

**Validates: Requirements 4.4**

### Property 11: Invalid Input Validation Fails

*For any* parameter with defined constraints (type, range, enum), providing an invalid value should result in validation failure.

**Validates: Requirements 4.5**

### Property 12: Scheme Matching Correctness

*For any* scheme returned by the matcher, all of its eligibility rules should evaluate to true when applied to the user's eligibility data.

**Validates: Requirements 5.3**

### Property 13: Scheme Data Completeness

*For any* scheme in the Scheme_Registry, it should contain all required fields: name, eligibility criteria, benefits, required documents, application locations, and source references.

**Validates: Requirements 5.5**

### Property 14: Benefit Calculation Determinism

*For any* set of matched schemes, running the Benefit_Calculator multiple times should always produce the same result.

**Validates: Requirements 6.1**

### Property 15: Monetary Benefit Sum Correctness

*For any* set of matched schemes with monetary benefits, the total monetary amount should equal the sum of individual monetary benefit amounts.

**Validates: Requirements 6.2**

### Property 16: Non-Monetary Benefits Separation

*For any* benefit calculation result, non-monetary benefits should appear in a separate list and should not be included in the monetary total.

**Validates: Requirements 6.3**

### Property 17: Three Ws Structure Completeness

*For any* scheme output, it should contain all three sections: "What you get", "What to carry", and "Where to go", each populated with data from the corresponding scheme fields.

**Validates: Requirements 7.1, 7.2, 7.3, 7.4**

### Property 18: Multiple Schemes Separate Presentation

*For any* output with multiple matched schemes, each scheme should have its own complete Three Ws section.

**Validates: Requirements 7.5**

### Property 19: Source Reference Presence

*For any* displayed scheme, the output should include the source reference field from the scheme data.

**Validates: Requirements 8.1, 8.2**

### Property 20: Verification Date Presence

*For any* displayed scheme, the output should include the last verification date.

**Validates: Requirements 8.3**

### Property 21: Bilingual Support

*For any* user interaction, the Navigator should successfully process and respond in both English and Hindi languages.

**Validates: Requirements 1.2, 9.1**

### Property 22: Language Consistency

*For any* selected language, all output elements (prompts, questions, scheme information) should be in that language.

**Validates: Requirements 9.2**

### Property 23: Language Switching

*For any* point in the interaction flow, the user should be able to switch languages and receive subsequent output in the new language.

**Validates: Requirements 9.4**

### Property 24: Acknowledgment Before Questions

*For any* interaction session, acknowledgment messages should appear in the output before any eligibility questions are asked.

**Validates: Requirements 12.2**

## Error Handling

### Error Categories

1. **Input Validation Errors**
   - Invalid parameter values (out of range, wrong type)
   - Unsupported language
   - Malformed input

2. **Classification Errors**
   - Unable to classify intent (all confidence scores very low)
   - Ambiguous input requiring clarification

3. **Matching Errors**
   - No schemes match user eligibility
   - Missing required parameters

4. **System Errors**
   - Scheme registry unavailable
   - Calculation errors

### Error Handling Strategy

**Graceful Degradation**:
- Never crash or show technical error messages
- Always provide user-friendly explanations
- Offer next steps or alternatives

**Specific Handlers**:

1. **Low Confidence Classification** (confidence < 0.3):
   - Message: "I want to make sure I understand your situation correctly. Could you provide a bit more detail about what you're facing?"
   - Action: Request more context before offering clarification options

2. **No Schemes Match**:
   - Message: "Based on the information provided, I couldn't find schemes you're currently eligible for. However, you may want to check with your local [relevant office] for additional support options."
   - Action: Provide contact information for relevant government offices

3. **Missing Required Parameters**:
   - Message: "To find the right schemes for you, I need to know [parameter]. Could you share that information?"
   - Action: Ask specific question with clear validation

4. **Invalid Parameter Value**:
   - Message: "The [parameter] you entered seems incorrect. [Explanation of valid range/format]. Could you try again?"
   - Action: Re-prompt with clear constraints

5. **Maximum Questions Reached**:
   - Message: "Let me work with the information you've provided so far."
   - Action: Proceed with partial eligibility data, may result in fewer matches

6. **Language Detection Failure**:
   - Default to English
   - Offer explicit language selection

### Error Response Format

```typescript
interface ErrorResponse {
  success: false
  error: {
    code: string
    message: {
      en: string
      hi: string
    }
    suggestion?: {
      en: string
      hi: string
    }
    recoverable: boolean
  }
}
```

## Testing Strategy

### Dual Testing Approach

The testing strategy combines unit tests for specific scenarios and property-based tests for universal correctness guarantees.

**Unit Tests**: Focus on specific examples, edge cases, and error conditions
- Specific life event classification examples
- Edge cases (empty input, maximum length input)
- Error handling scenarios
- Disclaimer content verification
- Example scheme matching scenarios

**Property-Based Tests**: Verify universal properties across all inputs
- Input acceptance and preservation
- Confidence score ranges
- Question limits
- Eligibility rule evaluation
- Benefit calculation correctness
- Output structure completeness

Together, these approaches provide comprehensive coverage: unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Framework**: Use `fast-check` for JavaScript/TypeScript implementation

**Test Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with feature name and property number
- Tag format: `Feature: jeevan-sahayak-navigator, Property {N}: {property description}`

**Generator Strategy**:
- Random text generators for user input (various lengths, languages, special characters)
- Random eligibility data generators (valid and invalid values)
- Random scheme generators for matching tests
- Edge case generators (empty, null, boundary values)

### Test Coverage Requirements

**Core Components**:
1. Intent Classifier: 100% coverage of classification logic
2. Eligibility Extractor: All parameter types and validation rules
3. Scheme Matcher: All rule operators and combinations
4. Benefit Calculator: All benefit types and aggregation logic
5. Output Presenter: All output formats and language variants

**Integration Tests**:
- End-to-end flow from input to output
- Language switching during interaction
- Clarification flow
- No-match scenarios

### Property Test Examples

**Property 4: Confidence Score Range**
```typescript
// Feature: jeevan-sahayak-navigator, Property 4: Confidence score between 0 and 1
fc.assert(
  fc.property(
    fc.string(), // random input
    (input) => {
      const processed = inputHandler.acceptInput(input);
      const result = intentClassifier.classify(processed);
      return result.confidence >= 0.0 && result.confidence <= 1.0;
    }
  ),
  { numRuns: 100 }
);
```

**Property 12: Scheme Matching Correctness**
```typescript
// Feature: jeevan-sahayak-navigator, Property 12: All returned schemes satisfy eligibility
fc.assert(
  fc.property(
    eligibilityDataGenerator(), // generates random eligibility data
    lifeEventGenerator(), // generates random life event
    (eligibility, lifeEvent) => {
      const matches = schemeMatcher.match(eligibility, lifeEvent);
      return matches.matchedSchemes.every(scheme => 
        scheme.eligibilityCriteria.rules.every(rule =>
          evaluateRule(rule, eligibility)
        )
      );
    }
  ),
  { numRuns: 100 }
);
```

**Property 15: Monetary Benefit Sum**
```typescript
// Feature: jeevan-sahayak-navigator, Property 15: Total equals sum of parts
fc.assert(
  fc.property(
    fc.array(schemeGenerator()), // generates random schemes
    (schemes) => {
      const summary = benefitCalculator.calculate(schemes);
      const expectedTotal = schemes
        .flatMap(s => s.benefits)
        .filter(b => b.type === 'monetary')
        .reduce((sum, b) => sum + (b.amount || 0), 0);
      return summary.totalMonetary === expectedTotal;
    }
  ),
  { numRuns: 100 }
);
```

### Unit Test Examples

**Disclaimer Content Verification**
```typescript
test('Disclaimer contains required statements', () => {
  const output = presenter.present([], summary, 'en');
  expect(output.disclaimer).toContain('informational');
  expect(output.disclaimer).toContain('not a guarantee');
  expect(output.disclaimer).toContain('verify with official sources');
  expect(output.disclaimer).toContain('final eligibility is determined by scheme administrators');
});
```

**No Schemes Match Scenario**
```typescript
test('No schemes match returns helpful message', () => {
  const eligibility = { age: 25, income: 500000 };
  const result = schemeMatcher.match(eligibility, LifeEventType.FARM_LOSS);
  expect(result.matchedSchemes).toHaveLength(0);
  const output = presenter.present(result.matchedSchemes, summary, 'en');
  expect(output.summary).toContain('couldn\'t find schemes');
  expect(output.summary).toContain('local');
});
```

### Test Data Management

**Scheme Registry Test Data**:
- Maintain separate test registry with known schemes
- Include edge cases: schemes with no monetary benefits, schemes with multiple eligibility rules
- Test with both real scheme data and synthetic data

**Multilingual Test Data**:
- Test strings in both English and Hindi
- Include mixed-language inputs
- Verify translations maintain meaning

### Continuous Validation

- Run property tests on every code change
- Maintain test execution time under 30 seconds
- Track property test failure rates
- Document any property test failures with counterexamples
