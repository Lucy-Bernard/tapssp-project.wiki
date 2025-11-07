# 🦀 Systems Programming Concepts Adherence

## Project: Plant Care CLI - AI-Driven Plant Diagnostic System
**Architecture**: Hexagonal (Ports & Adapters)  
**Type**: CLI Tool with TUI elements

---

##  Core Requirements

### 1. CLI/TUI Tool

This is a **command-line interface (CLI)** application with Terminal UI (TUI) elements.

**Evidence:**
- **File**: `src/main.rs` - CLI entry point using Clap
- **File**: `src/cli/commands.rs` - All command implementations
- **Crates Used**:
  ```toml
  clap = { version = "4.5", features = ["derive"] }  # CLI framework
  console = "0.15"      # Terminal styling
  indicatif = "0.17"    # Progress bars and spinners
  dialoguer = "0.11"    # Interactive prompts
  ```

**Commands Implemented** (7 total):
- `add` - Add plants with image identification
- `list` - List plant collection
- `show` - Display plant details
- `diagnose` - Interactive AI diagnosis
- `history` - View diagnosis history
- `care` - Generate care schedules
- `delete` - Remove plants

**Example Usage**:
```bash
cargo run -- diagnose <plant-id> --problem "leaves turning brown"
```

---

## 🎯 "Systems" Topics

### 2. **Using LLMs: Simple RAG System**

**What It Does**: Implements a Retrieval-Augmented Generation (RAG) pattern for plant diagnostics.

**Files Demonstrating This**:

#### **Primary Files**:
- **`src/adapters/ai_adapter.rs`** (Lines 1-175)
    - OpenRouter API integration
    - Prompt loading from file system
    - Chat completion handling
    - Functions:
        - `generate_diagnosis_code()` - Generates Rhai code from diagnosis context
        - `generate_care_schedule()` - Creates plant care instructions

- **`src/prompts/diagnosis_kernel_prompt.txt`**
    - System prompt for diagnostic kernel
    - Defines Rhai code generation rules
    - Specifies action types (GET_PLANT_VITALS, ASK_USER, LOG_STATE, CONCLUDE)

- **`src/prompts/plant_care_prompt.txt`**
    - System prompt for care schedule generation
    - Expert botanist persona with structured output

#### **RAG Pattern Implementation**:

**Retrieval Phase**:
```rust
// File: src/services/diagnosis_service.rs (Lines 175-189)
pub async fn run_diagnosis_cycle() {
    // 1. Retrieve context from database
    let plant = self.plant_repo.get_by_id(&session.plant_id, user_id).await?;

    // 2. Build diagnosis context with plant vitals, conversation history
    let diagnosis_context = session.diagnosis_context;

    // 3. Pass context to LLM
    let code = self.ai_adapter
        .generate_diagnosis_code(&diagnosis_context)
        .await?;
}
```

**Augmentation Phase**:
```rust
// File: src/domain/diagnosis_session.rs (Lines 27-44)
pub fn new(plant_id: String, initial_prompt: String) -> Self {
    let context = serde_json::json!({
        "initial_prompt": initial_prompt,
        "conversation_history": [...],  // Previous Q&A
        "state": {},                     // Tracked hypotheses
        "plant_vitals": {                // Retrieved plant data
            "name": "...",
            "care_schedule": {...}
        }
    });
}
```

**Generation Phase**:
- LLM generates Rhai code based on augmented context
- Code determines next diagnostic action
- Multi-turn conversation maintains state

**Context Sources**:
1. **Plant Database** (`src/repositories/plant_repository.rs`)
    - Plant species information
    - Care requirements
2. **Conversation History** (in-memory state)
    - Previous questions and answers
    - User responses
3. **Diagnostic State** (JSON context)
    - Current hypotheses
    - Confidence levels
4. **System Prompts** (`src/prompts/`)
    - Expert knowledge
    - Diagnostic strategies

---

### 3. **Database Access: SQLite**

**What It Does**: Uses SQLite for persistent storage with async operations.

**Primary Files**:

#### **Database Configuration**:
- **`src/config/database.rs`** (Lines 1-86)
    - SQLite connection pooling
    - Async database initialization
    - Schema creation
    - Uses SQLx crate for compile-time checked queries

