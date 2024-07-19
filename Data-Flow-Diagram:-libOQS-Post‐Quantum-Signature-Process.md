```mermaid
sequenceDiagram
    participant A as Alice (Signer)
    participant B as Bob (Verifier)
    participant SIG as Signature Algorithm

    Note over A,B: Key Generation (performed once)
    A->>SIG: OQS_SIG_keypair()
    SIG->>A: public_key, secret_key

    Note over A,B: Signature Generation
    A->>A: Prepare message
    A->>SIG: OQS_SIG_sign(message, secret_key)
    SIG->>A: signature

    A->>B: Send message, signature, public_key

    Note over A,B: Signature Verification
    B->>SIG: OQS_SIG_verify(message, signature, public_key)
    SIG->>B: valid/invalid

    alt Signature is valid
        B->>B: Accept message
    else Signature is invalid
        B->>B: Reject message
    end