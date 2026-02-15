# Design Document: Algorithmic Visualizer with AI Assistant

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend (React)                      │
├──────────────────┬──────────────────┬──────────────────────┤
│   Code Editor    │   Visualization  │   AI Chat Interface  │
│   Component      │   Engine         │   Component          │
└────────┬─────────┴────────┬─────────┴──────────┬───────────┘
         │                  │                     │
         └──────────────────┼─────────────────────┘
                            │
                   ┌────────▼────────┐
                   │  State Manager  │
                   │  (Redux/Zustand)│
                   └────────┬────────┘
                            │
         ┌──────────────────┼──────────────────┐
         │                  │                  │
    ┌────▼─────┐    ┌──────▼──────┐    ┌─────▼──────┐
    │ Code     │    │ Execution   │    │ AI Service │
    │ Parser   │    │ Engine      │    │ API        │
    └──────────┘    └─────────────┘    └────────────┘
```

### 1.2 Component Architecture

**Frontend Layer:**
- React-based SPA with TypeScript
- Component library: Material-UI or Tailwind CSS
- State management: Redux Toolkit or Zustand

**Backend Layer (Optional for MVP):**
- Node.js/Express for API endpoints
- WebSocket support for real-time updates
- AI API proxy to secure API keys

**External Services:**
- LLM API (OpenAI GPT-4, Anthropic Claude, or Llama)
- Code execution sandbox (optional: Judge0, Piston API)

## 2. Core Components Design

### 2.1 Code Editor Component

**Technology:** Monaco Editor (VS Code's editor) or CodeMirror

**Features:**
- Syntax highlighting for Python, JavaScript, C++
- Line number display
- Current execution line highlighting
- Breakpoint markers
- Read-only mode during execution

**State:**
```typescript
interface CodeEditorState {
  code: string;
  language: 'python' | 'javascript' | 'cpp';
  currentLine: number | null;
  breakpoints: Set<number>;
  isExecuting: boolean;
}
```

### 2.2 Visualization Engine

**Technology:** D3.js or Konva.js for canvas rendering

**Responsibilities:**
- Render data structure representations
- Animate state transitions
- Handle user interactions (zoom, pan, click)
- Update visual elements based on execution state

**Data Structure Renderers:**

```typescript
interface VisualNode {
  id: string;
  value: any;
  position: { x: number; y: number };
  connections: string[];
  metadata: Record<string, any>;
}

interface Renderer {
  render(nodes: VisualNode[]): void;
  animate(from: VisualNode[], to: VisualNode[]): Promise<void>;
  highlight(nodeId: string): void;
  clear(): void;
}

class LinkedListRenderer implements Renderer { }
class StackRenderer implements Renderer { }
class TreeRenderer implements Renderer { }
// ... other renderers
```

**Layout Algorithms:**
- Linked List: Horizontal linear layout
- Stack/Queue: Vertical/horizontal box layout
- Tree: Hierarchical tree layout (Reingold-Tilford algorithm)
- Graph: Force-directed layout

### 2.3 Execution Engine

**Approach:** Abstract Syntax Tree (AST) interpretation

**Flow:**
1. Parse code into AST
2. Convert AST to execution steps
3. Execute steps one at a time
4. Emit state changes after each step

```typescript
interface ExecutionStep {
  lineNumber: number;
  operation: string;
  before: DataStructureState;
  after: DataStructureState;
  variables: Record<string, any>;
  description: string;
}

class ExecutionEngine {
  parse(code: string, language: string): ExecutionStep[];
  executeStep(step: ExecutionStep): void;
  getCurrentState(): DataStructureState;
  reset(): void;
}
```

**Supported Operations Mapping:**
```typescript
const operationMap = {
  'LinkedList.insert': (list, value, position) => { /* ... */ },
  'Stack.push': (stack, value) => { /* ... */ },
  'Tree.insert': (tree, value) => { /* ... */ },
  // ... more operations
};
```

### 2.4 AI Chatbot Component

**Technology:** 
- UI: Custom chat interface with React
- Backend: LLM API integration (OpenAI SDK, Anthropic SDK)
- Context management: Conversation history + current visualization state

**Architecture:**

```typescript
interface ChatMessage {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  visualizationContext?: DataStructureState;
}