#### **Repository Pattern Implementation**:
- **`src/repositories/plant_repository.rs`** (Lines 1-167)
    - CRUD operations for plants
    - Functions:
        - `create()` - Insert new plant
        - `get_by_id()` - Retrieve plant with ownership checks
        - `get_all_by_user()` - List user's plants
        - `delete()` - Remove plant
        - `update()` - Modify plant data

- **`src/repositories/diagnosis_repository.rs`** (Lines 1-151)
    - Diagnosis session persistence
    - JSON storage for complex diagnostic context
    - Functions:
        - `create()` - Start new session
        - `get_by_id()` - Retrieve session
        - `get_all_by_plant_id()` - History queries
        - `update()` - Save conversation progress

#### **Schema** (Created in `database.rs`):
```sql
-- Plants table
CREATE TABLE IF NOT EXISTS plants (
                                      id TEXT PRIMARY KEY,
                                      user_id TEXT NOT NULL,
                                      name TEXT NOT NULL,
                                      care_schedule TEXT NOT NULL,  -- JSON
                                      image_url TEXT,
                                      created_at TEXT NOT NULL,
                                      updated_at TEXT NOT NULL
)

-- Diagnosis sessions table
CREATE TABLE IF NOT EXISTS diagnosis_sessions (
                                                  id TEXT PRIMARY KEY,
                                                  plant_id TEXT NOT NULL,
                                                  status TEXT NOT NULL,
                                                  diagnosis_context TEXT NOT NULL,  -- JSON with RAG context
                                                  created_at TEXT NOT NULL,
                                                  updated_at TEXT NOT NULL,
                                                  FOREIGN KEY (plant_id) REFERENCES plants(id)
    )
```

#### **SQLx Integration**:
```toml
sqlx = { version = "0.8", features = ["runtime-tokio-rustls", "sqlite", "chrono", "uuid"] }
```

**Key Features**:
-  Async/await operations
- Connection pooling
- Type-safe queries
- JSON column support for complex data
- Foreign key constraints
- Automatic schema migration

---

### 4. **Security and Sandboxing**

**What It Does**: Implements a **sandboxed code execution environment** for AI-generated diagnostic code.

**Primary File**: **`src/adapters/sandbox_executor.rs`** (Lines 1-360)

#### **Security Architecture**:

**Rhai Sandbox**:
```toml
rhai = "1.17"  # Rust-like scripting language with no I/O
```

**Security Features Implemented**:
```rust
// File: src/adapters/sandbox_executor.rs (Lines 1-31)
/*!
 * SANDBOX EXECUTOR
 *
 * ## Security Features:
 *
 * - **No file system access** - Rhai engine has no I/O capabilities
 * - **No network access** - Cannot make external calls
 * - **No OS access** - Cannot execute shell commands
 * - **Memory safe** - Runs within Rust's memory safety guarantees
 */

pub struct SandboxExecutor {
    engine: Engine,  // Isolated Rhai execution engine
}
```

#### **Execution Flow**:
```rust
// Lines 58-85
pub async fn execute_code(&self, code: &str, params: &JsonValue) -> Result<ExecutionResult> {
    // 1. Create isolated scope
    let mut scope = Scope::new();

    // 2. Convert context to Rhai-compatible format (no raw pointers)
    let diagnosis_map = self.json_to_rhai_map(params)?;

    // 3. Execute in sandbox (cannot escape)
    let result_value: Dynamic = self.engine
        .eval_with_scope(&mut scope, code)?;

    // 4. Validate and extract result
    let action = DiagnosisAction::from_str(action_str)?;
    self.validate_payload(&action, &payload)?;
}
```

#### **Why This Matters**:
- AI-generated code could be malicious
- Sandbox prevents:
    - ❌ Reading `/etc/passwd`
    - ❌ Making network requests to exfiltrate data
    - ❌ Executing shell commands
    - ❌ Accessing file system
    - ❌ Memory corruption

