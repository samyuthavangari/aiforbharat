# Design Document: JanSahay AI - Voice-First Multilingual Public Service Assistant

## Overview

JanSahay AI is designed as a microservices-based, cloud-native platform that provides voice-first, multilingual access to government services for Indian citizens. The system employs an offline-first architecture to handle poor connectivity scenarios while leveraging modern AI technologies for natural language understanding and personalized recommendations.

The platform consists of five core services: Voice Processing, Natural Language Processing, Recommendation Engine, Scheme Database, and Session Management, all orchestrated through an API Gateway that handles multi-platform access.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Mobile App]
        B[Web App]
        C[WhatsApp Bot]
    end
    
    subgraph "API Gateway"
        D[Load Balancer & Router]
        E[Authentication]
        F[Rate Limiting]
    end
    
    subgraph "Core Services"
        G[Voice Processing Service]
        H[NLP Service]
        I[Recommendation Engine]
        J[Session Management]
    end
    
    subgraph "Data Layer"
        K[Scheme Database]
        L[Cache Layer]
        M[Analytics Store]
    end
    
    subgraph "External Services"
        N[Government APIs]
        O[Language Models]
        P[Monitoring]
    end
    
    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    F --> I
    F --> J
    G --> H
    H --> I
    I --> K
    J --> L
    K --> N
    H --> O
    I --> M
    G --> P
    H --> P
    I --> P
```

### Offline-First Architecture

The system implements an offline-first approach with three tiers of functionality:

1. **Tier 1 (Fully Offline)**: Cached FAQ responses, basic scheme information, and eligibility calculators
2. **Tier 2 (Low Bandwidth)**: Compressed text responses, simplified recommendations using cached data
3. **Tier 3 (Full Connectivity)**: Complete voice processing, real-time scheme updates, and personalized recommendations

## Components and Interfaces

### Voice Processing Service

**Responsibilities:**
- Speech-to-text conversion for Indian languages
- Text-to-speech synthesis with natural-sounding voices
- Audio preprocessing and noise reduction
- Voice activity detection

**Key Interfaces:**
```
POST /voice/transcribe
- Input: Audio stream, language preference
- Output: Transcribed text, confidence score

POST /voice/synthesize  
- Input: Text, language, voice parameters
- Output: Audio stream, metadata

GET /voice/languages
- Output: Supported languages and voice options
```

**Technology Stack:**
- IndicWhisper for multilingual ASR (based on research findings)
- IndicVoices-R dataset for TTS training
- WebRTC for real-time audio processing
- Audio compression for low-bandwidth scenarios

### Natural Language Processing Service

**Responsibilities:**
- Intent recognition and entity extraction
- Multilingual query understanding
- Context management across conversation turns
- Query clarification and disambiguation

**Key Interfaces:**
```
POST /nlp/understand
- Input: Text query, session context, language
- Output: Intent, entities, confidence, clarification needs

POST /nlp/clarify
- Input: Clarification response, original context
- Output: Updated intent and entities

GET /nlp/supported-languages
- Output: Language capabilities and models
```

**Technology Stack:**
- Transformer-based multilingual models (mBERT/IndicBERT)
- Custom fine-tuned models for government domain
- Named Entity Recognition for personal information extraction
- Contextual embedding for session continuity

### Recommendation Engine

**Responsibilities:**
- Scheme ranking based on user profile and needs
- Eligibility assessment using rule-based logic
- Bias detection and fairness monitoring
- Personalization without permanent data storage

**Key Interfaces:**
```
POST /recommend/schemes
- Input: User profile, query context, location
- Output: Ranked schemes, eligibility scores, explanations

POST /recommend/eligibility
- Input: Scheme ID, user information
- Output: Eligibility status, required documents, alternatives

GET /recommend/explain/{recommendation_id}
- Output: Detailed explanation of recommendation logic
```

**Algorithm Design:**
- Multi-criteria decision analysis (MCDA) for scheme ranking
- Rule-based eligibility engine with fuzzy matching
- Collaborative filtering for similar user patterns (anonymized)
- Bias detection using demographic parity metrics

### Session Management Service

**Responsibilities:**
- Temporary session data storage
- Cross-platform session continuity
- Privacy-compliant data handling
- Session timeout and cleanup

**Key Interfaces:**
```
POST /session/create
- Input: Platform identifier, language preference
- Output: Session token, expiry time

