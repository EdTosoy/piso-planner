# Phase 3: AI & Automation - Technical Specification

## 1. Overview

Transform Piso Planner into an intelligent financial assistant with automated data entry and personalized guidance.

## 2. Core AI Features

### 2.1 Receipt Scanning (OCR)

**Technology**: GPT-4 Vision API  
**Input**: Photo/camera capture  
**Output**: `{ amount, merchant, date, category, confidence }`

```typescript
// app/api/ocr/scan-receipt/route.ts
export async function POST(request: NextRequest) {
  const formData = await request.formData();
  const image = formData.get('image') as File;
  const base64 = await imageToBase64(image);
  
  const response = await openai.chat.completions.create({
    model: 'gpt-4o',
    messages: [{
      role: 'user',
      content: [
        { type: 'text', text: 'Extract: amount, merchant, date, category as JSON' },
        { type: 'image_url', image_url: { url: `data:image/jpeg;base64,${base64}` }}
      ]
    }],
    response_format: { type: 'json_object' }
  });
  
  return Response.json(JSON.parse(response.choices[0].message.content));
}
```

### 2.2 RAG-Based Personalized Lessons

**Database**: Supabase pgvector extension  
**Embedding Model**: `text-embedding-3-small`  
**LLM**: GPT-4o-mini for generation

**Vector Search Function**:

```sql
CREATE FUNCTION match_lessons(query_embedding vector(1536), match_count int)
RETURNS TABLE (id uuid, content text, similarity float)
LANGUAGE plpgsql AS $$
BEGIN
  RETURN QUERY
  SELECT lessons.id, lessons.content, 
         1 - (lessons.embedding <=> query_embedding) AS similarity
  FROM lessons
  ORDER BY similarity DESC
  LIMIT match_count;
END; $$;
```

### 2.3 Predictive Categorization

**Approach**: Few-shot prompting with GPT-4o-mini

```typescript
export async function predictCategory(note: string): Promise<string> {
  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [
      { role: 'system', content: 'Categorize: Food|Transport|Bills|Shopping|Other' },
      { role: 'user', content: note }
    ]
  });
  return completion.choices[0].message.content;
}
```

### 2.4 AI Weekly Insights

**Trigger**: Supabase cron (every Monday)  
**Process**: Aggregate transactions → GPT-4o analysis → Store in notifications

## 3. Cost Analysis

| Feature | API | Monthly Cost/User |
|---------|-----|-------------------|
| Receipt OCR (10/mo) | GPT-4o Vision | $0.10 |
| RAG Tips (30/mo) | Embeddings + GPT-4o-mini | $0.01 |
| Categorization (30/mo) | GPT-4o-mini | $0.003 |
| Weekly Insights (4/mo) | GPT-4o | $0.12 |
| **Total** | | **~$0.25/user** |

## 4. Privacy & Security

- Anonymize data sent to OpenAI (remove user IDs)
- User opt-out available in settings
- Data retention: OpenAI Zero Data Retention policy for API calls

## 5. Implementation Phases

**Phase 3A (Weeks 1-2)**: Receipt OCR  
**Phase 3B (Weeks 3-4)**: RAG Lessons  
**Phase 3C (Week 5)**: Predictive Categorization  
**Phase 3D (Week 6)**: Weekly Insights + Testing