**Example Sandboxed Code**:
```rust
// AI generates this code - runs safely in sandbox
let diagnosis_context = params["diagnosis_context"];

if diagnosis_context["plant_vitals"] == () {
    let result = #{"action": "GET_PLANT_VITALS", "payload": #{}};
    result
} else {
    let result = #{"action": "ASK_USER", "payload": #{"question": "..."}};
    result
}
```

---

### 5. **Data Manipulation/Visualization**

**What It Does**: Transforms and presents complex data structures for user consumption.

**Primary Files**:

#### **Data Transformation**:
- **`src/dto.rs`** (Lines 1-61)
    - Data Transfer Objects for API boundaries
    - Structures:
        - `PlantCreationDto` - Image upload format
        - `DiagnosisStartDto` - Session initialization
        - `DiagnosisUpdateDto` - User response handling
        - `DiagnosisResponseDto` - AI response formatting

- **`src/adapters/sandbox_executor.rs`** (Lines 110-170)
    - JSON ↔ Rhai Dynamic type conversion
    - Functions:
        - `json_to_rhai_map()` - Recursive JSON → Rhai conversion
        - `rhai_to_json()` - Recursive Rhai → JSON conversion
    - Handles: Objects, Arrays, Strings, Numbers, Booleans, Null

#### **Visualization (Terminal UI)**:
- **`src/cli/commands.rs`** (Lines 260-325)
    - Rich terminal output with color coding
    - Progress indicators and spinners
    - Interactive prompts
    - Formatted tables and lists

**Example Data Flow**:
```
Plant.id API (JSON) 
  → PlantCreationDto (transformation)
  → Plant Domain Model (business logic)
  → Database (SQLite persistence)
  → Terminal Display (styled output)
```

**Visualization Examples**:
```rust
// File: src/cli/commands.rs

// 1. Structured plant display (Lines 100-110)
println!("{}", style("🌿 Plant Details").cyan().bold());
println!("  {} {}", style("ID:").dim(), plant.id);
println!("  {} {}", style("Name:").dim(), plant.name);

// 2. Progress indication (Lines 35-41)
let spinner = ProgressBar::new_spinner();
spinner.set_style(ProgressStyle::default_spinner());
spinner.set_message("Identifying plant...");

// 3. Diagnosis history with conversation threads (Lines 280-310)
println!("  Conversation:");
for msg in history {
match role {
"user" => println!("    {} {}", style("You:").blue(), message),
"assistant" => println!("    {} {}", style("AI:").green(), message),
}
}
```

---

## 🎓 Rust Language Features

### **Ownership, Borrowing, Generics, and Traits**

#### **1. Ownership & Borrowing**

**Example 1: Ownership Transfer**
```rust
// File: src/services/plant_service.rs (Lines 42-75)
pub async fn create_plant(
    &self,
    dto: PlantCreationDto,      // Takes ownership
    user_id: String,            // Takes ownership
) -> Result<Plant> {
    // dto is consumed here
    let plant_name = plant_id_response.suggestions[0].name.clone();

    // Ownership transferred to database
    self.plant_repo.create(&plant).await?;

    // Return ownership to caller
    Ok(plant)
}
```

**Example 2: Borrowing**
```rust
// File: src/repositories/plant_repository.rs (Lines 20-45)
pub async fn create(&self, plant: &Plant) -> Result<()> {
    //                           ^^^^^^ Borrows, doesn't take ownership
    sqlx::query("INSERT INTO plants ...")
        .bind(&plant.id)           // Immutable borrow
        .bind(&plant.user_id)       // Multiple borrows allowed
        .bind(&plant.name)
        .execute(self.db.pool())
        .await?;
    Ok(())
}
```

**Example 3: Mutable Borrowing**
```rust
// File: src/services/diagnosis_service.rs (Lines 210-235)
pub async fn run_diagnosis_cycle(
    &self,
    mut session: DiagnosisSession,  // Mutable ownership
    _user_id: String,
) -> Result<DiagnosisResponseDto> {
    // Mutable borrow to update context
    self.sandbox_executor
        .execute_action(&result, &mut session.diagnosis_context)?;
    //                           ^^^^ Mutable borrow

    session.updated_at = Utc::now();  // Mutate owned value
}
```

#### **2. Generics**

