# API Reference

Base URL: http://localhost:3000

---

## Conversation APIs

### POST /conversation
Start new conversation  
Returns:
- conversationId
- token
- expires_in
- streamUrl

---

### POST /conversation/:conversationId
Send message

```json
{ "text": "...", "from": "student" }
