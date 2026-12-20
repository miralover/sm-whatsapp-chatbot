# WhatsApp Merchant Chatbot Techniques

## 1. Project Goal

Build a WhatsApp chatbot for small and medium-sized businesses that can:

- Answer customer questions immediately.
- Retrieve accurate information from the merchant's documents and database.
- Generate quotations and collect the information needed for them.
- Escalate complex or sensitive requests to a human employee.
- Support multiple merchants without leaking data between them.

## 2. Recommended Technology

| Component | Recommended technology |
| --- | --- |
| Programming language | Python 3.12+ |
| API framework | FastAPI |
| WhatsApp integration | Meta WhatsApp Cloud API |
| Language model | Configurable OpenAI-compatible API |
| RAG framework | LlamaIndex or LangChain |
| Embeddings | Provider-supported embedding model |
| Vector database | Qdrant or PostgreSQL with pgvector |
| Relational database | PostgreSQL |
| Background jobs | Redis and Celery or RQ |
| File storage | S3-compatible object storage |
| Deployment | Docker on a VPS or managed container service |
| Observability | Structured logs, metrics, and tracing |

## 3. High-Level Flow

1. A customer sends a WhatsApp message.
2. Meta sends the message to the public FastAPI webhook.
3. The webhook verifies the request signature and returns `200 OK` quickly.
4. The system stores the event with its WhatsApp message ID for idempotency.
5. A background worker identifies the merchant and loads the conversation context.
6. The system classifies the customer's intent.
7. For knowledge questions, RAG retrieves relevant merchant documents.
8. The language model prepares an answer using only approved information.
9. The system sends the reply through the WhatsApp Cloud API.
10. Uncertain, sensitive, or failed requests are transferred to a human.

## 4. Retrieval-Augmented Generation

### Document ingestion

Support merchant documents such as:

- Product and service catalogues
- Pricing sheets
- Frequently asked questions
- Policies
- Business hours and contact details
- Legal document requirement checklists
- Existing quotation templates

The ingestion pipeline should:

1. Extract text from PDF, DOCX, TXT, CSV, and HTML files.
2. Clean repeated headers, footers, and broken formatting.
3. Split text into meaningful sections rather than fixed-size chunks only.
4. Add metadata, including merchant ID, source, category, language, and revision date.
5. Generate embeddings and store them in the vector database.
6. Version documents so old content can be replaced without leaving duplicate results.

### Retrieval

Use hybrid retrieval where possible:

- Semantic search for questions with different wording.
- Keyword search for names, identifiers, prices, and exact terms.
- Metadata filtering by merchant ID and document category.
- Re-ranking to select the most relevant chunks.

Never retrieve documents belonging to another merchant.

### Generation

Provide the model with:

- The customer's current message.
- A concise summary of recent conversation history.
- The highest-quality retrieved passages.
- Merchant tone and response rules.
- A clear instruction to avoid inventing facts.

Require the model to state when information is unavailable rather than guessing. For critical information such as prices, availability, deadlines, and legal requirements, prefer structured source data over generated content.

## 5. Fast Replies

WhatsApp webhooks have limited time to respond. Use this pattern:

- Validate the webhook.
- Check whether the message was already processed.
- Queue the message.
- Return `200 OK`.
- Process retrieval and model generation in a background worker.
- Send the final answer asynchronously.

For complex requests, send a short acknowledgement first:

> I’m checking the latest information and will reply shortly.

## 6. Intent Routing

Classify incoming messages into a small set of intents:

- General question
- Product or service information
- Price or quotation
- Booking or appointment
- Order status
- Complaint
- Human support request
- Unrelated or abusive content

Use deterministic workflows for predictable operations. Reserve RAG and language-model generation for requests that require natural-language understanding.

## 7. Quotation Workflow

Do not allow the model to calculate or finalize a quotation without validation.

A quotation workflow should:

1. Load the merchant's approved services and price rules.
2. Ask only the missing questions.
3. Store each answer in structured fields.
4. Validate required fields and eligibility.
5. Calculate the price with deterministic code.
6. Produce a draft using an approved template.
7. Mark the quotation as provisional when human approval is required.