**Example 1: Generic Result Type**
```rust
// File: src/repositories/plant_repository.rs (Lines 48-75)
pub async fn get_by_id(
    &self,
    id: &str,
    user_id: &str,
) -> Result<Option<Plant>> {
    //   ^^^^^^^^^^^^^^^^^^^^^^ Generic Result<T, E>
    //   T = Option<Plant>, E = anyhow::Error
}
```

**Example 2: Generic Collections**
```rust
// File: src/cli/commands.rs (Lines 93-105)
let plants: Vec<Plant> = plant_repo.get_all_by_user("local-user").await?;
//          ^^^^^^^^^^ Generic Vec<T>

for plant in plants {  // Generic iterator
println!("{}", plant.name);
}
```

**Example 3: Generic JSON Conversion**
```rust
// File: src/adapters/sandbox_executor.rs (Lines 110-138)
fn json_to_rhai_map(&self, value: &JsonValue) -> Result<Dynamic> {
    match value {
        JsonValue::Array(arr) => {
            let vec: Result<Vec<Dynamic>> = arr.iter()
                //       ^^^^^^^^^^^^^^^^^^^^^ Generic Result with Vec<T>
                .map(|v| self.json_to_rhai_map(v))
                .collect();
            Ok(Dynamic::from(vec?))
        }
        // ... other variants
    }
}
```

#### **3. Traits**

**Example 1: Trait Implementation (Display-like behavior)**
```rust
// File: src/domain/enums.rs (Lines 11-35)
pub enum DiagnosisStatus {
    PendingUserInput,
    Completed,
}

impl DiagnosisStatus {
    pub fn to_str(&self) -> &'static str {
        match self {
            DiagnosisStatus::PendingUserInput => "pending",
            DiagnosisStatus::Completed => "completed",
        }
    }

    pub fn from_str(s: &str) -> Result<Self> {
        match s {
            "pending" => Ok(DiagnosisStatus::PendingUserInput),
            "completed" => Ok(DiagnosisStatus::Completed),
            _ => anyhow::bail!("Invalid status: {}", s),
        }
    }
}
```

**Example 2: Async Trait Usage**
```rust
// File: Throughout repository and service layers

// Cargo.toml
async-trait = "0.1"

// All async functions use the async trait from Tokio
pub async fn create_plant(&self, ...) -> Result<Plant> {
    // Async operations
    let response = self.plant_id_adapter.identify(dto.images).await?;
    let care = self.ai_adapter.generate_care_schedule(&name).await?;
    self.plant_repo.create(&plant).await?;
}
```

**Example 3: Serde Traits**
```rust
// File: src/domain/plant.rs (Lines 1-25)
#[derive(Debug, Clone, Serialize, Deserialize)]
//              ^^^^^^^^^^^^^^^^^^^^^^^^^^^ Derive traits
pub struct Plant {
    pub id: String,
    pub user_id: String,
    pub name: String,
    pub care_schedule: CareSchedule,
    pub image_url: Option<String>,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
// Automatically implements Serialize and Deserialize traits
```

**Example 4: Error Trait**
```rust
// File: Cargo.toml + usage throughout
anyhow = "1.0"      // Error trait for all error types
thiserror = "1.0"   // Custom error derivation

// Usage in all functions
pub async fn execute_code(&self, code: &str) -> Result<ExecutionResult> {
    //                                          ^^^^^^ Uses std::error::Error trait
    self.engine
        .eval_with_scope(&mut scope, code)
        .map_err(|e| anyhow::anyhow!("Failed: {}", e))?;
    //  ^^^^^^^ Error trait conversion
}
```

**Example 5: From/Into Traits**
```rust
// File: src/adapters/sandbox_executor.rs (Lines 110-170)
fn json_to_rhai_map(&self, value: &JsonValue) -> Result<Dynamic> {
    match value {
        JsonValue::String(s) => Ok(Dynamic::from(s.clone())),
        //                             ^^^^^^^^^^^^^^^^^^^^^ From trait
        JsonValue::Number(n) => {
            if let Some(i) = n.as_i64() {
                Ok(Dynamic::from(i))  // i64 -> Dynamic via From
            }
        }
        JsonValue::Bool(b) => Ok(Dynamic::from(*b)),  // bool -> Dynamic
    }
}
```

