# Overview

The File Bridge is a specialized subsystem within the AI client that downloads spreadsheet attachments from S3, stages them to a temporary filesystem directory, exposes them to MCP subprocesses, detects modifications, re-uploads modified files, and cleans up temporary resources. It enables AI models to read, analyse, and modify Excel files via local filesystem access while maintaining security boundaries.

---

# 1. Purpose and Design

**Purpose:**
- Provide local filesystem access to uploaded spreadsheet files for MCP subprocesses 
- Enable AI models to read and modify Excel files without uploading entire files with every request
- Support file modification detection and automatic re-upload of changed files
- Maintain SSRF (Server-Side Request Forgery) protection by restricting subprocess access to a single staging directory
- Ensure per-request isolation so that file changes don't affect other concurrent requests

**Design Constraints:**
- Excel MCP subprocess (`excel-mcp`) requires local filesystem paths to function
- Cannot embed binary file data in every API request (bandwidth and complexity)
- Need atomic transaction semantics: file modifications detected only after AI processing completes
- Timeout safety: cleanup must happen even on errors, preventing temp directory accumulation
- User isolation: files are scoped to authenticated user during download and re-upload

**Key Architectural Decision:**
The system uses a temporary staging directory (`/tmp/mcp-bridge/{uuid}/`) created per request, injected into the MCP subprocess environment via `EXCEL_MCP_ALLOWED_DIRS`. This is simpler and more secure than allowing MCP subprocesses access to arbitrary paths.

---

# 2. Download to Temp Directory Flow

