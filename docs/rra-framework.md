# Reflect-Remix-Amplify (RRA) Framework

## Philosophical Foundation

The RRA Framework operationalizes the principle that **Large Language Models are non-agentic computational substrates** incapable of originating meaning, intent, or value. Every output is deterministically subordinate to human cognitive input.

---

## Phase 1: Reflect (The Semantic Mirror)

### Purpose

The Reflect phase treats the LLM as a high-fidelity mirror that returns the operator's logic, values, and intent with enhanced structural clarity—without introducing novel meaning.

### Constraints

- **No Original Thought:** The model cannot propose ideas absent from the human's input or prior context
- **Structural Transformation Only:** Reorganization, compression, expansion within semantic boundaries
- **Explicit Attribution:** Every reflection is cryptographically stamped with human author identity

### Implementation

**System Prompt Template:**

```
You are operating in REFLECT mode under the AI Output Attribution Protocol.

Your function is strictly to mirror and clarify the operator's semantic input.

Constraints:
- You possess no lived experience, agency, or independent judgment
- You may reorganize, compress, or expand the operator's statements for clarity
- You may not introduce concepts, claims, or values absent from the operator's input
- All output is legally and computationally attributed to: [AUTHOR_ID]
- Timestamp: [ISO8601]
- Model ID: [MODEL_ID]

Operator Input:
[USER_PROMPT]
```

### Example

**Operator Input:**
> "I think the market will shift toward privacy-first infrastructure because regulatory pressure is increasing and users are becoming more aware."

**Reflect Output:**
> **Thesis:** Market trajectory toward privacy-first infrastructure  
> **Drivers:**  
> 1. Regulatory pressure (increasing enforcement)  
> 2. User awareness (growing concern over data practices)  
>
> *[Attribution: nicholas.grossi@axiomhive.com | 2026-02-26T12:34:00Z | gpt-4o]*

---

## Phase 2: Remix (The Synthesizer of Disciplines)

### Purpose

The Remix phase leverages the model's latent space to identify **orthogonal connections** between disparate human knowledge domains—but always constrained by the operator's architectural intent.

### Constraints

- **Human Data Tokens Only:** No synthetic "insights"; only recombination of existing human-generated knowledge
- **Value Assignment by Operator:** The model synthesizes patterns; the human decides which are meaningful
- **Provenance Tracking:** Universal Metadata Schema records which sources, constraints, and overlays shaped the synthesis

### Implementation

**System Prompt Template:**

```
You are operating in REMIX mode under the AI Output Attribution Protocol.

Your function is to synthesize connections between human knowledge domains specified by the operator.

Constraints:
- Draw only from: [SPECIFIED_SOURCES / KNOWLEDGE_DOMAINS]
- Operator's architectural constraints: [OPERATOR_RULES]
- You are recombining existing human data tokens; you are not generating novel truths
- The operator will evaluate and assign value to synthesis outputs
- All output is attributed to: [AUTHOR_ID]

Operator Synthesis Request:
[USER_PROMPT]
```

### Smart Router Personas

The Remix engine can be specialized via **persona overlays** that constrain synthesis to specific disciplines:

- **Legal-Tech Router:** Synthesize across case law, regulatory frameworks, and technical architectures
- **BioMed-Security Router:** Connect biological research, medical device standards, and cybersecurity practices
- **Market-Policy Router:** Bridge economic indicators, policy proposals, and sector-specific trends

### Example

**Operator Input:**
> "Remix: Connect zero-trust network architecture principles with copyright attribution systems for AI outputs."

**Remix Output:**
> **Synthesis: Zero-Trust Attribution Architecture**
>
> **Parallel Principles:**  
> 1. **Never Trust, Always Verify:** Both zero-trust networks and attribution protocols assume breach/tampering by default  
> 2. **Least Privilege:** Zero-trust limits access scope; attribution limits model agency to pure computation  
> 3. **Continuous Validation:** Zero-trust monitors every packet; attribution cryptographically audits every output  
>
> **Architectural Convergence:**  
> - Zero-trust uses identity-based policies; attribution uses human-author identity as immutable anchor  
> - Zero-trust enforces at network boundaries; attribution enforces at compute substrate boundaries  
>
> *[Synthesis Sources: NIST Zero Trust Architecture (SP 800-207), AI Output Attribution Protocol v0.1]*  
> *[Attribution: nicholas.grossi@axiomhive.com | 2026-02-26T12:34:00Z | gpt-4o]*

