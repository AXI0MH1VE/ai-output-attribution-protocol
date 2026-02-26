# Technical Architecture

## Intercept-Validate-Transform (IVT) Pipeline

### Pipeline Stages

#### 1. Intercept

**Objective:** Capture all AI-bound requests at the boundary of compute substrates before they reach the model.

**Implementation Points:**
- iOS: Network Extension API with content filtering
- Android: Accessibility Service or VPN Service for traffic interception
- Kubernetes: Envoy/Istio sidecar with Lua filters or WASM modules
- Local: Process-level syscall hooks or library injection
- Web: Browser extensions with webRequest API

**Data Captured:**
- Raw prompt text
- Request metadata (headers, query params)
- Client identity and authentication context
- Target model endpoint and API version

#### 2. Validate

**Objective:** Authenticate human authorship and verify request integrity.

**Validation Steps:**
1. **Identity Verification:** Confirm authenticated human operator via OAuth2/OIDC
2. **Prompt Hashing:** Generate SHA-256 hash of semantic input
3. **Timestamp Anchoring:** Apply ISO 8601 timestamp with timezone
4. **Model Fingerprinting:** Extract or infer target model ID and version
5. **HMAC Signing:** Generate tamper-evident signature with operator's key

**Failure Modes:**
- Reject unauthenticated requests
- Flag anomalous request patterns (rate, timing, size)
- Alert on HMAC signature mismatches

#### 3. Transform

**Objective:** Inject attribution metadata and enforce protocol compliance.

**Transformation Operations:**
1. **Header Injection:** Add X-Author, X-Model-ID, X-Timestamp, X-HMAC-Signature
2. **Payload Enrichment:** Embed attribution JSON in request body or metadata field
3. **System Prompt Modification:** Prepend RRA framework constraints to prompt
4. **Sanitization:** Strip any pre-existing conflicting attribution claims

**Enforcement Rules:**
- Overwrite any headers claiming AI authorship
- Reject requests with tampered attribution metadata
- Log all transformations to immutable audit trail

---

## Cross-Platform Deployment

### Mobile (iOS)

**Technology:** Network Extension (NEFilterDataProvider)

**Flow:**
1. App registers Network Extension with system
2. Extension intercepts all HTTPS traffic matching LLM API patterns
3. Decrypt TLS (user-consented MITM with installed CA certificate)
4. Apply IVT pipeline
5. Re-encrypt and forward to API endpoint
6. Intercept response and append attribution metadata

**Key Challenges:**
- iOS sandboxing and entitlements
- User consent for certificate trust
- Performance overhead on battery and latency

### Mobile (Android)

**Technology:** Accessibility Service or VPN Service

**Flow (VPN approach):**
1. App establishes local VPN tunnel
2. All device traffic routes through VPN
3. VPN service filters for LLM API endpoints
4. Apply IVT pipeline
5. Forward modified requests to actual endpoints

**Key Challenges:**
- Android permissions and user trust
- Compatibility across OEM-modified Android versions
- Battery and performance optimization

### Cloud (Kubernetes)

**Technology:** Sidecar Proxy (Envoy with Lua or WASM filters)

**Flow:**
1. Deploy sidecar alongside application pod
2. Configure Istio/Linkerd to route egress through sidecar
3. Sidecar intercepts outbound HTTP(S) to LLM APIs
4. Execute IVT pipeline in Lua/WASM filter
5. Forward to upstream API
6. Log attribution metadata to centralized audit store

**Key Advantages:**
- Native K8s integration
- Policy-as-code via CRDs
- Observability with Prometheus/Grafana

### Local AI

**Technology:** Process wrapper or library interposition

**Flow (Ollama example):**
1. Wrap Ollama binary with attribution shim
2. Shim intercepts stdin/API calls
3. Apply IVT pipeline
4. Pass to Ollama core
5. Intercept output and append metadata

**Key Advantages:**
- No external network dependencies
- Full control over local execution
- Minimal latency overhead

---

## Cryptographic Provenance

### Hash Generation

```python
import hashlib
import hmac
from datetime import datetime, timezone

def generate_provenance(prompt: str, author_id: str, model_id: str, secret_key: bytes) -> dict:
    # ISO 8601 timestamp
    timestamp = datetime.now(timezone.utc).isoformat()
    
    # SHA-256 hash of prompt
    prompt_hash = hashlib.sha256(prompt.encode('utf-8')).hexdigest()
    
    # HMAC signature of concatenated metadata
    message = f"{author_id}|{timestamp}|{model_id}|{prompt_hash}"
    signature = hmac.new(secret_key, message.encode('utf-8'), hashlib.sha256).hexdigest()
    
    return {
        "author_id": author_id,
        "timestamp": timestamp,
        "model_id": model_id,
        "prompt_hash": f"sha256:{prompt_hash}",
        "hmac_signature": f"hmac-sha256:{signature}"
    }
```

### Verification

```python
def verify_provenance(provenance: dict, secret_key: bytes) -> bool:
    # Reconstruct message
    message = f"{provenance['author_id']}|{provenance['timestamp']}|{provenance['model_id']}|{provenance['prompt_hash'].split(':')[1]}"
    
    # Recompute HMAC
    expected_sig = hmac.new(secret_key, message.encode('utf-8'), hashlib.sha256).hexdigest()
    provided_sig = provenance['hmac_signature'].split(':')[1]
    
    # Constant-time comparison
    return hmac.compare_digest(expected_sig, provided_sig)
```

---

## Audit Trail Architecture

### Storage Requirements

- **Immutability:** Append-only log with cryptographic chaining
- **Integrity:** Each entry includes hash of previous entry
- **Searchability:** Indexed by author_id, timestamp, model_id
- **Retention:** Configurable retention policy (legal/compliance-driven)

### Log Entry Schema

```json
{
  "log_id": "uuid-v4",
  "timestamp": "2026-02-26T12:34:00.000Z",
  "event_type": "prompt_submitted",
  "author_id": "nicholas.grossi@axiomhive.com",
  "model_id": "openai/gpt-4o/2024-08-06",
  "prompt_hash": "sha256:a3f5b2c...",
  "hmac_signature": "hmac-sha256:d4e6f1a...",
  "client_ip": "203.0.113.42",
  "enforcement_actions": [
    "header_injected",
    "conflicting_attribution_stripped"
  ],
  "previous_entry_hash": "sha256:xyz123..."
}
```

### Violation Alerting

**Webhook Payload:**

```json
{
  "alert_type": "attribution_tampering",
  "severity": "high",
  "timestamp": "2026-02-26T12:34:00.000Z",
  "details": {
    "expected_author": "nicholas.grossi@axiomhive.com",
    "attempted_author": "AI",
    "model_id": "openai/gpt-4o/2024-08-06",
    "enforcement_action": "request_sanitized_and_forwarded"
  }
}
```

---

## Performance Considerations

### Latency Impact

- **Hash computation:** <1ms for typical prompts
- **HMAC signing:** <1ms
- **Header injection:** <1ms
- **Total IVT overhead:** 2-5ms

### Throughput Optimization

- Batch hash computation for multi-turn conversations
- Pre-compute HMAC keys at session initialization
- Use hardware acceleration (AES-NI) where available

### Storage Efficiency

- Compress prompt hashes (store only first 16 bytes for indexing)
- Rotate audit logs to cold storage after retention period
- Use distributed log aggregation (e.g., Kafka, Loki)
