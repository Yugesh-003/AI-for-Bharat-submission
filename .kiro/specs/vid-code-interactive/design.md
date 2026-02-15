# Design Document: Vid-Code Interactive

## Overview

Vid-Code Interactive is a web-based platform that enhances technical video learning by extracting code from tutorial videos and providing an interactive sandbox for experimentation. The system consists of three main components:

1. **Video Processing Pipeline**: Accepts video input (file upload or URL), processes frames to detect and extract code blocks using AI/computer vision
2. **Live Coding Sandbox**: Provides an editable code editor with syntax highlighting, execution capabilities, and real-time output
3. **UI Layer**: Displays video player and code editor side-by-side with timestamp synchronization

The architecture prioritizes user experience with a minimal, responsive interface while maintaining security through sandboxed code execution.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend (React/Vue)                     │
│  ┌──────────────────┐              ┌──────────────────────┐ │
│  │  Video Player    │              │  Code Editor         │ │
│  │  - Playback      │              │  - Syntax Highlight  │ │
│  │  - Seek/Pause    │              │  - Edit Code         │ │
│  │  - Timeline      │              │  - Run Button        │ │
│  └──────────────────┘              └──────────────────────┘ │
│         │                                    │               │
│         └────────────────┬───────────────────┘               │
│                          │                                   │
│              ┌───────────▼──────────────┐                    │
│              │  State Management        │                    │
│              │  - Current Timestamp     │                    │
│              │  - Code Blocks List      │                    │
│              │  - Execution State       │                    │
│              └───────────┬──────────────┘                    │
└─────────────────────────┼──────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
┌───────▼────────┐ ┌─────▼──────────┐ ┌───▼──────────────┐
│ Video Upload   │ │ Code Extraction│ │ Code Execution  │
│ Service        │ │ Service        │ │ Service         │
│ - File Upload  │ │ - Frame Capture│ │ - Sandbox       │
│ - URL Fetch    │ │ - OCR/CV       │ │ - Python/JS     │
│ - Validation   │ │ - Language ID  │ │ - Timeout       │
└────────────────┘ └────────────────┘ └─────────────────┘
        │                 │                 │
        └─────────────────┼─────────────────┘
                          │
                ┌─────────▼──────────┐
                │  Backend API       │
                │  - REST Endpoints  │
                │  - WebSocket       │
                └────────────────────┘
```

### Component Interaction Flow

1. **Video Upload**: User uploads video file or provides URL → Backend validates and stores
2. **Code Extraction**: Backend processes video frames → Detects code blocks → Extracts text → Identifies language
3. **Display**: Frontend receives code blocks with timestamps → Displays in editor
4. **Execution**: User clicks run → Code sent to sandbox → Executed in isolated environment → Output returned
5. **Sync**: Video timestamp changes → Frontend updates displayed code block

## Components and Interfaces

### Frontend Components

#### VideoPlayer Component
- Displays video with standard playback controls
- Emits events on play, pause, seek
- Displays current timestamp
- Responsive to container size

```typescript
interface VideoPlayerProps {
  videoUrl: string;
  onTimeUpdate: (currentTime: number) => void;
  onPause: () => void;
  onPlay: () => void;
  onSeek: (time: number) => void;
}
```

#### CodeEditor Component
- Editable text area with syntax highlighting
- Language-specific highlighting (Python, JavaScript)
- Run button to execute code
- Displays execution output and errors

```typescript
interface CodeEditorProps {
  code: string;
  language: 'python' | 'javascript';
  onChange: (code: string) => void;
  onRun: (code: string) => void;
  output?: string;
  error?: string;
  isRunning: boolean;
}
```

#### CodeBlockList Component
- Displays chronological list of extracted code blocks
- Shows timestamp for each block
- Allows navigation between blocks
- Highlights current block

```typescript
interface CodeBlock {
  id: string;
  timestamp: number;
  code: string;
  language: 'python' | 'javascript';
  confidence: number;
}

interface CodeBlockListProps {
  blocks: CodeBlock[];
  currentBlockId: string;
  onSelectBlock: (blockId: string) => void;
}
```

### Backend Services

#### VideoUploadService
- Accepts file uploads (MP4, WebM, MOV)
- Validates video format and size
- Stores video in accessible location
- Handles URL-based video retrieval

```typescript
interface VideoUploadResponse {
  videoId: string;
  videoUrl: string;
  duration: number;
  format: string;
}
```

#### CodeExtractionService
- Processes video frames at regular intervals (e.g., every 2 seconds)
- Uses OCR and computer vision to detect code blocks
- Extracts text from detected regions
- Identifies programming language
- Returns list of code blocks with timestamps

```typescript
interface ExtractionRequest {
  videoId: string;
  frameInterval: number; // seconds
}

interface ExtractionResult {
  codeBlocks: CodeBlock[];
  processingTime: number;
  confidence: number;
}
```

#### CodeExecutionService
- Receives code and language
- Executes in sandboxed environment
- Captures stdout/stderr
- Enforces timeout limits
- Returns execution result

```typescript
interface ExecutionRequest {
  code: string;
  language: 'python' | 'javascript';
  timeout: number; // milliseconds
}