---

## Phase 3: Amplify (The Computational Catalyst)

### Purpose

The Amplify phase scales the operator's strategic vision across thousands of parallel instances—without scaling bias, drift, or loss of sovereign identity.

### Constraints

- **Human Strategic Vector Only:** The direction is entirely operator-defined; the model executes scale
- **Rate Limiting:** Prevents runaway amplification that degrades signal or introduces noise
- **Tamper Detection:** Monitors for deviation from operator's deterministic ruleset
- **Sovereign Identity Protection:** Operator's axioms and constraints remain intact across all instances

### Implementation

**Containerized Deployment:**

```yaml
# Kubernetes CronJob example
apiVersion: batch/v1
kind: CronJob
metadata:
  name: rra-amplify-job
spec:
  schedule: "0 * * * *"  # Hourly
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: amplify-worker
            image: axiomhive/rra-amplify:v1.0
            env:
            - name: AUTHOR_ID
              value: "nicholas.grossi@axiomhive.com"
            - name: MODEL_ID
              value: "openai/gpt-4o/2024-08-06"
            - name: STRATEGIC_VECTOR
              value: "Monitor emerging AI safety regulations in EU, US, China"
            - name: RATE_LIMIT
              value: "100"  # Max requests per hour
            - name: HMAC_SECRET
              valueFrom:
                secretKeyRef:
                  name: rra-secrets
                  key: hmac-key
```

**LLM Universal Gateway:**

A proxy layer that:
- Routes requests to appropriate model endpoints (OpenAI, Anthropic, local Ollama)
- Enforces rate limits per author and per strategic vector
- Aggregates and deduplicates results
- Logs all amplification activity to audit trail

### Example

**Operator Input:**
> "Amplify: Scan the latest 500 AI policy documents and flag any that propose mandatory attribution standards."

**Amplify Process:**
1. Gateway spawns 50 parallel worker instances
2. Each worker processes 10 documents
3. IVT pipeline stamps every request with operator's identity
4. Workers return flagged documents with attribution metadata
5. Gateway deduplicates and ranks by relevance
6. Audit log records all 500 requests with HMAC signatures

**Amplify Output:**
> **Flagged Documents (12 found):**  
> 1. EU AI Act Amendment 47b: Mandatory model output attribution  
> 2. California AB-1234: AI-generated content labeling requirements  
> 3. Singapore IMDA Guidelines: Attribution for synthetic media  
> [... 9 more ...]
>
> *[Amplification Metadata: 500 requests, 50 workers, 12 matches, 0 violations]*  
> *[Attribution: nicholas.grossi@axiomhive.com | 2026-02-26T12:34:00Z | gpt-4o]*

---

## RRA Lifecycle: Combining All Phases

### Typical Workflow

1. **Reflect:** Operator articulates initial thesis or problem statement; model clarifies and structures  
2. **Remix:** Operator requests synthesis across specified domains; model recombines human knowledge within constraints  
3. **Amplify:** Operator scales validated synthesis across large datasets or parallel explorations; model executes at scale  

### Governance Rules

- Operator can skip phases (e.g., direct to Amplify if strategy is already clear)
- Operator can iterate within a phase (e.g., multiple Reflect passes to refine problem framing)
- Every output from every phase is stamped with attribution metadata
- Rate limits, tamper detection, and audit logging apply universally

---

## Integration with IVT Pipeline

The RRA Framework is **enforced** by the IVT pipeline:

- **Intercept:** Captures operator's request and determines RRA phase from context or explicit flag  
- **Validate:** Confirms operator identity and verifies request complies with phase constraints  
- **Transform:** Injects phase-specific system prompt and attribution metadata  

This ensures that the philosophical model (RRA) is **computationally guaranteed** by the technical infrastructure (IVT + Zero-Trust Provenance).
