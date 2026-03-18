# Sequence Diagram Generator Skill

A generic, reusable template for creating Mermaid sequence diagrams for any system or use case.

## Skill Usage

Use this template to create sequence diagrams for any system architecture, communication flow, or process. The template is system-agnostic and can be adapted for any domain.

## Basic Template

```mermaid
sequenceDiagram
    participant A as [Actor/Component 1]
    participant B as [Actor/Component 2]
    participant C as [Actor/Component 3]
    participant D as [Actor/Component 4]

    Note over A, D: === [Process Name] ===

    %% Phase 1: [Phase Name]
    rect rgb(200, 255, 200)
        Note over A, B: Phase 1: [Phase Description]
        A->>B: [Action description]
        B->>C: [Action description]
        C-->>B: [Response]
        B-->>A: [Response]
    end

    %% Phase 2: [Phase Name]
    rect rgb(200, 220, 255)
        Note over B, D: Phase 2: [Phase Description]
        B->>C: [Action description]
        C->>D: [Action description]
        D-->>C: [Response]
        C-->>B: [Response]
        B-->>A: [Response]
    end

    Note over A, D: === [Process Name] Complete ===
```

## Arrow Types

| Arrow | Meaning |
|-------|---------|
| `->>` | Solid line with arrowhead (sync call) |
| `-->>` | Dashed line with arrowhead (async/response) |
| `-x` | Solid line with cross (failed) |
| `--x` | Dashed line with cross (failed response) |
| `->` | Solid line without arrowhead (notification) |

## Customization Points

### Participants
Replace `[Actor/Component]` with actual system components:
- Services, APIs, databases
- Users, systems, devices
- Microservices, modules, classes
- External systems, third-party APIs

### Phases
Add/remove phases based on the process:
1. Initiation/Setup
2. Processing/Execution
3. Validation/Verification
4. Completion/Cleanup
5. Error Handling (if needed)

### Color Coding
Use different colors for different phase types:
- `rgb(200, 255, 200)` - Success/Initiation (green)
- `rgb(200, 220, 255)` - Processing (blue)
- `rgb(255, 255, 200)` - Transfer/Data (yellow)
- `rgb(220, 200, 255)` - Verification (purple)
- `rgb(255, 220, 200)` - Completion (orange)
- `rgb(255, 200, 200)` - Errors/Failures (red)

## Looping

```mermaid
sequenceDiagram
    participant A as Client
    participant B as Server

    loop Retry Attempts
        A->>B: Request
        B-->>A: Response
    end
```

## Alt/Else (Conditional)

```mermaid
sequenceDiagram
    participant A as Client
    participant B as Server

    alt Success Case
        A->>B: Request
        B-->>A: Success Response
    else Failure Case
        A->>B: Request
        B--x A: Error Response
    end
```

## Parallel Processing

```mermaid
sequenceDiagram
    participant A as Orchestrator
    participant B as Service 1
    participant C as Service 2

    par Parallel Calls
        A->>B: Request 1
        A->>C: Request 2
    end
    B-->>A: Response 1
    C-->>A: Response 2
```

## Notes

```mermaid
sequenceDiagram
    participant A as Client
    participant B as Server

    Note over A: This is a note on Client
    Note over A, B: This spans Client and Server
    Note right of B: Note to the right of Server

    A->>B: Request
```

## Negative/Exception Flows

```mermaid
sequenceDiagram
    participant A as Client
    participant B as Server
    participant C as Database

    rect rgb(255, 200, 200)
        Note over A, C: Error Flow
        A->>B: Request
        B->>C: Query
        C--x B: Database Error
        B--x A: Error Response
    end
```

## Activation/Deactivation

```mermaid
sequenceDiagram
    participant A as Client
    participant B as Server

    A->>+B: Request
    B->>B: Process internally
    B-->>-A: Response
```

## Usage Instructions

1. **Identify participants**: List all actors, services, or components involved
2. **Map the flow**: Outline the sequence of interactions
3. **Choose structure**: Single flow, multiple phases, error handling, etc.
4. **Customize**: Replace placeholders with actual names and descriptions
5. **Add details**: Include error handling, loops, conditionals as needed
6. **Style**: Use appropriate colors and notes for clarity

## Reusable Patterns

### Request-Response
```
Participant A->>Participant B: Request
Participant B-->>Participant A: Response
```

### Fire-and-Forget
```
Participant A->>Participant B: Notification
```

### Error Handling
```
Participant A->>Participant B: Request
Participant B--xParticipant A: Error
```

### Async Processing
```
Participant A->>+Participant B: Start Processing
Participant B-->>-Participant A: Processing Complete
```

## Notes

- Keep participant names concise but descriptive
- Use phases to organize complex flows
- Add notes for clarification where needed
- Use color coding consistently across diagrams
- Include both happy path and error scenarios
- Consider adding timestamps or durations if relevant