For legal document services, the chatbot should collect facts but must not provide legal advice or claim that a document is legally sufficient.

## 8. Conversation State

Store only the state required to continue a conversation:

- Merchant ID
- Customer WhatsApp number or an encrypted identifier
- Current intent
- Collected structured fields
- Short conversation summary
- Last relevant messages
- Pending action
- Human handoff status

Use a short-term memory window for language-model context. Keep durable business data in structured database fields rather than relying on conversation text.

## 9. Safety and Accuracy

Apply the following controls:

- Validate the incoming webhook signature.
- Deduplicate messages with the WhatsApp message ID.
- Keep secrets in environment variables or a secret manager.
- Do not log access tokens, complete phone numbers, or sensitive customer messages.
- Restrict tools and database access to the permissions actually required.
- Isolate all vector and database queries by merchant ID.
- Add prompt-injection protection when reading untrusted documents.
- Require confirmation before sending payments, quotations, or sensitive actions.
- Use human approval for legal, medical, financial, or high-value decisions.
- Provide a clear path to human support.

## 10. Prompting Strategy

Use separate prompts for separate tasks:

- Intent classification
- Question answering
- Missing-information detection
- Conversation summarization
- Structured data extraction

The answer-generation prompt should instruct the model to:

- Use retrieved merchant information only.
- Avoid guessing.
- Keep the answer concise and WhatsApp-friendly.
- Ask at most the necessary follow-up questions.
- Preserve the merchant's approved tone.
- Include a human-handoff option for uncertain answers.

## 11. Human Handoff

Escalate when:

- Retrieval confidence is low.
- Retrieved sources disagree.
- The customer asks for information not in the knowledge base.
- The customer requests a negotiation or exception.
- The customer expresses serious dissatisfaction.
- The request involves sensitive advice.
- The customer explicitly asks for a person.
- The AI fails repeatedly.

When escalating, send the complete relevant context to the merchant's support interface without exposing hidden prompts or internal system details.

## 12. Multilingual Support

If the merchant serves multiple language communities:

- Detect the customer's language.
- Store an approved language preference per customer.
- Retrieve language-specific documents when available.
- Answer in the customer's language.
- Do not silently translate prices, policy terms, or legal wording when an exact approved version exists.
- Use a human for important translations that have not been reviewed.

## 13. Monitoring

Track:

- Webhook response time
- Queue latency
- End-to-end reply time
- Retrieval relevance
- Answer-confidence distribution
- Human handoff rate
- Failed WhatsApp sends
- Duplicate message rate
- Token and model cost per merchant
- Quotation completion rate
- Customer satisfaction

Do not use customer message content as unrestricted analytics data. Apply retention and privacy policies.

## 14. Testing Strategy

Create automated tests for:

- Webhook verification and duplicate delivery
- Message parsing for text, buttons, and interactive replies
- Merchant data isolation
- Retrieval from each supported document format
- Outdated-document replacement
- Correct quotation calculations
- Missing-field questions
- Language switching
- Human handoff
- API timeouts and retries
- WhatsApp delivery failures

Maintain a golden evaluation set containing:

- Common customer questions
- Ambiguous questions
- Questions with no answer
- Prompt-injection attempts
- Requests spanning multiple conversation turns
- High-value quotation scenarios

## 15. Recommended Project Structure

```text
app/
  api/
    webhook.py
    admin.py
  services/
    whatsapp.py
    rag.py
    conversation.py
    quotation.py
    handoff.py
  models/
    merchant.py
    customer.py
    message.py
    document.py
  workers/
    ingest_documents.py
    process_message.py
  security/
    signatures.py
  config.py
tests/
  test_webhook.py
  test_rag.py
  test_quotation.py
  test_handoff.py
```

## 16. Minimum Viable Product

The first release should include:

1. WhatsApp text message reception and delivery.
2. Merchant knowledge-document upload.
3. Document extraction, chunking, embedding, and indexing.
4. Merchant-isolated RAG answers.
5. Short conversation history.
6. Human handoff.
7. Basic operational logs and failure alerts.
8. A small set of evaluated merchant questions.

Add pricing calculations, quotation templates, interactive WhatsApp components, multilingual support, and multiple-merchant administration after the basic answer flow is reliable.