PUT /session/{session_id}/update
- Input: Session data, context updates
- Output: Success confirmation

DELETE /session/{session_id}
- Input: Session identifier
- Output: Cleanup confirmation
```

## Data Models

### User Session Model
```
UserSession {
  sessionId: string
  platform: enum [mobile, web, whatsapp]
  language: string
  createdAt: timestamp
  expiresAt: timestamp
  context: {
    currentIntent: string
    entities: map[string]any
    conversationHistory: array[Message]
    userProfile: TemporaryProfile
  }
}
```

### Scheme Model
```
Scheme {
  schemeId: string
  name: map[string]string  // multilingual names
  description: map[string]string
  eligibilityCriteria: array[Criterion]
  requiredDocuments: array[Document]
  benefitAmount: number
  applicationProcess: array[Step]
  geographicScope: array[string]
  targetDemographics: array[string]
  lastUpdated: timestamp
}
```

### Recommendation Model
```
Recommendation {
  recommendationId: string
  schemeId: string
  relevanceScore: number
  eligibilityScore: number
  explanation: map[string]string
  requiredActions: array[Action]
  alternativeSchemes: array[string]
  generatedAt: timestamp
}
```

### Temporary Profile Model
```
TemporaryProfile {
  age: number (optional)
  location: string (optional)
  occupation: string (optional)
  familySize: number (optional)
  incomeRange: string (optional)
  specialCategories: array[string] (optional)
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Voice Processing Properties

**Property 1: Multilingual Speech Recognition**
*For any* audio input in a supported Indian language, the Voice_Interface should correctly transcribe the speech to text and identify the language
**Validates: Requirements 1.1**

**Property 2: Text-to-Speech Synthesis**
*For any* text input and language preference, the Voice_Interface should generate natural-sounding speech in the specified language
**Validates: Requirements 1.2**

**Property 3: Noise Filtering**
*For any* audio input with background noise, the Voice_Interface should extract clear speech that produces equivalent transcription results to clean audio
**Validates: Requirements 1.3**

**Property 4: Voice Recognition Error Handling**
*For any* invalid or corrupted audio input, the JanSahay_System should provide alternative input methods and clear error messages
**Validates: Requirements 1.4**

### Language Support Properties

**Property 5: Language Coverage**
*For any* of the 10 specified Indian languages, the JanSahay_System should be able to process input and generate output in that language
**Validates: Requirements 2.1**

**Property 6: Language Preference Persistence**
*For any* session where a language is selected, all subsequent interactions should maintain that language preference until explicitly changed
**Validates: Requirements 2.2**

**Property 7: Multilingual Intent Understanding**
*For any* query expressing the same intent in different supported languages, the NLP_Engine should extract equivalent intent and entities
**Validates: Requirements 2.3**

**Property 8: Automatic Language Detection**
*For any* input in a supported language without explicit language specification, the JanSahay_System should correctly identify the language
**Validates: Requirements 2.5**

### Natural Language Processing Properties

**Property 9: Information Extraction**
*For any* open-ended query containing citizen information, the NLP_Engine should extract all relevant entities and context about the citizen's situation
**Validates: Requirements 3.1**

**Property 10: Context Understanding**
*For any* query containing location, family size, income level, or occupation information, the NLP_Engine should correctly extract and categorize these entities
**Validates: Requirements 3.2**

**Property 11: Ambiguity Handling**
*For any* ambiguous query that lacks sufficient information for scheme recommendation, the JanSahay_System should ask appropriate clarifying questions
**Validates: Requirements 3.3**

**Property 12: Linguistic Variation Robustness**
*For any* set of queries expressing the same intent using different phrasing or colloquial expressions, the NLP_Engine should recognize them as equivalent
**Validates: Requirements 3.4**

**Property 13: Technical Term Simplification**
*For any* response containing technical terms, the JanSahay_System should provide explanations using simpler, more accessible language
**Validates: Requirements 3.5**

### Recommendation Engine Properties

**Property 14: Scheme Ranking**
*For any* citizen profile, the Recommendation_Engine should rank schemes by relevance and eligibility likelihood in descending order
**Validates: Requirements 4.1**

**Property 15: Benefit Prioritization**
*For any* set of equally relevant schemes, the Recommendation_Engine should prioritize those with higher benefit amounts or simpler application processes
**Validates: Requirements 4.2**

**Property 16: Recommendation Explainability**
*For any* scheme recommendation, the JanSahay_System should provide a transparent explanation referencing the citizen's profile or needs
**Validates: Requirements 4.3**

**Property 17: Geographic Filtering**
*For any* citizen location, the Recommendation_Engine should only recommend schemes that are available in that geographic area
**Validates: Requirements 4.4**

**Property 18: Alternative Scheme Suggestion**
*For any* citizen profile with no exact scheme matches, the JanSahay_System should suggest similar or alternative schemes with clear explanations
**Validates: Requirements 4.5**

### Eligibility Assessment Properties

**Property 19: Eligibility Verification**
*For any* scheme and citizen profile, the JanSahay_System should correctly assess eligibility based on the scheme's criteria
**Validates: Requirements 5.1**

**Property 20: Document Requirements**
*For any* confirmed eligible scheme, the JanSahay_System should provide a complete list of required documents in simple language
**Validates: Requirements 5.2**

**Property 21: Alternative Document Guidance**
*For any* missing required document, the JanSahay_System should suggest alternative documents or procedures to obtain the missing document
**Validates: Requirements 5.3**

**Property 22: Uncertain Eligibility Guidance**
*For any* case where eligibility cannot be definitively determined, the JanSahay_System should recommend contacting relevant authorities with specific guidance
**Validates: Requirements 5.5**

### Low-Bandwidth and Offline Properties

**Property 23: Low-Bandwidth Mode Activation**
*For any* poor connectivity scenario, the JanSahay_System should automatically switch to low-bandwidth mode and serve cached FAQ responses
**Validates: Requirements 6.1**

**Property 24: Response Format Prioritization**
*For any* low-bandwidth session, the JanSahay_System should prioritize text responses over voice synthesis to reduce data usage
**Validates: Requirements 6.2**

**Property 25: Scheme Information Caching**
*For any* frequently accessed scheme information, the JanSahay_System should cache it locally and serve it without requiring network access
**Validates: Requirements 6.3**

**Property 26: Data Synchronization**
*For any* session where connectivity is restored after being lost, the JanSahay_System should sync with updated scheme information
**Validates: Requirements 6.4**

**Property 27: Offline Information Access**
*For any* previously viewed scheme information, the JanSahay_System should provide offline access even without internet connectivity
**Validates: Requirements 6.5**

### Cross-Platform Properties

**Property 28: Session Continuity**
*For any* session started on one platform, switching to another platform should maintain session context and conversation history where technically possible
**Validates: Requirements 7.4**

**Property 29: Functional Consistency**
*For any* query submitted across different platforms (mobile, web, WhatsApp), the JanSahay_System should provide equivalent functionality and results
**Validates: Requirements 7.5**

### Privacy and Data Protection Properties

**Property 30: Session-Level Data Processing**
*For any* personal information collected during a session, the JanSahay_System should process it only within that session without permanent storage
**Validates: Requirements 8.1**

**Property 31: Automatic Data Deletion**
*For any* session that ends or expires, the JanSahay_System should automatically delete all personal information associated with that session
**Validates: Requirements 8.2**

**Property 32: Data Transmission Encryption**
*For any* data transmitted between user devices and servers, the JanSahay_System should use proper encryption protocols
**Validates: Requirements 8.3**

**Property 33: Data Minimization**
*For any* scheme recommendation request, the JanSahay_System should collect only the minimum personal data necessary to generate relevant recommendations
**Validates: Requirements 8.4**

### Accessibility Properties

**Property 34: Alternative Input Methods**
*For any* scenario where voice input fails or is unavailable, the JanSahay_System should provide alternative input methods (text, touch, etc.)
**Validates: Requirements 9.3**

**Property 35: Multi-Modal Information Access**
*For any* piece of information, the JanSahay_System should provide access through multiple modalities (voice, text, visual) when technically feasible
**Validates: Requirements 9.5**

### Bias Prevention and Fairness Properties

**Property 36: Bias Detection in Recommendations**
*For any* set of recommendations generated, the Recommendation_Engine should apply bias detection algorithms and flag potential demographic bias
**Validates: Requirements 10.1**

**Property 37: Service Quality Equality**
*For any* user groups with different languages, locations, or demographic factors, the JanSahay_System should provide equivalent response quality and accuracy
**Validates: Requirements 10.3**

**Property 38: Marginalized Community Inclusion**
*For any* citizen profile that matches criteria for marginalized community schemes, the JanSahay_System should include those schemes in recommendations
**Validates: Requirements 10.4**

**Property 39: Automatic Bias Correction**
*For any* detected bias in recommendation patterns, the JanSahay_System should automatically adjust algorithms to ensure more equitable outcomes
**Validates: Requirements 10.5**

## Error Handling

### Voice Processing Errors
- **Audio Quality Issues**: Implement noise reduction and request re-recording for poor quality audio
- **Language Detection Failures**: Provide language selection options when automatic detection fails
- **TTS Synthesis Errors**: Fall back to text responses when voice synthesis fails

### NLP Processing Errors
- **Intent Recognition Failures**: Ask clarifying questions and provide example queries
- **Entity Extraction Errors**: Request specific information when entities cannot be extracted
- **Context Loss**: Maintain conversation history and allow users to restart conversations

### Recommendation Engine Errors
- **No Matching Schemes**: Provide general information about available scheme categories
- **Eligibility Calculation Errors**: Recommend manual verification with authorities
- **Data Inconsistencies**: Log errors and provide cached fallback recommendations

### System-Level Errors
- **Service Unavailability**: Implement circuit breakers and graceful degradation
- **Database Connectivity**: Use cached data and inform users of limited functionality
- **External API Failures**: Provide offline alternatives and retry mechanisms

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of voice processing with known inputs and expected outputs
- Edge cases in NLP processing (empty queries, special characters, very long inputs)
- Error conditions and exception handling
- Integration points between services
- Specific scheme eligibility scenarios with known outcomes

**Property-Based Tests** focus on:
- Universal properties that hold across all valid inputs
- Comprehensive input coverage through randomization
- Cross-language consistency in processing
- Bias detection across demographic variations
- Session management across different usage patterns

### Property-Based Testing Configuration

**Technology Stack**: 
- **Python**: Use Hypothesis library for property-based testing
- **JavaScript/TypeScript**: Use fast-check library for property-based testing
- **Java**: Use jqwik library for property-based testing

**Test Configuration**:
- Minimum 100 iterations per property test to ensure statistical significance
- Each property test must include a comment tag referencing its design document property
- Tag format: **Feature: jansahay-ai, Property {number}: {property_text}**
- Custom generators for Indian language text, audio samples, and citizen profiles
- Bias detection tests with demographic stratification

**Example Property Test Structure**:
```python
@given(indian_language_audio_sample(), supported_language())
def test_multilingual_speech_recognition(audio_sample, expected_language):
    """Feature: jansahay-ai, Property 1: Multilingual Speech Recognition"""
    result = voice_interface.transcribe(audio_sample)
    assert result.detected_language == expected_language
    assert result.confidence > 0.8
    assert len(result.transcribed_text) > 0
```

### Integration Testing
- End-to-end user journey testing across all platforms
- Cross-service communication validation
- Performance testing under various network conditions
- Accessibility compliance testing with assistive technologies

### Bias and Fairness Testing
- Demographic parity testing across user groups
- Recommendation quality consistency across languages and regions
- Inclusive scheme coverage validation
- Algorithmic audit trails for bias detection and correction