interface AIService {
  sendMessage(
    message: string, 
    context: VisualizationContext
  ): Promise<ChatMessage>;
  
  generateVisualization(
    query: string
  ): Promise<{ code: string; dataStructure: string }>;
  
  explainConcept(
    concept: string, 
    currentState?: DataStructureState
  ): Promise<string>;
}
```

**Prompt Engineering Strategy:**

```typescript
const systemPrompt = `
You are an educational AI assistant specializing in data structures 
and algorithms. Your role is to:
1. Explain concepts clearly for second-year CS students
2. Generate code examples that can be visualized
3. Provide step-by-step explanations
4. Use analogies and visual descriptions
5. Reference the current visualization state when relevant

Current visualization context: {context}
`;
```

**Context Injection:**
- Current data structure type
- Current state (node values, connections)
- Recent operations performed
- User's code snippet

### 2.5 State Management

**Global State Structure:**

```typescript
interface AppState {
  editor: {
    code: string;
    language: string;
    currentLine: number | null;
  };
  
  execution: {
    steps: ExecutionStep[];
    currentStepIndex: number;
    isPlaying: boolean;
    speed: number; // ms per step
  };
  
  visualization: {
    dataStructure: DataStructureState;
    selectedNode: string | null;
    zoomLevel: number;
    panOffset: { x: number; y: number };
  };
  
  chat: {
    messages: ChatMessage[];
    isLoading: boolean;
    isOpen: boolean;
  };
  
  ui: {
    theme: 'light' | 'dark';
    layout: 'split' | 'stacked';
    sidebarOpen: boolean;
  };
}
```

## 3. User Interface Design

### 3.1 Layout Structure

```
┌─────────────────────────────────────────────────────────────┐
│  Header: Logo | Examples Dropdown | Settings | Help         │
├──────────────────────────┬──────────────────────────────────┤
│                          │                                  │
│   Code Editor Panel      │   Visualization Panel            │
│   ┌──────────────────┐   │   ┌──────────────────────────┐   │
│   │                  │   │   │                          │   │
│   │  1  def push():  │   │   │      ┌───┐              │   │
│   │  2    ...        │   │   │      │ 5 │              │   │
│   │                  │   │   │      └─┬─┘              │   │
│   │                  │   │   │        │                │   │
│   │                  │   │   │      ┌─▼─┐              │   │
│   │                  │   │   │      │ 3 │              │   │
│   └──────────────────┘   │   │      └─┬─┘              │   │
│                          │   │        │                │   │
│   Controls:              │   │      ┌─▼─┐              │   │
│   [◀] [▶] [▶▶] [⟲]      │   │      │ 1 │              │   │
│   Speed: [====|---]      │   │      └───┘              │   │
│                          │   │                          │   │
│                          │   │   Variables: top = 2     │   │
│                          │   └──────────────────────────┘   │
├──────────────────────────┴──────────────────────────────────┤
│  AI Chat Panel (Collapsible)                                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ User: How does a stack push work?                    │   │
│  │ AI: A stack push adds an element to the top...      │   │
│  │ [Input field...] [Send]                             │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Visualization Design Patterns

**Linked List:**
- Nodes: Rounded rectangles with value and pointer
- Arrows: Curved lines showing next/prev pointers
- Colors: Active node (green), visited (blue), default (gray)

**Stack:**
- Vertical boxes stacked on top of each other
- Top pointer indicator
- Push animation: Slide in from top
- Pop animation: Fade out and slide up

**Binary Tree:**
- Circular nodes with values
- Lines connecting parent to children
- Level-based vertical spacing
- Balanced horizontal distribution

**Animation Principles:**
- Duration: 300-800ms per transition
- Easing: ease-in-out for smooth motion
- Highlight: Pulse effect for active elements
- Color coding: Consistent across all visualizations

## 4. AI Integration Design