interface ExecutionResult {
  output: string;
  error?: string;
  exitCode: number;
  executionTime: number;
}
```

### API Endpoints

```
POST   /api/videos/upload          - Upload video file
POST   /api/videos/from-url        - Load video from URL
GET    /api/videos/:videoId        - Get video metadata
POST   /api/extract/:videoId       - Start code extraction
GET    /api/extract/:videoId       - Get extraction status/results
POST   /api/execute                - Execute code
GET    /api/health                 - Health check
```

## Data Models

### Video Model
```typescript
interface Video {
  id: string;
  title: string;
  url: string;
  duration: number;
  format: string;
  uploadedAt: Date;
  extractionStatus: 'pending' | 'processing' | 'completed' | 'failed';
  extractionProgress: number; // 0-100
}
```

### CodeBlock Model
```typescript
interface CodeBlock {
  id: string;
  videoId: string;
  timestamp: number;
  endTimestamp?: number;
  code: string;
  language: 'python' | 'javascript';
  confidence: number; // 0-1
  rawText: string; // OCR output before cleaning
  frameNumber: number;
}
```

### ExecutionLog Model
```typescript
interface ExecutionLog {
  id: string;
  userId: string;
  code: string;
  language: string;
  output: string;
  error?: string;
  executionTime: number;
  timestamp: Date;
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Video Format Validation
*For any* video file upload, if the file has a supported format (MP4, WebM, MOV), the system SHALL accept it; if the file has an unsupported format, the system SHALL reject it with an appropriate error message.
**Validates: Requirements 1.1**

### Property 2: Code Block Timestamp Ordering
*For any* set of extracted code blocks from a video, the blocks SHALL be ordered chronologically by their timestamp values, with earlier timestamps appearing before later ones.
**Validates: Requirements 2.4**

### Property 3: Language Detection Consistency
*For any* code block extracted from a video, the detected language SHALL be consistent with the actual code syntax (Python code detected as Python, JavaScript code detected as JavaScript).
**Validates: Requirements 2.3, 5.1**

### Property 4: Timestamp Synchronization
*For any* video timestamp, when the user seeks to that timestamp, the system SHALL display the code block that corresponds to that timestamp (or the most recent code block before that timestamp if no exact match exists).
**Validates: Requirements 4.1, 4.2**

### Property 5: Code Execution Isolation
*For any* code execution request, the executed code SHALL NOT have access to the file system, system processes, or other users' data; any attempt to access these resources SHALL result in an error.
**Validates: Requirements 6.1, 6.2**

### Property 6: Execution Timeout Enforcement
*For any* code execution that exceeds the timeout limit, the system SHALL terminate the execution and return a timeout error without allowing the code to continue running.
**Validates: Requirements 6.3**

### Property 7: Syntax Highlighting Accuracy
*For any* code block displayed in the editor, the syntax highlighting SHALL correctly identify and color keywords, variables, strings, and comments according to the detected language's syntax rules.
**Validates: Requirements 8.1**

### Property 8: Error Message Accuracy
*For any* code execution that produces an error, the error message SHALL include the line number where the error occurred and a description of the error.
**Validates: Requirements 3.5, 8.3**

### Property 9: Code Editor State Persistence
*For any* code modification in the editor, the modified code SHALL be retained in the editor state until the user explicitly clears it or loads a different code block.
**Validates: Requirements 3.2**

### Property 10: Multi-Language Execution
*For any* code block with a detected language (Python or JavaScript), the system SHALL execute it using the appropriate runtime for that language.
**Validates: Requirements 5.2**

## Error Handling

### Video Processing Errors
- **Invalid Format**: Return 400 with message "Unsupported video format. Supported formats: MP4, WebM, MOV"
- **URL Unreachable**: Return 400 with message "Unable to fetch video from URL"
- **File Too Large**: Return 413 with message "Video file exceeds maximum size limit"
- **Processing Timeout**: Return 504 with message "Video processing timed out"

### Code Extraction Errors
- **No Code Detected**: Return 200 with empty code blocks array
- **OCR Confidence Low**: Include confidence score in response; flag for manual review if below threshold
- **Language Detection Failed**: Default to JavaScript; allow user to override

### Code Execution Errors
- **Syntax Error**: Return execution result with error message and line number
- **Runtime Error**: Return execution result with error message and stack trace
- **Timeout**: Return 408 with message "Code execution exceeded timeout limit"
- **Resource Limit**: Return 429 with message "Resource limit exceeded"
- **Unsupported Language**: Return 400 with message "Language not supported"

### UI/UX Error Handling
- Display user-friendly error messages in modal dialogs
- Provide retry options for transient errors
- Log all errors for debugging and monitoring
- Show loading states during long operations

## Testing Strategy

### Unit Testing Approach
- Test individual components in isolation (VideoPlayer, CodeEditor, CodeBlockList)
- Test service functions with mock data (video upload validation, language detection)
- Test data model transformations and validations
- Test error handling paths
- Use Jest as the testing framework

### Property-Based Testing Approach
- Use fast-check library for property-based testing
- Run each property test with minimum 100 iterations
- Generate random but valid inputs (video files, code snippets, timestamps)
- Verify properties hold across diverse input combinations
- Each property test tagged with requirement reference

### Test Coverage Areas
1. **Video Upload**: Valid/invalid formats, size limits, URL validation
2. **Code Extraction**: Timestamp ordering, language detection, code block accuracy
3. **Code Execution**: Sandbox isolation, timeout enforcement, output capture
4. **Timestamp Sync**: Seeking behavior, code block matching
5. **UI Responsiveness**: Layout adaptation, state updates
6. **Error Handling**: All error paths and user-facing messages

### Integration Testing
- Test end-to-end flow: upload video → extract code → display → execute
- Test video player and code editor synchronization
- Test code block navigation and selection
- Test execution output display