#### **4. Advanced Patterns**

**Pattern 1: Lifetime Elision**
```rust
// File: src/repositories/plant_repository.rs
impl PlantRepository {
    pub fn new(db: Database) -> Self {
        // Lifetimes elided - compiler infers
        Self { db }
    }
}
```

**Pattern 2: Option and Result Combinators**
```rust
// File: src/cli/commands.rs (Lines 286-305)
if let Some(result) = session.diagnosis_context.get("result") {
if let Some(finding) = result.get("finding").and_then(|v| v.as_str()) {
//                                        ^^^^^^^^ Combinator
println!("Finding: {}", finding);
}
}
```

**Pattern 3: Closure with Move Semantics**
```rust
// File: Throughout async code
tokio::spawn(async move {
//         ^^^^^^^^^^ Move closure captures ownership
process_diagnosis(session).await
});
```

---

## 📚 External Crates Usage

### **Crate Study: 15 External Crates**

| Crate | Purpose | API Learning Focus | File Usage |
|-------|---------|-------------------|------------|
| **`clap`** | CLI parsing | Derive macros, builder pattern | `src/main.rs` |
| **`tokio`** | Async runtime | Async/await, futures | All async functions |
| **`sqlx`** | Database access | Query builder, compile-time checking | `src/repositories/*.rs` |
| **`serde`** | Serialization | Trait derivation, custom serializers | All domain models |
| **`reqwest`** | HTTP client | Builder pattern, async streams | `src/adapters/ai_adapter.rs` |
| **`rhai`** | Scripting engine | Engine API, scope management | `src/adapters/sandbox_executor.rs` |
| **`anyhow`** | Error handling | Context trait, error propagation | All error handling |
| **`chrono`** | Date/time | Timezone handling, formatting | All timestamp fields |
| **`uuid`** | ID generation | V4 random UUIDs | ID generation |
| **`console`** | Terminal styling | ANSI colors, emoji support | `src/cli/commands.rs` |
| **`indicatif`** | Progress bars | Spinner templates, progress tracking | `src/cli/commands.rs` |
| **`dialoguer`** | Interactive prompts | Theme customization, input validation | `src/cli/commands.rs` |
| **`base64`** | Encoding | Engine API (new pattern) | Image encoding |
| **`argon2`** | Password hashing | Key derivation, secure hashing | Authentication |
| **`jsonwebtoken`** | JWT tokens | Claims, validation | Token management |

### **API Design Patterns Learned**:

1. **Builder Pattern** (clap, reqwest)
   ```rust
   let client = Client::builder()
       .timeout(Duration::from_secs(30))
       .build()?;
   ```

2. **Derive Macros** (clap, serde)
   ```rust
   #[derive(Parser)]
   struct Cli {
       #[command(subcommand)]
       command: Commands,
   }
   ```

3. **Type-State Pattern** (sqlx queries)
   ```rust
   sqlx::query("SELECT * FROM plants WHERE id = ?")
       .bind(id)          // Type changes at each step
       .fetch_one(pool)   // Compile-time query validation
       .await?;
   ```

4. **Error Context Chaining** (anyhow)
   ```rust
   fs::read(path)
       .context("Failed to read file")?
       .context("In configuration loader")?;
   ```

---

## 🏗️ Architecture Patterns

### **Hexagonal Architecture (Ports & Adapters)**

