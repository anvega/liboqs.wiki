```mermaid
sequenceDiagram
    participant A as Alice (Encapsulator)
    participant B as Bob (Decapsulator)
    participant KEM as OQS_KEM

    Note over B: Key Generation
    B->>KEM: OQS_KEM_keypair()
    KEM-->>B: public_key, secret_key

    B->>A: Send public_key

    Note over A: Encapsulation
    A->>KEM: OQS_KEM_encaps(public_key)
    KEM-->>A: ciphertext, shared_secret_e

    A->>B: Send ciphertext

    Note over B: Decapsulation
    B->>KEM: OQS_KEM_decaps(ciphertext, secret_key)
    KEM-->>B: shared_secret_d

    Note over A,B: shared_secret_e == shared_secret_d

    Note over A,B: Clean up
    A->>A: OQS_MEM_cleanse(shared_secret_e)
    B->>B: OQS_MEM_cleanse(secret_key, shared_secret_d)