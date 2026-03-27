---
theme: default
title: Why I Stopped Fighting My Backend
info: |
  A talk about being lazy in the right direction.
  FastAPI patterns for teams shipping fast.
author: Sohan Basak
drawings:
  persist: false
transition: slide-left
mdc: true
highlighter: shiki
---

# Why I Stopped Fighting My Backend

### A story about laziness, FastAPI, and making AI write better code for you

<div class="pt-8 text-gray-400">
Sohan Basak · BangPypers · March 2026
</div>

<div class="abs-br m-6 flex gap-2 text-sm opacity-50">
  <a href="https://neuropeek.com">neuropeek.com</a>
</div>

---

# The FastAPI Perception Problem

<v-clicks>

FastAPI is seen as a **small API layer** for ML-heavy or AI-related apps.

"Wrap your model in `/predict`, call it a day."

Full-stack apps? Those get built in Express, Next.js, Rails.

</v-clicks>

<v-click>

<div class="mt-8 text-2xl text-orange-400">
Let's change that.
</div>

</v-click>

<v-click>

<div class="mt-4 text-gray-400">

I've built 200+ API services in Express/Koa/Fastify at Signzy. Plenty of Express at Amazon too (alongside FastAPI). The experience helped me see what FastAPI gets right — and why it deserves more than just the ML corner.

</div>

</v-click>

---
layout: image-right
image: https://neuropeek.com/images/team/Sohan.jpeg
---

# Who I Am

**Sohan Basak**

- Amazon (Alexa), Eder Labs (confidential ML infra)
- Now building **Neuropeek** with Dr. Srikanth Ramaswamy and Sharat Satyanarayana

<div class="mt-4 text-sm text-gray-400">
linkedin.com/in/sohanbasak · x.com/HiSohan
</div>

---
layout: two-cols
---

# Try Our Brain Viewer

**Free. No signup. No waitlist. No tracking.**

We built an interactive 3D brain visualization tool at:

**neuroglance.labs.memebu.com**

<v-click>

<div class="mt-6 p-4 bg-gray-800 rounded text-sm">

If you find it useful, spread the word.

Some bootstrapped founders made this.

That's the only CTA.

</div>

</v-click>

::right::

<div class="flex flex-col items-center justify-center h-full">

<img src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=https://neuroglance.labs.memebu.com" class="rounded" />

<div class="text-sm text-gray-400 mt-4">Scan to try it</div>

</div>

---
layout: center
---

# Disclaimer

<v-clicks>

I'm **not** here to teach you "advanced" tricks

You already know how to build APIs

This is just... clean basics?

The kind of boring stuff that compounds

</v-clicks>

---
layout: center
---

# A Note on "Fast"

<v-clicks>

FastAPI is **not** fast as in execution speed.