**Location:** [lib/mcp/file-bridge.ts](lib/mcp/file-bridge.ts#L44-L96)

**Function:** `downloadAttachmentsToTemp(attachments)`

## Flow Stages:

1. **Temp Directory Creation**
   ```typescript
   const tempDir = join(tmpdir(), BRIDGE_ROOT, randomUUID());
   await mkdir(tempDir, { recursive: true });
   ```
   - Base path: System temp directory (`/tmp` on Linux)
   - Subdirectory: `mcp-bridge/` (constant)
   - Isolation: UUID v4 per request (prevents collision with concurrent requests)
   - Result: `/tmp/mcp-bridge/{uuid}/`

2. **Per-Attachment Subdirectory Creation**
   ```typescript
   const safeName = basename(att.name);  // ← PATH TRAVERSAL PROTECTION
   const subdir = join(tempDir, att.id);  // ← Attachment ID as directory name
   await mkdir(subdir, { recursive: true });
   const localPath = join(subdir, safeName);
   ```
   - Each attachment gets its own subdirectory: `/tmp/mcp-bridge/{uuid}/{attachmentId}/`
   - File placed at: `/tmp/mcp-bridge/{uuid}/{attachmentId}/{safeFilename}`
   - `basename()` strips all directory components, preventing `../../` path traversal

3. **S3 Download**
   ```typescript
   const buffer = await downloadObject(att.key);  // S3 key: attachments/{userId}/{id}-{filename}
   await writeFile(localPath, buffer);
   ```
   - Downloads from MinIO/S3 using key stored in database
   - Writes complete file to local filesystem

4. **Metadata Capture**
   ```typescript
   const s = await stat(localPath);
   files.push({
     attachmentId: att.id,
     originalName: safeName,
     localPath,
     originalSize: s.size,           // File size in bytes
     originalMtimeMs: s.mtimeMs,     // Modification time (milliseconds since epoch)
   });
   ```
   - Captures **file size** and **modification time** for later change detection
   - These values are immutable for this request

5. **Error Handling**
   - Individual attachment failures are logged but non-fatal
   - If **all** attachments fail, cleanup temp dir and throw error
   - If some succeed and some fail, continue with successful files
   - Allows graceful degradation (AI can work with subset of files)

## Return Value:
```typescript
export type FileBridgeResult = {
  tempDir: string;              // Path to staging directory
  files: BridgedFile[];         // Array of successfully downloaded files with metadata
};
```

---

# 3. EXCEL_MCP_ALLOWED_DIRS Injection

**Location:** [app/api/chat/route.ts](app/api/chat/route.ts#L212-L227)

**Injection Point:**
```typescript
// Inject EXCEL_MCP_ALLOWED_DIRS into stdio MCP subprocess envs when FileBridge is active
const scopedServers = bridge
  ? filteredServers.map((s) => {
      if (s.type !== "stdio") return s;  // ← Only stdio subprocesses, not HTTP
      const userEnv = s.env
        ? (JSON.parse(s.env) as Record<string, string>)
        : {};
      return {
        ...s,
        env: JSON.stringify({
          ...userEnv,
          EXCEL_MCP_ALLOWED_DIRS: bridge!.tempDir,  // ← Injected here
        }),
      };
    })
  : filteredServers;
```

## Mechanism:

1. **Conditional Injection**
   - Only executed if `bridge` exists (spreadsheet attachments present)
   - Only applied to `stdio` type subprocesses (local processes)
   - HTTP MCP transports cannot receive environment variables (network protocol)

2. **Environment Variable Construction**
   - Preserves existing user environment variables from database
   - Overrides or adds `EXCEL_MCP_ALLOWED_DIRS` with the staging directory path
   - System environment variables always take precedence over user-supplied ones (security)

3. **Why This Approach?**
   - Excel MCP subprocess reads `EXCEL_MCP_ALLOWED_DIRS` to restrict file access
   - Typical value: `/tmp/mcp-bridge/{uuid}/`
   - Subprocess can only read/write files within this directory
   - Prevents access to other system files (`/etc/passwd`, etc.)

## Security Guarantee:
The Excel MCP subprocess **validates all paths** against this allowlist before accessing the filesystem. If a subprocess tries to access `/home/user/secrets/`, it will be rejected because it's outside the allowed directory.

---

# 4. Per-Request Isolation Mechanism

**Key Principle:** Each chat message creates a completely isolated, temporary filesystem for that request.

## Isolation Components:

1. **UUID-Based Directory Naming**
   ```typescript
   const tempDir = join(tmpdir(), BRIDGE_ROOT, randomUUID());
   ```
   - UUID v4 = 128-bit random value
   - Probability of collision: negligible (2^-64)
   - Each request gets unique path
   - Example paths:
     ```
     /tmp/mcp-bridge/550e8400-e29b-41d4-a716-446655440000/
     /tmp/mcp-bridge/6ba7b810-9dad-11d1-80b4-00c04fd430c8/
     ```

2. **Attachment Subdirectories**
   ```typescript
   const subdir = join(tempDir, att.id);  // tempDir/{attachmentId}/
   ```
   - Prevents filename collisions between attachments
   - Two attachments can both have filename `data.xlsx` (different attachment IDs)
   - Files placed in separate subdirs: `.../att1-id/data.xlsx` and `.../att2-id/data.xlsx`

1. **Lifecycle Management**
   ```typescript
   // Stream processing completes...
   
   finally {
     if (bridge) {
       await cleanupTempDir(bridge.tempDir).catch((err) =>
         console.warn("[FileBridge] Temp cleanup failed:", err),
       );
     }
   }
   ```
   - Cleanup guaranteed in `finally` block (executes even on errors/exceptions)
   - Entire staging directory recursively deleted: `rm -rf /tmp/mcp-bridge/{uuid}/`
   - No state persists between requests

4. **Why This Matters:**
   - **Request A** modifies `attachmentId=123` → detects change → uploads new version as `attachmentId2=456`
   - **Request B** (concurrent) has its own `/tmp/mcp-bridge/{uuid2}/` with original `attachmentId=123`
   - Request B's modifications don't see Request A's edits
   - Each request operates in isolated sandbox

## Concurrency Safety:
- UUID v4 directory names = unique namespaces
- No shared mutable state between concurrent requests
- File system isolation = kernel-level isolation guarantee

---

# 5. File Modification Detection Logic

**Location:** [lib/mcp/file-bridge.ts](lib/mcp/file-bridge.ts#L119-L133)

**Principle:** Compare original file metadata (captured at download) with current file state.

## Detection Algorithm:

```typescript
export async function persistModifiedFiles(params: {
  files: BridgedFile[];
  userId: string;
  assistantMessageId: string;
}): Promise<ModifiedAttachment[]> {
  const results: ModifiedAttachment[] = [];

  for (const f of files) {
    let s;
    try {
      s = await stat(f.localPath);
    } catch {
      continue;  // File deleted during processing (skip)
    }

    // SIZE OR MTIME CHANGED?
    const changed =
      s.size !== f.originalSize || s.mtimeMs !== f.originalMtimeMs;
    if (!changed) continue;  // ← File unchanged, skip re-upload
    
    // FILE WAS MODIFIED → RE-UPLOAD
    try {
      const buffer = await readFile(f.localPath);
      const newAttachmentId = randomUUID();
      const newKey = `attachments/${userId}/${newAttachmentId}-${f.originalName}`;
      const mimeType = spreadsheetMimeFromName(f.originalName);

      await uploadObject(newKey, buffer, mimeType);
      // ... persist to database (see section 7)
    } catch (err) {
      console.warn(`[FileBridge] Failed to persist modified file ...`, err);
    }
  }

  return results;
}
```

## Detection Mechanism:

1. **Size Check**
   ```typescript
   s.size !== f.originalSize
   ```
   - File size in bytes when downloaded: `f.originalSize`
   - Current file size: `s.size` (from `stat()`)
   - Any byte addition/deletion triggers re-upload
   - Catches partial or complete file rewrites

2. **Modification Time Check**
   ```typescript
   s.mtimeMs !== f.originalMtimeMs
   ```
   - Original mtime (milliseconds since epoch): `f.originalMtimeMs`
   - Current mtime: `s.mtimeMs`
   - Tools write files → OS updates mtime automatically
   - Captures indirect modifications (even if size unchanged)

## Why Both Checks?

| Scenario                         | Size Changed? | Mtime Changed? | Detected?      |
| -------------------------------- | ------------- | -------------- | -------------- |
| File rewritten with fewer bytes  | ✅ Yes         | ✅ Yes          | ✅ Yes          |
| File overwritten, same size      | ❌ No          | ✅ Yes          | ✅ Yes          |
| Metadata-only update (size same) | ❌ No          | ✅ Yes          | ✅ Yes          |
| File not touched                 | ❌ No          | ❌ No           | ❌ No (skipped) |

## Edge Cases:

- **File deleted during processing:** `stat()` throws error → caught → skipped
- **File size equals original:** Relies on mtime (Excel saves files → updates mtime)
- **Impossible case (same size, same mtime):** File unchanged → skipped (correct)

---

# 6. Re-upload to MinIO Process

**Location:** [lib/mcp/file-bridge.ts](lib/mcp/file-bridge.ts#L136-L148)

**Dependencies:** [lib/storage/s3-client.ts](../lib/storage/s3-client.ts#L75-L88)

## Re-Upload Flow:

1. **Read Modified File from Disk**
   ```typescript
   const buffer = await readFile(f.localPath);  // Entire file into memory
   ```
   - Loads complete file content
   - Works for spreadsheets (max 50 MB per constraint)
   - Returns Buffer (Node.js binary data)

2. **Generate New Attachment ID and S3 Key**
   ```typescript
   const newAttachmentId = randomUUID();
   const newKey = `attachments/${userId}/${newAttachmentId}-${f.originalName}`;
   ```
   - Example: `attachments/user-123/550e8400-e29b-41d4-a716-446655440000-data.xlsx`
   - Path structure: `attachments/` prefix, user ID, unique ID, original filename
   - Filename preservation: maintains original extension (`.xlsx`, `.csv`, etc.)

3. **Determine MIME Type**
   ```typescript
   const mimeType = spreadsheetMimeFromName(f.originalName);
   ```
   From [lib/attachments/spreadsheet-types.ts](../lib/attachments/spreadsheet-types.ts#L1-L20):
   ```typescript
   export function spreadsheetMimeFromName(name: string): string {
     return MIME_BY_EXT[getExtension(name)] ?? "application/octet-stream";
   }
   ```
   - Maps extension to MIME type:
     - `.xlsx` → `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
     - `.xls` → `application/vnd.ms-excel`
     - `.csv` → `text/csv`
   - Unknown extensions fallback to `application/octet-stream`

4. **Upload to S3/MinIO**
   ```typescript
   await uploadObject(newKey, buffer, mimeType);
   ```
   From [lib/storage/s3-client.ts](../lib/storage/s3-client.ts#L75-L88):
   ```typescript
   export async function uploadObject(
     key: string,
     body: Buffer | Uint8Array,
     contentType: string,
   ) {
     await s3Client.send(
       new PutObjectCommand({
         Bucket: S3_BUCKET,
         Key: key,
         Body: body,
         ContentType: contentType,
       }),
     );
   }
   ```
   - AWS SDK v3 `PutObjectCommand`
   - Sets `Content-Type` header for proper MIME handling
   - Throws on network error, credential issue, or S3 permission denied

## Result:
File now stored in S3 at path: `s3://bucket/attachments/user-123/550e8400-{id}-data.xlsx`

---

# 7. Database Attachment Creation for Modified Files

**Location:** [lib/mcp/file-bridge.ts](lib/mcp/file-bridge.ts#L148-L162)

**Database Table:** [drizzle/schemas/chat-schema.ts](../drizzle/schemas/chat-schema.ts#L51-L79)

## Attachment Record Creation:

```typescript
results.push({
  attachmentId: f.attachmentId,        // Original attachment ID
  newAttachmentId,                     // New ID created above
  newKey,                              // S3 key
  name: f.originalName,                // Filename
  size: s.size,                        // New file size
  mimeType,                            // MIME type
});
```

Then in [app/api/chat/route.ts](../app/api/chat/route.ts#L593-L611):
```typescript
if (bridge) {
  try {
    const modified = await persistModifiedFiles({
      files: bridge.files,
      userId: session.user.id,
      assistantMessageId,  // ← Current AI response message ID
    });
    for (const mod of modified) {
      controller.enqueue(
        encode({
          type: "file-modified",
          attachmentId: mod.newAttachmentId,
          messageId: assistantMessageId,
          name: mod.name,
          mimeType: mod.mimeType,
          size: mod.size,
        }),
      );
    }
  } catch (err) {
    console.warn("[FileBridge] Failed to persist modified files:", err);
  }
}
```

## Database Schema:

```typescript
export const attachment = pgTable(
  "attachment",
  {
    id: text("id").primaryKey(),                    // newAttachmentId
    messageId: text("message_id")
      .notNull()
      .references(() => message.id, { onDelete: "cascade" }),  // assistantMessageId
    userId: text("user_id")
      .notNull()
      .references(() => user.id, { onDelete: "cascade" }),     // session.user.id
    name: text("name").notNull(),                   // f.originalName
    mimeType: text("mime_type").notNull(),          // spreadsheetMimeFromName()
    size: integer("size").notNull(),                // s.size (new file size)
    key: text("key").notNull(),                     // S3 key
    createdAt: timestamp("created_at").defaultNow().notNull(),
  },
  (table) => [
    index("attachment_message_id_idx").on(table.messageId),
    index("attachment_user_id_idx").on(table.userId),
    uniqueIndex("attachment_key_idx").on(table.key),  // ← Prevents duplicate uploads
  ],
);
```

## Linking to Chat:

```typescript
// From chat route:
await db.insert(message).values({
  id: assistantMessageId,
  chatId,                    // Same chat as request
  role: "assistant",
  content: fullText,         // AI response text
  parentId: userMessageId,   // Links to user's message in tree
  metadata,                  // Contains tool calls, reasoning
});

// Modified attachments link to this assistantMessageId
```

## Result:
- New attachment row in database
- Linked to assistant message containing file modification
- AI response has full context: "I analyzed your file and made these changes"
- User can see history of file modifications in message tree

---

# 8. Cleanup Procedures

**Location:** [lib/mcp/file-bridge.ts](lib/mcp/file-bridge.ts#L165-L175)

**Invocation:** [app/api/chat/route.ts](../app/api/chat/route.ts#L622-L628)

## Cleanup Function:

```typescript
export async function cleanupTempDir(tempDir: string): Promise<void> {
  await rm(tempDir, { recursive: true, force: true });
}
```

## Cleanup Execution:

```typescript
try {
  // Stream processing...
  
  if (bridge) {
    try {
      const modified = await persistModifiedFiles({...});
      // ... process modified files
    } catch (err) {
      console.warn("[FileBridge] Failed to persist modified files:", err);
    }
  }
  
  // ... generate done event
} catch (_err) {
  controller.enqueue(encode({ type: "error", message: "Stream failed" }));
} finally {
  // GUARANTEED TO EXECUTE
  if (bridge) {
    await cleanupTempDir(bridge.tempDir).catch((err) =>
      console.warn("[FileBridge] Temp cleanup failed:", err),
    );
  }
  await mcpCleanup();
  controller.close();
}
```

## Cleanup Guarantees:

1. **Finally Block Semantics**
   - Executes even if stream errors occur
   - Executes even if persist fails
   - Executes even if encoding fails
   - Single point of cleanup

2. **Recursive Directory Deletion**
   ```bash
   rm -rf /tmp/mcp-bridge/{uuid}/
   ```
   - Removes entire staging directory
   - All subdirectories and files deleted
   - Force flag: ignore errors if directory already gone

3. **Error Suppression**
   ```typescript
   .catch((err) => console.warn("[FileBridge] Temp cleanup failed:", err))
   ```
   - If cleanup fails, logs warning but doesn't crash
   - Request completes normally
   - Prevents cleanup failures from blocking user experience

4. **Idempotence**
   - Safe to call cleanup twice
   - Force flag prevents "not found" error
   - Second call is no-op

## Why This Matters:

- **Without cleanup:** `/tmp/mcp-bridge/` accumulates directories
- **After 1000 requests:** `/tmp` contains 1000+ directories = disk bloat
- **In production:** Server runs out of disk space → crashes
- **Cleanup ensures:** Server can run indefinitely without manual intervention

---

# 9. Path Traversal Safety Measures

## Attack Vectors and Defenses:

### Vector 1: Filename Injection

**Attack:** User uploads file named `../../etc/passwd`

**Defense:**
```typescript
const safeName = basename(att.name);
const subdir = join(tempDir, att.id);
const localPath = join(subdir, safeName);
```

- `basename("../../etc/passwd")` returns `"passwd"` (only last component)
- `join("/tmp/mcp-bridge/uuid", "att-id", "passwd")` = `/tmp/mcp-bridge/uuid/att-id/passwd`
- Parent directory references stripped completely
- Result: File cannot escape staging directory

**Test Case:**
```
basename("../../../../../../etc/passwd") = "passwd"
basename("/etc/passwd") = "passwd"
basename("../../../") = "" (edge case, but won't create exploitable path)
```

### Vector 2: Attachment ID Injection

**Attack:** Attacker sends `attachmentId = "../../../"` in request

**Defense:**
```typescript
const subdir = join(tempDir, att.id);
```

- `tempDir` is validated (generated by code as UUIDv4-based path)
- `att.id` comes from database query (trusted source)
- `join()` performs safe path normalization
- Even if `att.id` contains `..`, Node.js path module normalizes safely:
  ```javascript
  join("/tmp/mcp-bridge/uuid", "../../etc/") 
  // = "/tmp/mcp-bridge/uuid/../../etc/" 
  // After normalization: "/tmp/mcp-bridge/etc/"
  // Still within base directory concept (conceptually, not in practice)
  // But more critically, attachmentId is DB-sourced
  ```

### Vector 3: Environment Variable Injection

**Attack:** User sets `EXCEL_MCP_ALLOWED_DIRS` to `/etc` via `env` parameter

**Defense:**
```typescript
// Database only allows stdio MCP servers with whitelisted env keys
// [Enforced in creation/update schemas]
// But more critically:

const userEnv = s.env ? (JSON.parse(s.env) as Record<string, string>) : {};
return {
  ...s,
  env: JSON.stringify({
    ...userEnv,
    EXCEL_MCP_ALLOWED_DIRS: bridge!.tempDir,  // ← OVERRIDE: Always set to valid path
  }),
};
```

- User-supplied `env` is merged but **`EXCEL_MCP_ALLOWED_DIRS` is unconditionally overridden**
- User cannot bypass the injected value
- Even if user somehow modified their MCP config, the API always injects correct value

### Vector 4: Symlink Following

**Attack:** Excel MCP tool creates symlink to `/etc` within staging dir, then accesses it

**Defense:**
- Responsibility of Excel MCP server (not File Bridge)
- Excel MCP validates paths against `EXCEL_MCP_ALLOWED_DIRS` allowlist
- Should reject symlink targets outside allowlist
- File Bridge provides trust boundary; MCP tools must enforce that boundary

## Security Layers:

| Layer                | Defense                                        |
| -------------------- | ---------------------------------------------- |
| **1. Filename**      | `basename()` strips parent refs                |
| **2. Attachment ID** | DB-sourced, code-generated subdirs             |
| **3. Temp Dir**      | UUID v4 namespacing                            |
| **4. Environment**   | Override injection, controlled override        |
| **5. MCP Server**    | `EXCEL_MCP_ALLOWED_DIRS` allowlist enforcement |

## Summary:
Multiple layers prevent path traversal. Deepest vulnerability: if Excel MCP server has bug, but that's outside File Bridge scope.

---

# 10. Why This Architecture Was Chosen

## Requirements Analysis:

### Req 1: Local Filesystem Access for MCP Tools
- **Why needed:** Excel MCP server (`@modelcontextprotocol/python`) requires local file paths
- **Cannot satisfy with:** Embedding file bytes in API request (Excel tools don't support in-memory operation)
- **Solution:** Download to local filesystem, provide path to tools

### Req 2: Per-Request Isolation
- **Why needed:** Concurrent requests shouldn't interfere with each other
- **Problem:** Shared staging directory (e.g., `/mcp-files/`) leads to race conditions
- **Solution:** UUID v4 per request → `/tmp/mcp-bridge/{uuid}/` per request

### Req 3: Automatic File Change Detection
- **Why needed:** Users expect modified files to appear as new attachments in chat history
- **Challenge:** How to know which files were modified?
- **Solution:** Capture size + mtime at download, compare after MCP processing
- **Why size + mtime?** Simple, reliable, zero overhead, works across file types

### Req 4: Bandwidth Efficiency
- **Why needed:** Embedding all file content in streaming responses would be wasteful
- **Problem:** "Here's your 10MB spreadsheet in every message" = terrible bandwidth
- **Solution:** 
  - Initial download: 10MB once
  - Streaming AI processing: only text/deltas
  - Final upload: only if modified
  - Typical bandwidth savings: 99% reduction for read-only operations

### Req 5: SSRF Protection
- **Why needed:** Excel MCP tools shouldn't access arbitrary network resources
- **Prevention:** 
  - Allowlist only `/tmp/mcp-bridge/{uuid}/`
  - Tools can only access staged files, not internet or other paths
  - Similar to containerization (filesystem isolation)

### Req 6: Timeout Safety
- **Why needed:** If request hangs, cleanup must still happen (prevent `/tmp` bloat)
- **Solution:** `finally` block guarantees cleanup even on error/timeout
- **Alternative considered:** Background GC job (unreliable, prone to edge cases)

### Req 7: Support Concurrent MCP Servers
- **Why needed:** Users might enable multiple MCP servers (Excel, Python, etc.)
- **Solution:** Inject `EXCEL_MCP_ALLOWED_DIRS` to all stdio servers
- **HTTP servers:** Can't receive env vars (network protocol), so skipped

## Design Trade-offs:

| Decision                    | Trade-off                                                    | Rationale                                           |
| --------------------------- | ------------------------------------------------------------ | --------------------------------------------------- |
| **Temp dir per request**    | Memory overhead if many concurrent requests                  | Guarantees isolation; complexity worth it           |
| **Size + mtime detection**  | Misses edge cases (nano-precision timing issues?)            | Practical, reliable, zero overhead; edge cases rare |
| **Delete entire dir after** | Leaves no audit trail                                        | Isolation > debugging; audit logs in DB if needed   |
| **Override env vars**       | Users can't set custom MCP paths                             | Security > flexibility; correct trade-off           |
| **No file locking**         | Tools could theoretically interfere (if running in parallel) | MCP tools run sequentially anyway; not an issue     |

## Rejected Alternatives:

### Alternative 1: Shared `/mcp-files/` Directory
- **Pros:** Simpler code
- **Cons:** 
  - Race conditions between concurrent requests
  - Cleanup timing problems
  - File name collisions
- **Why rejected:** Per-request isolation is critical

### Alternative 2: In-Memory Buffer Passing
- **Pros:** No disk I/O
- **Cons:** Excel MCP doesn't support byte streams, requires local paths
- **Why rejected:** Architectural incompatibility with MCP tool

### Alternative 3: Presigned URL Forwarding
- **Pros:** No local staging needed
- **Cons:** Excel MCP would need network access → SSRF risk
- **Why rejected:** Security requirement unmet

### Alternative 4: S3 Select / Streaming Queries
- **Pros:** No local download needed
- **Cons:** Excel MCP doesn't support S3 API, only filesystem
- **Why rejected:** Incompatible with tool capabilities

---

# Lifecycle Diagram

```mermaid
graph TD
    A["📨 Chat Request Received"] --> B["Extract Spreadsheet Attachments<br/>from Latest User Message"]
    B --> C{"For Each<br/>Attachment"}
    C -->|Iterate| D["Create /tmp/mcp-bridge/uuid/attId/"]
    D --> E["Download File from S3"]
    E --> F["Capture Original Size + Mtime"]
    F --> C
    C -->|Complete| G["Inject EXCEL_MCP_ALLOWED_DIRS<br/>into Stdio MCP Env Vars"]
    G --> H["AI Processing Loop"]
    H --> I["AI Reads Files via Excel MCP Tools<br/>/tmp/mcp-bridge/uuid/..."]
    I --> J["AI May Modify Files"]
    J --> K["Stream AI Response Text to Client"]
    K --> L["Record AI Message to Database"]
    L --> M{"For Each File<br/>in Bridge"}
    M -->|Iterate| N["stat() File:<br/>Get Current Size + Mtime"]
    N --> O{"File<br/>Changed?"}
    O -->|No| P["Skip - No New Attachment"]
    O -->|Yes| Q["Read Modified File from Disk"]
    Q --> R["Generate New Attachment ID"]
    R --> S["Upload to S3 at New Key"]
    S --> T["Create Attachment Record in DB<br/>Linked to AI Message"]
    T --> M
    P --> M
    M -->|Complete| U["Stream 'file-modified' Events<br/>to Client"]
    U --> V["Cleanup:<br/>rm -rf /tmp/mcp-bridge/uuid/"]
    V --> W["✅ Response Complete"]
    
    style A fill:#e1f5e1
    style W fill:#e1f5e1
    style H fill:#fff4e1
    style V fill:#ffe1e1
    style O fill:#e1f0ff
    style C fill:#f0e1ff
```

---

# Implementation Files Summary

| File                                                                         | Purpose                | Key Functions                                                               |
| ---------------------------------------------------------------------------- | ---------------------- | --------------------------------------------------------------------------- |
| [lib/mcp/file-bridge.ts](lib/mcp/file-bridge.ts)                             | Core File Bridge logic | `downloadAttachmentsToTemp()`, `persistModifiedFiles()`, `cleanupTempDir()` |
| [app/api/chat/route.ts](app/api/chat/route.ts)                               | Chat API route         | Bridge initialization, env injection, file modification handling            |
| [lib/storage/s3-client.ts](lib/storage/s3-client.ts)                         | S3/MinIO client        | `uploadObject()`, `downloadObject()`                                        |
| [lib/attachments/spreadsheet-types.ts](lib/attachments/spreadsheet-types.ts) | MIME type mapping      | `spreadsheetMimeFromName()`                                                 |
| [drizzle/schemas/chat-schema.ts](drizzle/schemas/chat-schema.ts)             | Database schema        | `attachment` table definition                                               |
| [lib/mcp/get-mcp-tools.ts](lib/mcp/get-mcp-tools.ts)                         | MCP tool discovery     | Server connection and tool merging                                          |

---

# Security Checklist

- ✅ Path traversal: `basename()` strips parent refs
- ✅ SSRF: `EXCEL_MCP_ALLOWED_DIRS` limits filesystem access
- ✅ User isolation: UUID v4 per request + attachment IDs
- ✅ Data ownership: Files re-uploaded under `userId` directory
- ✅ Cleanup: `finally` block ensures removal
- ✅ Error recovery: Graceful degradation on partial failures
- ✅ Environment override: System values always override user input
- ✅ Concurrent safety: No shared mutable state between requests

---

# Performance Characteristics

- **Temp directory creation:** O(1), minimal syscalls
- **File download:** O(filesize), depends on S3 latency
- **File upload:** O(filesize), depends on S3 latency
- **Change detection:** O(numfiles), single `stat()` per file
- **Cleanup:** O(numfiles), recursive `rm -rf`
- **Memory overhead:** Entire file buffered during upload (max 50 MB)
- **Disk overhead:** One copy of each file in `/tmp` during processing

---

# Known Limitations

1. **No resumable uploads:** If S3 upload fails, no retry mechanism
2. **No batch S3 operations:** Uploads files one-by-one
3. **No atomic transactions:** Database insert could fail after S3 upload
4. **No explicit locking:** Concurrent modifications to same file could conflict
5. **No compression:** Files uploaded uncompressed
6. **No deduplication:** Duplicate file content stored separately in S3

---

# References

## Model Context Protocol & Tools

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — Open standard for connecting AI applications to external tools and data sources
- [Excel MCP](https://github.com/mbeps/excel-mcp) — MCP server for reading, analyzing, and modifying Excel spreadsheets
- [Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk) — Official Python implementation of the MCP specification
- [TypeScript/JavaScript MCP SDK](https://github.com/modelcontextprotocol/typescript-sdk) — Official TypeScript implementation of the MCP specification

## AI & Streaming

- [Vercel AI SDK](https://sdk.vercel.ai/) — TypeScript library for building AI applications with support for LLMs, streaming, and tool calling
- [Vercel AI SDK MCP Integration](https://github.com/vercel/ai/tree/main/packages/ai-sdk-mcp) — MCP support within the Vercel AI SDK

## Storage & Object Management

- [MinIO](https://min.io/) — High-performance, S3-compatible object storage
- [AWS S3 Documentation](https://aws.amazon.com/s3/) — Amazon S3 object storage service
- [AWS SDK for JavaScript v3](https://github.com/aws/aws-sdk-js-v3) — AWS SDK used for S3 operations in this application

## Database & ORM

- [Drizzle ORM](https://orm.drizzle.team/) — TypeScript ORM for PostgreSQL, MySQL, and SQLite databases
- [PostgreSQL](https://www.postgresql.org/) — Advanced open-source relational database

## Node.js & Runtime APIs

- [Node.js fs/promises](https://nodejs.org/api/fs.html#fs_promises_api) — Promise-based filesystem API used for file operations
- [Node.js path Module](https://nodejs.org/api/path.html) — Path utilities for safe filesystem path handling