### 4.1 Chatbot Capabilities

**Query Types:**

1. **Concept Explanation**
   - Input: "Explain binary search trees"
   - Output: Text explanation + offer to generate visualization

2. **Code Generation**
   - Input: "Show me how to implement a queue"
   - Output: Code snippet + automatic visualization setup

3. **Current State Explanation**
   - Input: "What's happening in this step?"
   - Output: Explanation referencing current visualization

4. **Debugging Help**
   - Input: "Why isn't my linked list working?"
   - Output: Analysis of code + suggestions

5. **Complexity Analysis**
   - Input: "What's the time complexity of this operation?"
   - Output: Big-O explanation with visual examples

### 4.2 Visual Generation from Chat

**Flow:**
1. User asks: "Show me a stack with 5 elements"
2. AI generates code: `stack.push(1); stack.push(2); ...`
3. System loads code into editor
4. Auto-execute to show final state
5. AI explains: "Here's a stack with 5 elements..."

**Implementation:**

```typescript
async function handleVisualizationRequest(query: string) {
  const response = await aiService.generateVisualization(query);
  
  // Load generated code
  dispatch(setCode(response.code));
  dispatch(setDataStructure(response.dataStructure));
  
  // Execute automatically
  await executeAllSteps();
  
  // Return explanation
  return response.explanation;
}
```

## 5. Data Flow

### 5.1 Execution Flow

```
User clicks "Next Step"
  ↓
Execution Engine processes current step
  ↓
State Manager updates data structure state
  ↓
Visualization Engine receives new state
  ↓
Renderer animates transition
  ↓
Code Editor highlights next line
```

### 5.2 AI Interaction Flow

```
User sends chat message
  ↓
Collect current context (code, state, history)
  ↓
Send to AI API with system prompt
  ↓
Receive response
  ↓
Parse for special commands (e.g., generate code)
  ↓
Execute commands if present
  ↓
Display response in chat
```

## 6. Technology Stack

### Frontend
- **Framework:** React 18+ with TypeScript
- **State Management:** Zustand or Redux Toolkit
- **Code Editor:** Monaco Editor
- **Visualization:** D3.js or Konva.js
- **UI Components:** Material-UI or Tailwind CSS + Headless UI
- **Animation:** Framer Motion
- **Build Tool:** Vite

### Backend (Optional)
- **Runtime:** Node.js with Express
- **API Proxy:** For securing AI API keys
- **WebSocket:** Socket.io for real-time features

### AI Integration
- **Primary:** OpenAI GPT-4 API or Anthropic Claude
- **Fallback:** Open-source models (Llama via Ollama)
- **SDK:** Official SDKs for chosen provider

### Development Tools
- **Version Control:** Git
- **Package Manager:** npm or pnpm
- **Linting:** ESLint + Prettier
- **Testing:** Vitest + React Testing Library

## 7. Security Considerations

- API keys stored in environment variables, never in frontend
- Backend proxy for AI API calls
- Input sanitization for code execution
- Rate limiting on AI requests
- Content filtering for inappropriate queries

## 8. Performance Optimization

- Lazy loading for visualization renderers
- Memoization of expensive computations
- Virtual scrolling for large data structures
- Debouncing for user inputs
- Code splitting for faster initial load

## 9. Accessibility Features

- Keyboard shortcuts for all controls
- ARIA labels for screen readers
- High contrast mode option
- Text descriptions of visual elements
- Adjustable animation speeds (including pause)

## 10. Development Phases

**Phase 1 (MVP):**
- Basic UI layout
- Linked List and Stack visualization
- Simple step-through execution
- Basic AI chatbot integration

**Phase 2:**
- Additional data structures (Queue, Tree)
- Enhanced animations
- Code generation from chat
- Example library

**Phase 3:**
- Advanced data structures (Graph, Hash Table)
- Breakpoints and debugging features
- Export functionality
- Performance optimizations

**Phase 4:**
- User accounts and progress tracking
- Collaborative features
- Mobile responsiveness
- Advanced AI capabilities