(It's fine. It's async Python. It's not Rust.)

FastAPI is fast as in **developer speed**.

</v-clicks>

<v-click>

<div class="mt-8 text-2xl">
Shoutout to <strong>@tiangolo</strong> for getting the naming right.
</div>

</v-click>

---
layout: center
class: text-center
---

# Who You Are

<div class="text-2xl mt-4">
You're already shipping APIs
</div>

<v-clicks>

<div class="text-gray-400 mt-4">Connecting to React/Vue/whatever frontend</div>

<div class="text-gray-400">Moving fast. Iterating constantly.</div>

<div class="text-gray-400">Writing code that AI tools also read and modify</div>

</v-clicks>

---

# A Note on AI-Augmented Coding

<v-clicks>

This talk isn't about the hand-coding era.

Whether you're **vibe coding** — tab-tab-tab, ship it, YOLO —

Or coding manually with your head held high and dignity intact...

</v-clicks>

<v-click>

<div class="mt-8 p-4 bg-gray-800 rounded">

These patterns apply to both.

Actually, they apply **more** to AI-augmented workflows. The AI reads your codebase. The AI generates code that fits your patterns. The AI benefits from clear structure more than you do.

</div>

</v-click>

<v-click>

<div class="mt-4 text-sm text-gray-500">
(Though between us, vibe coding is a cheap thrill. You'll be back to reading the code eventually.)
</div>

</v-click>

---

# The Actual Point of This Talk

<v-clicks>

**Your codebase is now a prompt.**

Claude, Cursor, Copilot — they read your code to write more code.

Smaller, denser, cleaner code = fewer tokens = better AI output.

Good architecture isn't just for humans anymore.

</v-clicks>

<v-click>

<div class="mt-8 p-4 bg-gray-800 rounded">

The right structure means AI generates correct code **by default**.

The wrong structure means AI generates correctly-shaped garbage **faster**.

</div>

</v-click>

---
layout: section
---

# Part 1
## The Problems We're Solving

---
layout: two-cols
---

# The Node Confession

I came from Express. I genuinely loved it.

But three things kept biting me:

<v-clicks>

1. Schema lives in **3 places**
2. Validation **colonizes** every route
3. Config fails at **2am in prod**

</v-clicks>

::right::

<v-click>

```javascript
// Schema #1: Mongoose
const UserSchema = new mongoose.Schema({
  email: { type: String, required: true },
  age:   { type: Number, min: 0 }
});

// Schema #2: Joi
const createUserSchema = Joi.object({
  email: Joi.string().email().required(),
  age:   Joi.number().min(0)
});

// Schema #3: TypeScript
interface User {
  email: string;
  age?: number;
}
```

<div class="text-sm text-gray-400 mt-4">
Three definitions. Three places to update.<br/>
Add a field to one, forget the others.
</div>

</v-click>

---

# The 70/30 Problem

```javascript {all|2-3|5-6|8-9|11-17|all}
app.post('/users', async (req, res) => {
  // Ceremony
  const { error, value } = createUserSchema.validate(req.body);
  if (error) return res.status(400).json({ error: error.details });

  // More ceremony
  if (!req.is('application/json'))
    return res.status(415).json({ error: 'Expected JSON' });

  // Even more ceremony
  const existing = await User.findOne({ email: value.email });
  if (existing) return res.status(409).json({ error: 'Already exists' });

  try {
    const user = await User.create(value);  // <-- actual logic
    res.json(user);
  } catch (e) {
    res.status(500).json({ error: 'Something went wrong' });
  }
});
```

<v-click>

<div class="text-orange-400 text-xl mt-4">
70% ceremony. 30% actual logic.
</div>

</v-click>

---

# The Config Time Bomb

```javascript
const PORT = process.env.PORT || 3000;        // string or number? who knows
const DB_URL = process.env.DATABASE_URL;       // undefined if missing. silent.
const MAX = parseInt(process.env.MAX_RETRIES); // NaN if unset. also silent.
```

<v-clicks>

You deploy.

Everything works.

Three weeks later, someone hits a code path that uses `MAX_RETRIES`.

It's `NaN`.

It's 2am.

You're on call.

</v-clicks>

---
layout: center
---

# "But Claude writes the boilerplate for me now"

<v-click>

<div class="text-2xl mt-4">
"But Claude <span class="line-through text-gray-500">writes</span> <span class="text-red-400">hallucinates</span> the boilerplate for me now"
</div>

</v-click>

<v-clicks>

Yes. And it will **try to maintain** schema in three places.

Until about 10,000 lines of code.

(In the AI era, that's not a lot.)

Then it starts guessing which schema is the source of truth.

**AI amplifies architecture quality. It doesn't replace it.**

</v-clicks>

---
layout: section
---

# Part 2
## The FastAPI Approach

---
layout: center
class: text-center
---

# The FastAPI Pitch
### (in one slide)

<div class="grid grid-cols-3 gap-8 mt-8">

<div v-click class="p-4 bg-gray-800 rounded">
<div class="text-3xl mb-2">1</div>
<div class="text-sm">Schema defined once</div>
</div>

<div v-click class="p-4 bg-gray-800 rounded">
<div class="text-3xl mb-2">0</div>
<div class="text-sm">Validation code in routes</div>
</div>

<div v-click class="p-4 bg-gray-800 rounded">
<div class="text-3xl mb-2">Startup</div>
<div class="text-sm">Config fails loud, not at 2am</div>
</div>

</div>

---

# One Schema, Used Everywhere

```python {all|1-4|6-9|11-17}
# Enum with autocomplete in IDE and generated clients
class Personality(str, Enum):
    interviewer = "interviewer"
    senior_dev  = "senior-dev"

# API input - validation, docs, AND type hints in one place
class RoastRequest(BaseModel):
    code: str = Field(min_length=1, max_length=5000)
    personality: Personality

# DB model - same patterns, same mental model
class RoastRecord(Base):
    __tablename__ = "roasts"
    id          = Column(Integer, primary_key=True)
    code        = Column(Text, nullable=False)
    personality = Column(String(50), nullable=False)
```

<v-click>

<div class="text-green-400 mt-4">
Pydantic for API. SQLAlchemy for DB. One mental model.
</div>

</v-click>

---

# Shoutout: Pydantic

```python
from pydantic import BaseModel, Field
```

<v-clicks>

The Pydantic team is doing God's work.

They rewrote the validation core in **Rust**.

So we get Python ergonomics with Rust-level validation speed.

You don't appreciate it until you've benchmarked the alternatives.

</v-clicks>

<v-click>

<div class="mt-8 p-4 bg-gray-800 rounded">
<strong>@samuelcolvin</strong> and team — thank you for writing all that Rust so we don't have to.
</div>

</v-click>

---

# Shoutout: pydantic-settings

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    PG_CONN_STR: str                    # Required - no default, crashes if missing
    DEBUG: bool = False                  # Optional with default
    MAX_CONNECTIONS: int = 10            # Auto-parses "10" from .env to int

    class Config:
        env_file = ".env"

settings = Settings()  # Validates on import
```

<v-clicks>

- Auto-reads from `.env` files
- Auto-parses types: `"true"` → `True`, `"10"` → `10`
- Missing required vars = immediate crash with clear message
- Sensible fallbacks via defaults

</v-clicks>

<v-click>

<div class="mt-4 p-4 bg-orange-900 rounded">

**Caveat:** If you don't define a type, it won't parse properly. `MAX: int` parses `"10"` to `10`. Without the type hint, you get the string `"10"`.

</div>

</v-click>

---

# The Whole Route

```python
@router.post("/roast", response_model=RoastResponse)
async def create_roast(payload: RoastRequest, db: Session = Depends(get_db)):
    roast_text = await llm.roast(payload.code, payload.personality)
    record = RoastRecord(**payload.model_dump(), result=roast_text)
    db.add(record)
    db.commit()
    return record
```

<v-clicks>

- No validation code
- No try/except for bad input
- No manual 422 response
- FastAPI reads type hints. Handles it.

</v-clicks>

<v-click>

<div class="mt-6 p-4 bg-green-900 rounded">
<strong>AI angle:</strong> This is the entire context Claude needs. 7 lines. No ceremony to hallucinate.
</div>

</v-click>

---
layout: section
---

# Part 3
## Stacking Small Advantages

None of these are revolutionary on their own.

Each one saves 5 minutes.

They compound.

---

# Advantage 1: Clean Operation IDs

<div class="grid grid-cols-2 gap-8">

<div>

**Default FastAPI:**

```
POST /roast → create_roast_roast_post
```

Your generated TypeScript client:

```typescript
client.createRoastRoastPost()
```

<div class="text-red-400 mt-4">Nobody wants to type this. Claude doesn't want to either.</div>

</div>

<div v-click>

**With configuration:**

```python
# app/utils/api_utils.py
def use_route_names_as_operation_ids(
    app: FastAPI
) -> None:
    for route in app.routes:
        if isinstance(route, APIRoute):
            route.operation_id = route.name
```

Now:

```typescript
client.createRoast()  // clean
```

</div>

</div>

---

# Operation IDs: The Setup

This needs to be called **after** all routes are registered:

```python {all|5-6|8}
# app/main.py
import app.routes as routes

# First: register all routers
add_routers_from_package(app, routes)

# Then: clean up operation IDs
use_route_names_as_operation_ids(app)
```

<v-click>

<div class="mt-8 p-4 bg-blue-900 rounded">

**Why this matters for AI:**

When Claude reads your frontend code calling `client.createRoast()`, it immediately knows to look for `async def create_roast()` in the backend.

No mental mapping. No confusion. Direct correspondence.

</div>

</v-click>

---

# Advantage 2: Auto Router Discovery

### This is a pattern we developed. People don't use it.

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

**The typical way (we all do this):**

```python
# main.py - grows forever
from app.routes import users
from app.routes import items
from app.routes import orders
from app.routes import admin
from app.routes import reports
from app.routes import webhooks
# ... keep adding imports

app.include_router(users.router)
app.include_router(items.router)
app.include_router(orders.router)
app.include_router(admin.router)
# ... someone WILL forget one
```

</div>

<div v-click>

**Auto discovery:**

```python
# main.py - this is it. forever.
import app.routes as routes
add_routers_from_package(app, routes)
```

Add a file with `router = APIRouter()`.

It's registered.

Delete the file.

It's gone.

<div class="text-green-400 mt-4">
The manifest maintains itself.
</div>

</div>

</div>

---

# Auto Router Discovery: The Code

```python {all|4|6-8|10-15}
# app/utils/api_utils.py
def add_routers_from_package(app, package):
    # Walk through submodules in the package
    for _, module_name, _ in pkgutil.iter_modules(package.__path__, package.__name__ + "."):
        # Import the submodule
        submodule = importlib.import_module(module_name)

        # Find all APIRouter instances in the module
        for name, member in inspect.getmembers(submodule):
            if name.startswith("_"):
                continue
            if isinstance(member, APIRouter):
                # Auto-register!
                app.include_router(member)
```

<v-click>

<div class="mt-4 text-gray-400">

**Convention:** Any file in `app/routes/` with a `router = APIRouter()` gets included automatically.

No imports to maintain. No manifest to update. Just add a file.

</div>

</v-click>

---

# Advantage 3: Structured Error Handling

```python {all|1-12|14-23}
# app/errors.py
class ErrorCode(Enum):
    """Application-specific error codes"""
    ERROR_BAD_REQUEST = 400
    ERROR_NOT_FOUND = 404
    ERROR_UNAUTHORIZED = 401
    ERROR_FORBIDDEN = 403
    ERROR_UNPROCESSABLE_ENTITY = 422
    ERROR_TOO_MANY_REQUESTS = 429
    ERROR_INTERNAL_SERVER = 500
    ERROR_NOT_IMPLEMENTED = 501
    ERROR_UNIQUE_VIOLATION = 422

class ApplicationError(Exception):
    def __init__(
        self,
        status: ErrorCode = ErrorCode.ERROR_BAD_REQUEST,
        errorMessage: str = "Bad Request",
        errorCode: int = None
    ):
        if errorCode is None:
            errorCode = int(status.value)
        self.status = status
        self.errorMessage = errorMessage
        self.errorCode = errorCode
```

---

# Error Handling: Global Exception Handler

```python
# app/main.py
@app.exception_handler(ApplicationError)
async def application_error_handler(request: Request, exc: ApplicationError):
    return ORJSONResponse(
        status_code=exc.status.value,
        content={
            "message": exc.errorMessage,
            "errorCode": exc.errorCode,
            "status": exc.status.name
        },
    )
```

<v-click>

**Using it in routes:**

```python
@router.get("/{user_id}")
async def get_user(user_id: str, session: AsyncSession = Depends(get_session)):
    user = await session.get(AppUserModel, user_id)
    if not user:
        raise ApplicationError(
            status=ErrorCode.ERROR_NOT_FOUND,
            errorMessage=f"User {user_id} not found"
        )
    return user
```

</v-click>

---

# Type Hints + AI = Fast Failure

<div class="grid grid-cols-2 gap-8">

<div>

**When AI generates wrong code:**

```python
# AI wrote this (wrong type)
@router.post("/users")
async def create_user(
    user: dict,  # ← wrong!
    session: AsyncSession = Depends(get_session)
):
    ...
```

Runtime error. Maybe. Eventually.

</div>

<div v-click>

**With proper type hints:**

```python
# AI wrote this (wrong type)
@router.post("/users")
async def create_user(
    user: UserCreate,  # ← Pydantic model
    session: AsyncSession = Depends(get_session)
):
    ...
```

If AI passes wrong data:

```json
{
  "detail": [
    {
      "loc": ["body", "email"],
      "msg": "field required",
      "type": "value_error.missing"
    }
  ]
}
```

</div>

</div>


---
layout: section
---

# Part 4
## Background Tasks

### (With Important Caveats)

---

# Advantage 4: Background Tasks

Return fast. Persist later. No queue infrastructure.

```python {all|1-8|10-13|15-18}
async def send_welcome_email(email: str, username: str):
    """
    Background task - runs AFTER response is sent.
    In production: SendGrid, SES, SMTP, etc.
    """
    logger.info(f"Sending welcome email to {email}")
    await asyncio.sleep(1)  # Simulate email sending
    logger.info(f"Welcome email sent to {email}")

@router.post("/")
async def create_user(
    user: UserCreate,
    background_tasks: BackgroundTasks,
    session: AsyncSession = Depends(get_session),
):
    new_user = AppUserModel(**user.model_dump())
    session.add(new_user)
    await session.commit()

    # Queued - runs after response
    background_tasks.add_task(send_welcome_email, user.email, user.username)

    return new_user  # Client gets this immediately
```

---

# BackgroundTasks: When to Use

<div class="grid grid-cols-2 gap-8">

<div>

### Good Use Cases

<v-clicks>

- Sending emails/notifications
- Writing audit logs
- Updating search indexes
- Firing webhooks
- Quick cache invalidation
- Analytics tracking

</v-clicks>

</div>

<div>

### Bad Use Cases

<v-clicks>

- Long-running ML jobs
- Video processing
- Tasks that need retries
- Tasks that need progress tracking
- Tasks that need to survive restarts
- Anything over ~30 seconds

</v-clicks>

</div>

</div>

---

# BackgroundTasks: The Caveats

<div class="p-6 bg-red-900 rounded mt-4">

### BackgroundTasks is NOT a replacement for:

<v-clicks>

- **Celery** — when you need distributed task queues, retries, scheduling
- **Temporal** — when you need durable execution, workflow orchestration
- **Redis Queue (RQ)** — when you need persistence across restarts
- **Dramatiq** — when you need reliability guarantees

</v-clicks>

</div>

<v-click>

<div class="mt-8 p-4 bg-gray-800 rounded">

**Rule of thumb:**

If the task failing silently would be a problem → use a real queue.

If "fire and forget" is acceptable → BackgroundTasks is perfect.

</div>

</v-click>

---
layout: section
---

# Part 5
## SSE Streaming

### You probably don't need WebSockets

---

# Server-Sent Events vs WebSockets

<div class="grid grid-cols-2 gap-8 mt-8">

<div>

### WebSockets

- Bidirectional
- Complex connection management
- Need reconnection logic
- Great for: chat, games, collaboration

</div>

<div>

### Server-Sent Events (SSE)

- Server → Client only
- Just HTTP
- Browser handles reconnection
- Great for: notifications, progress, **LLM streaming**

</div>

</div>

<v-click>

<div class="mt-8 p-4 bg-blue-900 rounded text-center">

For LLM token streaming, SSE is almost always the right choice.

Simpler. Works everywhere. No WebSocket library needed.

</div>

</v-click>

---

# SSE Streaming: Token by Token

```python {all|4-8|9-23}
# app/routes/stream.py
async def generate_tokens(text: str, delay: float = 0.05) -> AsyncGenerator[str, None]:
    """Simulate token-by-token streaming output."""
    for word in text.split():
        yield f"data: {word}\n\n"  # SSE format
        await asyncio.sleep(delay)
    yield "data: [DONE]\n\n"

@router.get("/sse")
async def stream_sse():
    """
    Use this pattern for:
    - LLM token streaming
    - Real-time progress updates
    - Live data feeds
    """
    sample_text = "Hello this is streaming from FastAPI"
    return StreamingResponse(
        generate_tokens(sample_text),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "Connection": "keep-alive"},
    )
```

---

# SSE Streaming: Progress Updates

```python
async def generate_progress(total_steps: int = 10) -> AsyncGenerator[str, None]:
    """Stream progress for a long-running task."""
    for step in range(1, total_steps + 1):
        progress = (step / total_steps) * 100
        data = json.dumps({
            "step": step,
            "total": total_steps,
            "progress": progress
        })
        yield f"data: {data}\n\n"
        await asyncio.sleep(0.3)
    yield f"data: {json.dumps({'status': 'complete'})}\n\n"

@router.get("/progress")
async def stream_progress():
    return StreamingResponse(
        generate_progress(),
        media_type="text/event-stream",
    )
```

---

# SSE: Frontend Consumption

```typescript {all|1-4|6-16}
// It's just fetch + ReadableStream
const response = await fetch('/stream/sse');
const reader = response.body!.getReader();
const decoder = new TextDecoder();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;

  const lines = decoder.decode(value).split('\n\n').filter(Boolean);
  for (const line of lines) {
    const data = line.replace('data: ', '');
    if (data === '[DONE]') break;
    appendToken(data);  // Update UI token by token
  }
}
```

<v-click>

<div class="mt-4 text-gray-400">
No socket.io. No reconnection library. Just native browser APIs.
</div>

</v-click>

---
layout: section
---

# Part 6
## TypeScript Client Generation

### This is bigger than you think

---

# Auto-Generated TypeScript Client

What I thought of as a "trick" is actually a pretty decent architectural decision
<v-click>

<div class="px-4 py-2 bg-gray-800 rounded mb-4 text-sm">

I believe writing frontend before backend is the right approach (rare W from **@theo**).

But the API isn't an afterthought. **The API is designed in the domain of the API** — resources, operations, contracts. **The frontend is designed in the domain of the user** — flows, interactions, experiences.

Both matter. They just speak different languages.

</div>

</v-click>

<div class="grid grid-cols-2 gap-8">

<div>

**What you get:**

<v-clicks>

- TypeScript types from Pydantic models
- Type-safe client methods
- **Frontend-side validation** synced with backend
- IDE autocomplete for all endpoints
- Compile-time errors when API changes

</v-clicks>

</div>

<div v-click>

```bash
# One command
npm run generate

# Uses @hey-api/openapi-ts
# Reads /openapi.json
# Generates typed client
```

</div>

</div>

---

# The Full Chain

```mermaid {scale: 0.7}
flowchart LR
    A[Pydantic Model] --> B[OpenAPI Spec]
    B --> C[TS Types]
    C --> D[Type-Safe Client]
    D --> E[Frontend Validation]

    style A fill:#3b82f6
    style B fill:#8b5cf6
    style C fill:#ec4899
    style D fill:#f97316
    style E fill:#22c55e
```

<div class="grid grid-cols-2 gap-8 mt-4">

<div class="text-sm">

**Left to right:**
- Define once in Python
- FastAPI generates OpenAPI spec
- `npm run generate` creates TypeScript

</div>

<div class="text-sm">

**What transfers:**
- Required/optional fields
- Min/max lengths, patterns
- Enums, nested types
- All expressible in OpenAPI

</div>

</div>

<v-click>

<div class="mt-4 p-4 bg-gray-800 rounded text-sm">

**Old days:** TypeScript errors highlighted in red the places that need updating. Useful.

**Now:** TypeScript errors are a godsend. Run the LLM in a loop until they're all resolved. The compiler is the oracle. The AI is the worker.

</div>

</v-click>

---

# What Gets Generated

<div class="grid grid-cols-2 gap-8">

<div>

**Your Python:**

```python
class UserCreate(BaseModel):
    username: str
    full_name: str
    email: str

@router.post("/")
async def create_user(
    user: UserCreate
) -> AppUserModel:
    ...
```

</div>

<div v-click>

**Generated TypeScript:**

```typescript
// Types - auto-generated
export interface UserCreate {
  username: string;
  full_name: string;
  email: string;
}

// Client method - auto-generated
export const createUser = (
  data: UserCreate
): CancelablePromise<AppUserModel> => {
  return __request(OpenAPI, {
    method: 'POST',
    url: '/users/',
    body: data,
  });
};
```

</div>

</div>

---

# package.json Setup

```json
{
  "scripts": {
    "generate": "openapi-ts --input http://localhost:8000/openapi.json --output ./src/client"
  },
  "devDependencies": {
    "@hey-api/openapi-ts": "^0.45.0"
  }
}
```

<v-click>

<div class="mt-8 p-4 bg-gray-800 rounded">

**Workflow:**

1. Make backend changes
2. Run the dev server
3. `npm run generate`
4. TypeScript compiler tells you what broke

No manual type updates. No forgetting to sync. The schema is the contract.

</div>

</v-click>

---
layout: section
---

# Part 7
## The AI Development Angle

---

# Your Codebase is a Prompt

<div class="grid grid-cols-2 gap-8">

<div>

**What AI sees in Express:**

<v-clicks>

- Schema in 3 places (which one to update?)
- 40-line routes (lots to hallucinate)
- Validation buried in middleware
- Types that might be out of sync

</v-clicks>

</div>

<div>

**What AI sees in this FastAPI setup:**

<v-clicks>

- One schema source of truth
- 7-line routes (less to get wrong)
- Types are the validation
- Clean operation IDs matching function names

</v-clicks>

</div>

</div>

---

# The Config Problem for AI

<v-click>

When AI breaks one of the three schema definitions:

</v-click>

<v-clicks>

In the next prompt, it doesn't know which one is the source of truth.

It's now at the mercy of the next token probability.

**It's a random number generator picking which schema to trust.**

</v-clicks>

<v-click>

<div class="mt-8 p-4 bg-red-900 rounded">

With one schema, there's no ambiguity. AI can't pick the wrong one.

</div>

</v-click>

---

# Token Math

<div class="p-8 bg-gray-800 rounded">

**Express route with validation:** ~40 lines

**FastAPI equivalent:** ~7 lines

</div>

<v-clicks>

Across a codebase, that's roughly **25% fewer tokens** (YMMV*)

25% less context means:

- **Fewer rate limits hit** when using Claude/GPT APIs
- **Lower costs** on API bills
- **More room** in the context window for actual reasoning

</v-clicks>

<v-click>

<div class="mt-4 p-4 bg-green-900 rounded">

Smaller, denser code = AI understands more with less.

</div>

</v-click>

---

# When AI Gets It Wrong

<div class="grid grid-cols-2 gap-8">

<div>

**Without type hints:**

AI generates wrong code → runs → fails somewhere → vague error → you debug

</div>

<div v-click>

**With Pydantic + type hints:**

AI generates wrong code → FastAPI validates → clear error message:

```json
{
  "detail": [{
    "loc": ["body", "email"],
    "msg": "value is not a valid email",
    "type": "value_error.email"
  }]
}
```

AI reads error → fixes it → next attempt works

</div>

</div>

<v-click>

<div class="mt-8 p-4 bg-green-900 rounded">

Type hints create a feedback loop. AI fails fast, learns, and converges on correct code faster.

</div>

</v-click>

---
layout: section
---

# Part 8
## Putting It All Together

---

# The Full Pattern

```python {all|1-3|4-8|9-16}
@router.get("/roast/stream")
@rate_limit(calls=5, period=60)     # Declarative rate limiting
@audit_log(action="roast.stream")   # Declarative audit logging
async def stream_roast(
    code: str,
    personality: Personality,       # Enum - validated automatically
    background_tasks: BackgroundTasks,
    user: User = Depends(current_user),  # Typed dependency injection
):
    async def token_stream():
        chunks = []
        async for token in llm.roast_stream(code, personality):
            chunks.append(token)
            yield f"data: {json.dumps({'token': token})}\n\n"
        background_tasks.add_task(persist_roast, code, "".join(chunks))
    return StreamingResponse(token_stream(), media_type="text/event-stream")
```

---

# Everything In One Route

<v-clicks>

- **Operation ID** → `streamRoast` in TypeScript client
- **Router** → auto-discovered, no manifest
- **Validation** → type hints, automatic
- **Auth** → typed dependency, visible in signature
- **Rate limiting** → decorator, declarative
- **Audit logging** → decorator, declarative
- **Streaming** → generator + StreamingResponse
- **Background task** → persists after stream closes
- **Error handling** → global exception handler

</v-clicks>

<v-click>

<div class="mt-4 p-4 bg-green-900 rounded">
17 lines. Everything is declared. Nothing is hidden in middleware magic.
</div>

</v-click>

---
layout: center
---

# Summary: The Patterns

| Pattern | What it means |
|---------|--------------|
| Auto operation IDs | Function name = client method name |
| Router auto-discovery | Add file = get route (our pattern) |
| TypeScript codegen | Types + validation sync automatically |
| Strict config | Missing env = startup crash, not 2am |
| Structured errors | Consistent error format, global handler |
| BackgroundTasks | Fire-and-forget (use queues for serious work) |
| SSE Streaming | LLM tokens stream, no WebSocket needed |
| Type hints | AI fails fast, errors are clear |

---
layout: center
---

# The Philosophy

<v-clicks>

These patterns exist so you can spend time on what matters.

The product. The users. The thing that's actually hard.

Not wiring. Not ceremony. Not debugging schema drift at 2am.

</v-clicks>

<v-click>

<div class="text-xl mt-8 text-gray-400">
(More time for attending meetings where you're not marked optional and you have no clue what they're about.)
</div>

</v-click>

<v-click>

<div class="text-3xl mt-8 text-orange-400">
Be lazy. Just be lazy in the right direction.
</div>

</v-click>

---
layout: two-cols
---

# The Boilerplate

Everything from this talk is open source.

```bash
git clone github.com/sohanbasak/fastapi-boilerplate
cp .env.example .env
docker compose up
```

<div class="mt-4 text-gray-400">
API at :8000<br/>
Docs at :8000/docs<br/>
`npm run generate` for TypeScript client
</div>

::right::

<div class="flex flex-col items-center justify-center h-full">

<img src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=https://github.com/sohanbasak/fastapi-boilerplate" class="rounded" />

<div class="text-sm text-gray-400 mt-4">Scan for GitHub repo</div>

</div>

---
layout: center
class: text-center
---

# Thanks!

<div class="text-2xl mt-8">
Questions? Arguments? Roasts?
</div>

<div class="mt-8 text-gray-400">

Sohan Basak

[linkedin.com/in/sohanbasak](https://linkedin.com/in/sohanbasak) · [x.com/HiSohan](https://x.com/HiSohan)

</div>

<div class="mt-4 text-gray-400">

**Neuropeek** · [neuropeek.com](https://neuropeek.com)

</div>

<div class="mt-8 text-sm text-gray-500">
Slides made with Slidev · Boilerplate on GitHub
</div>