```
┌─────────────────────────────────────────────────────────┐
│                     CLI ADAPTER                          │
│              (src/cli/commands.rs)                       │
│           User Interface / Primary Port                  │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                   SERVICES LAYER                         │
│         (src/services/plant_service.rs)                  │
│         (src/services/diagnosis_service.rs)              │
│              Business Logic / Use Cases                  │
└──────┬──────────────────────────────────────┬───────────┘
       │                                      │
       ▼                                      ▼
┌──────────────────┐              ┌──────────────────────┐
│  DOMAIN MODELS   │              │    REPOSITORIES      │
│  (src/domain/)   │              │ (src/repositories/)  │
│  - Plant         │              │  - PlantRepository   │
│  - Diagnosis     │              │  - DiagnosisRepo     │
│  - CareSchedule  │              │   Secondary Ports    │
└──────────────────┘              └──────┬───────────────┘
                                         │
                                         ▼
                         ┌───────────────────────────────┐
                         │      DATABASE ADAPTER         │
                         │   (src/config/database.rs)    │
                         │     SQLite Implementation     │
                         └───────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│              SECONDARY ADAPTERS                          │
│  (src/adapters/)                                         │
│  - ai_adapter.rs         → OpenRouter API                │
│  - plant_id_adapter.rs   → Plant.id API                  │
│  - storage_adapter.rs    → File System                   │
│  - sandbox_executor.rs   → Rhai Engine                   │
└─────────────────────────────────────────────────────────┘
```

**Files Demonstrating Pattern**:
- **Domain Core**: `src/domain/` (pure business logic, no dependencies)
- **Ports**: Service interfaces in `src/services/`
- **Adapters**: `src/adapters/` and `src/repositories/`
- **Primary Adapter**: `src/cli/` (drives the application)

---

## 🚀 Performance & Async Programming

### **Async/Await Throughout**

**Key Performance Features**:

1. **Non-blocking I/O**
   ```rust
   // File: src/services/diagnosis_service.rs
   // All operations are async - no thread blocking
   pub async fn start_diagnosis(...) -> Result<DiagnosisResponseDto> {
       let plant = self.plant_repo.get_by_id(&plant_id, user_id).await?;
       let code = self.ai_adapter.generate_diagnosis_code(&context).await?;
       let result = self.sandbox_executor.execute_code(&code, &context).await?;
   }
   ```

2. **Concurrent Operations**
   ```rust
   // Multiple database queries can run concurrently
   let (plant, sessions) = tokio::join!(
       plant_repo.get_by_id(id, user_id),
       diagnosis_repo.get_all_by_plant_id(id, user_id)
   );
   ```

3. **Connection Pooling**
   ```rust
   // File: src/config/database.rs (Lines 30-45)
   pub async fn initialize() -> Result<Self> {
       let pool = SqlitePool::connect(&database_url).await?;
       // Pool manages connections efficiently
   }
   ```

---

## 📊 Project Statistics

- **Architecture Layers**: 6 distinct layers
    1. CLI (commands, main)
    2. Services (business logic)
    3. Domain (entities)
    4. Repositories (data access)
    5. Adapters (external systems)
    6. Config (infrastructure)


---

## 🔍 Where to Find Key Concepts


#### **Ownership & Borrowing**:
- `src/services/plant_service.rs` (Lines 42-75) - Ownership transfer
- `src/repositories/plant_repository.rs` (Lines 20-45) - Borrowing patterns
- `src/services/diagnosis_service.rs` (Lines 210-235) - Mutable borrowing

#### **Generics**:
- All repository functions (return `Result<T>`, `Option<T>`, `Vec<T>`)
- `src/adapters/sandbox_executor.rs` (Lines 110-170) - Generic conversions

#### **Traits**:
- `src/domain/enums.rs` - Custom trait implementations
- All domain models - `#[derive(Serialize, Deserialize)]`
- All async functions - Async trait usage

#### **LLM/RAG**:
- `src/adapters/ai_adapter.rs` (Lines 132-175) - Code generation
- `src/prompts/diagnosis_kernel_prompt.txt` - System prompt
- `src/services/diagnosis_service.rs` (Lines 175-189) - Context building

#### **Database**:
- `src/config/database.rs` - Setup and schema
- `src/repositories/plant_repository.rs` - CRUD operations
- `src/repositories/diagnosis_repository.rs` - Complex queries with JSON

#### **Security/Sandbox**:
- `src/adapters/sandbox_executor.rs` - Complete sandbox implementation
- Lines 1-31: Security documentation
- Lines 58-85: Execution isolation
- Lines 172-207: Payload validation

#### **CLI/TUI**:
- `src/main.rs` - Entry point with Clap
- `src/cli/commands.rs` - All command implementations
- Lines 35-41: Progress indicators
- Lines 280-310: Formatted output

---



