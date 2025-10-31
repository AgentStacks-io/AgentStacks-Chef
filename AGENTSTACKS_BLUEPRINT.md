# AgentStacks Transformation Blueprint

**Version:** 1.0  
**Date:** 2025-01-XX  
**License:** Apache-2.0  
**Copyright:** Vessels Publishing LLC 2025  
**Based on:** Chef by Convex (Apache-2.0)

---

## Executive Summary

AgentStacks is a fork of the open-source [Chef](https://github.com/get-convex/chef) project, designed to extend its multi-agent orchestration capabilities with a specialized backend stack, cloud compute orchestration, and industry-specific agent templates. This document outlines the complete transformation strategy from Chef to AgentStacks.

### Core Value Propositions

1. **Multi-Agent Orchestration**: Specialized agent teams (UI/UX, Security, Coding, Research) working collaboratively
2. **Hybrid Compute**: Intelligent routing between local and cloud GPU resources
3. **Semantic Memory**: 3-tier memory architecture (STM/LTM/LIFE) using custom backend stack
4. **Industry Templates**: Pre-configured agent teams for specific use cases (Bible study, video production, code review)
5. **White-Label Ready**: User-customizable branding for enterprise deployments

---

## Architecture Overview

### Current State (Chef)

```
Chef Architecture:
├── app/                    # React frontend (Remix)
├── chef-agent/             # Agentic orchestration engine
├── chefshot/               # CLI automation tool
├── convex/                 # Convex database backend
├── template/               # Project scaffolding
└── test-kitchen/           # Agent testing harness
```

### Target State (AgentStacks)

```
AgentStacks Architecture:
├── app/                    # React frontend (rebranded)
├── agentstacks-agent/      # Enhanced orchestration engine
│   ├── Boss Agent          # Supervisor/task router
│   ├── Coding Agent        # Code generation/debugging
│   ├── Security Agent      # Vulnerability scanning
│   ├── UI/UX Agent         # Design/component generation
│   └── Research Agent      # Knowledge retrieval
├── agentstacks-shot/       # CLI automation tool (rebranded)
├── backend/                # Custom backend stack
│   ├── Memvid              # Semantic biblical search
│   ├── Apache AGE          # Graph relationships
│   ├── ChromaDB            # Vector embeddings
│   └── PostgreSQL          # Relational data
├── compute/                # Cloud GPU orchestration
│   ├── Northflank API      # Primary compute provider
│   ├── RunPod API          # Spot instance fallback
│   └── Auto-shutdown       # Cost optimization
├── templates/              # Industry-specific agent teams
│   ├── bible-study/        # Biblical research agents
│   ├── video-production/   # Content creation pipeline
│   ├── code-review/        # Security & style auditing
│   └── research/           # Multi-agent research
└── test-kitchen/           # Agent testing (enhanced)
```

---

## Phase 1: Rebranding & Attribution

### 1.1 Legal & Documentation

**Objective:** Rebrand all user-facing elements while maintaining proper attribution to Chef.

#### Actions:

1. **Update README.md**
   - Add prominent attribution: "AgentStacks is a fork of Chef by Convex"
   - Include link to original repository
   - Add "Powered by Chef" badge (similar to Kilo Code's approach with Cline)
   - Update all references: Chef → AgentStacks, Convex → AgentStacks

2. **Update LICENSE**
   - Maintain Apache-2.0 license
   - Add copyright notice: "Vessels Publishing LLC 2025"
   - Include original copyright notice from Chef
   - Add NOTICE file with full attribution

3. **Create ATTRIBUTION.md**
   - Detailed credit to Chef/Convex team
   - List of original contributors
   - Changes made in fork
   - Links to original project

4. **Update CONTRIBUTING.md**
   - AgentStacks contribution guidelines
   - Reference to Chef contribution model
   - Community links (Discord, GitHub Discussions)

### 1.2 Visual Branding

#### Logo Replacement Map:

| Current File | Replacement | Source | Notes |
|--------------|-------------|--------|-------|
| `public/chef.svg` | `agentstacks/icons/agentstacks_clt.svg` | Main logo | Used in app header |
| `public/github-header-dark.svg` | `agentstacks/icons/letterpress-dark.svg` | Dark mode GitHub banner | Repository social preview |
| `public/github-header-light.svg` | `agentstacks/icons/letterpress-light.svg` | Light mode GitHub banner | Repository social preview |
| `public/favicon.svg` | `agentstacks/icons/agentstacks_mac-thin.svg` | Browser favicon | Small icon format |
| `public/apple-touch-icon.png` | `agentstacks/icons/agentstacks-main_1024_no-bg.png` | iOS home screen icon | 1024x1024 PNG |

#### Additional Branding Files:

Create in `public/` directory:
- `social_preview_index.png` - Updated with AgentStacks branding
- `social_preview_share.png` - Updated for social media sharing
- `agentstacks-wordmark.svg` - Text logo for documentation
- `powered-by-chef-badge.svg` - Attribution badge for footer

### 1.3 Package & Directory Renaming

#### Workspace Packages:

```yaml
# pnpm-workspace.yaml
packages:
  - 'agentstacks-shot'      # was: chefshot
  - 'test-kitchen'          # keep name (generic)
  - 'agentstacks-agent'     # was: chef-agent
```

#### Directory Renaming Strategy:

**Phase 1a - Package Names (Low Risk):**
- Update `chef-agent/package.json` → `name: "agentstacks-agent"`
- Update `chefshot/package.json` → `name: "agentstacks-shot"`
- Update all import paths in codebase

**Phase 1b - Directory Names (After testing):**
- `chef-agent/` → `agentstacks-agent/`
- `chefshot/` → `agentstacks-shot/`
- Update all path references in configs

### 1.4 Text Search & Replace

**High-Priority Replacements:**

| Search Term | Replace With | Scope | Case Sensitive |
|-------------|--------------|-------|----------------|
| `Chef` | `AgentStacks` | User-facing text only | Yes |
| `chef` | `agentstacks` | URLs, package names | Yes |
| `CHEF` | `AGENTSTACKS` | Environment variables | Yes |
| `Convex` | `AgentStacks` | User-facing only | Yes |
| `convex.dev` | `agentstacks.io` | Documentation URLs | Yes |

**Exceptions (DO NOT REPLACE):**

- `convex/` directory (backend code until Phase 2)
- `@convex-dev/*` package names (dependencies)
- Code comments referencing original Chef architecture
- Technical debt notes mentioning Convex-specific features

**Search Strategy:**

```bash
# Find all instances of "Chef" in user-facing files
rg "Chef" --type-add 'docs:*.{md,mdx,txt}' -t docs
rg "Chef" --type-add 'ui:*.{tsx,jsx}' -t ui

# Find package.json files
find . -name "package.json" -exec grep -l "chef" {} \;

# Find import statements
rg "from ['\"].*chef.*['\"]" --type ts --type tsx
```

---

## Phase 2: Backend Migration

### 2.1 Memory Architecture (3-Tier System)

**Objective:** Replace Convex database with custom stack for semantic memory.

#### Memory Tiers:

```typescript
// backend/memory/types.ts

export interface MemoryTier {
  STM: ShortTermMemory;    // Current session, PostgreSQL
  LTM: LongTermMemory;     // Vector embeddings, ChromaDB
  LIFE: LifetimeMemory;    // Knowledge graph, Apache AGE + Memvid
}

// Short-Term Memory (Session State)
interface ShortTermMemory {
  database: 'PostgreSQL';
  tables: ['sessions', 'chat_history', 'user_preferences'];
  retention: '24 hours';
}

// Long-Term Memory (Semantic Search)
interface LongTermMemory {
  database: 'ChromaDB';
  collections: ['code_snippets', 'documentation', 'conversations'];
  embedding_model: 'BGE-M3';
  retention: '90 days';
}

// LIFE Memory (Knowledge Graph)
interface LifetimeMemory {
  databases: ['Apache AGE', 'Memvid'];
  purpose: 'Relationship mapping + biblical search';
  retention: 'Permanent';
}
```

#### Database Schema Migration:

**From Convex:**
```javascript
// convex/schema.ts (current)
export default defineSchema({
  chats: defineTable({
    userId: v.string(),
    messages: v.array(v.object({ ... })),
    createdAt: v.number(),
  }),
  users: defineTable({ ... }),
});
```

**To Custom Stack:**
```sql
-- PostgreSQL (STM)
CREATE TABLE sessions (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  expires_at TIMESTAMPTZ,
  metadata JSONB
);

CREATE TABLE chat_history (
  id UUID PRIMARY KEY,
  session_id UUID REFERENCES sessions(id),
  agent_id VARCHAR(50),
  message TEXT,
  role VARCHAR(20),
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

```cypher
-- Apache AGE (LIFE - Graph)
CREATE GRAPH agentstacks_knowledge;

-- Agent relationships
CREATE (:Agent {name: 'BossAgent', type: 'supervisor'})-[:MANAGES]->(:Agent {name: 'CodingAgent'});
CREATE (:Agent {name: 'BossAgent'})-[:MANAGES]->(:Agent {name: 'SecurityAgent'});

-- Knowledge relationships
CREATE (:Concept {name: 'Logos', domain: 'theology'})-[:RELATED_TO]->(:Passage {ref: 'John 1:1'});
```

```python
# ChromaDB (LTM - Vector)
import chromadb

client = chromadb.Client()
collection = client.create_collection(
    name="agentstacks_code_memory",
    metadata={"description": "Code snippets and patterns"}
)

collection.add(
    documents=["function example() { ... }"],
    metadatas=[{"language": "javascript", "pattern": "async"}],
    ids=["snippet_001"]
)
```

### 2.2 API Abstraction Layer

**Objective:** Create unified API that abstracts backend complexity.

```typescript
// backend/api/MemoryService.ts

export class MemoryService {
  private stm: PostgreSQLClient;
  private ltm: ChromaDBClient;
  private life: { age: ApacheAGEClient; memvid: MemvidClient };

  async store(data: MemoryInput): Promise<void> {
    // Route to appropriate tier based on data type
    if (data.type === 'session') {
      await this.stm.insert(data);
    } else if (data.type === 'semantic') {
      await this.ltm.embed(data);
    } else if (data.type === 'knowledge') {
      await this.life.age.createNode(data);
    }
  }

  async retrieve(query: MemoryQuery): Promise<MemoryResult[]> {
    // Parallel search across all tiers
    const [stmResults, ltmResults, lifeResults] = await Promise.all([
      this.stm.query(query),
      this.ltm.search(query),
      this.life.age.traverse(query),
    ]);

    return this.mergeResults(stmResults, ltmResults, lifeResults);
  }
}
```

### 2.3 Migration Script

```typescript
// scripts/migrate-from-convex.ts

import { ConvexClient } from 'convex/browser';
import { MemoryService } from '../backend/api/MemoryService';

async function migrateData() {
  const convex = new ConvexClient(process.env.VITE_CONVEX_URL);
  const memory = new MemoryService();

  // 1. Export all chats from Convex
  const chats = await convex.query(api.chats.listAll);

  // 2. Transform and import to new stack
  for (const chat of chats) {
    await memory.store({
      type: 'session',
      data: chat,
      tier: 'STM'
    });
  }

  console.log(`Migrated ${chats.length} chats`);
}
```

---

## Phase 3: Cloud Compute Orchestration

### 3.1 Compute Router

**Objective:** Intelligently route tasks to local or cloud based on requirements.

```typescript
// compute/ComputeRouter.ts

interface ComputeRequirements {
  model: string;
  estimatedTokens: number;
  priority: 'low' | 'medium' | 'high';
  maxCostUSD: number;
}

export class ComputeRouter {
  private readonly LOCAL_THRESHOLD = 8000; // tokens
  private readonly GPU_MODELS = ['llama-70b', 'codellama-34b', 'sdxl'];

  async route(task: AgentTask): Promise<ComputeTarget> {
    const requirements = this.estimateRequirements(task);

    // Fast, cheap tasks → run locally
    if (requirements.estimatedTokens < this.LOCAL_THRESHOLD) {
      return { type: 'local', model: this.selectLocalModel(task) };
    }

    // Heavy tasks → cloud GPU
    if (this.GPU_MODELS.includes(requirements.model)) {
      return {
        type: 'cloud',
        provider: await this.selectProvider(requirements),
        gpu: this.selectGPU(requirements),
      };
    }

    // Default → cloud CPU
    return { type: 'cloud', provider: 'northflank', instance: 'standard' };
  }

  private async selectProvider(req: ComputeRequirements): Promise<Provider> {
    // Check Northflank availability
    const northflankAvailable = await this.checkAvailability('northflank');
    if (northflankAvailable && req.priority === 'high') {
      return 'northflank';
    }

    // Fallback to RunPod spot instances
    return 'runpod';
  }
}
```

### 3.2 Northflank Integration

```typescript
// compute/providers/Northflank.ts

import { NorthflankAPI } from '@northflank/sdk';

export class NorthflankProvider {
  private client: NorthflankAPI;

  async spinUp(config: GPUConfig): Promise<ComputeInstance> {
    const deployment = await this.client.deployments.create({
      gpu: config.gpu, // 'A100' | 'H100'
      image: config.dockerImage,
      env: {
        MODEL_NAME: config.model,
        AUTO_SHUTDOWN_MINUTES: '15',
      },
    });

    // Wait for ready state
    await this.waitForReady(deployment.id);

    return {
      id: deployment.id,
      endpoint: deployment.url,
      shutdownHandle: () => this.shutdown(deployment.id),
    };
  }

  async shutdown(deploymentId: string): Promise<void> {
    await this.client.deployments.delete(deploymentId);
    console.log(`Shutdown deployment ${deploymentId}`);
  }
}
```

### 3.3 Cost Tracking

```typescript
// compute/CostTracker.ts

export class CostTracker {
  async trackUsage(instance: ComputeInstance, duration: number) {
    const cost = this.calculateCost(instance.type, duration);

    await this.db.insert('compute_usage', {
      user_id: instance.userId,
      provider: instance.provider,
      gpu_type: instance.gpu,
      duration_minutes: duration,
      cost_usd: cost,
      timestamp: new Date(),
    });

    // Alert if over budget
    const monthlyTotal = await this.getMonthlyTotal(instance.userId);
    if (monthlyTotal > instance.user.budget) {
      await this.sendBudgetAlert(instance.userId);
    }
  }
}
```

---

## Phase 4: Specialized Agent Teams

### 4.1 Agent Template System

```typescript
// templates/AgentTemplate.ts

export interface AgentTemplate {
  id: string;
  name: string;
  description: string;
  agents: AgentConfig[];
  supervisor: string;
  requiredTools: string[];
  estimatedCost: CostEstimate;
}

export interface AgentConfig {
  id: string;
  role: string;
  model: string;
  localModel?: string;    // Fallback for local execution
  cloudModel?: string;    // Cloud GPU model
  tools: string[];
  systemPrompt: string;
  temperature: number;
}
```

### 4.2 Bible Study Team Template

```typescript
// templates/bible-study/team.ts

export const BibleStudyTeam: AgentTemplate = {
  id: 'bible-study-v1',
  name: 'Bible Study Agent Team',
  description: 'Theological research and biblical analysis',
  supervisor: 'BossAgent',
  
  agents: [
    {
      id: 'researcher',
      role: 'Scripture Researcher',
      localModel: 'qwen3-vl-8b',
      tools: ['memvid_search', 'cross_reference', 'concordance'],
      systemPrompt: `You are a biblical scholar specializing in finding 
        relevant passages and cross-references. Use Memvid to search the 
        Bible semantically across translations.`,
      temperature: 0.3,
    },
    {
      id: 'commentator',
      role: 'Theological Commentator',
      cloudModel: 'llama-70b',  // Requires GPU
      tools: ['historical_context', 'greek_hebrew_lexicon', 'church_fathers'],
      systemPrompt: `You provide theological commentary drawing from 
        church history, original languages, and scholarly consensus.`,
      temperature: 0.7,
    },
    {
      id: 'teacher',
      role: 'Teaching Materials Generator',
      cloudModel: 'gpt-4',
      tools: ['generate_sermon_outline', 'discussion_questions', 'illustrations'],
      systemPrompt: `Create practical teaching materials from theological 
        insights for small groups and sermons.`,
      temperature: 0.8,
    },
  ],

  requiredTools: ['memvid', 'apache-age-biblical-graph'],
  
  estimatedCost: {
    perQuery: 0.15,  // USD
    localOnly: 0.00,
    cloudGPU: 0.50,
  },
};
```

### 4.3 Video Production Team Template

```typescript
// templates/video-production/team.ts

export const VideoProductionTeam: AgentTemplate = {
  id: 'video-production-v1',
  name: 'Video Production Pipeline',
  description: 'Full video creation from concept to export',
  supervisor: 'BossAgent',
  
  agents: [
    {
      id: 'scriptwriter',
      role: 'Script Writer',
      localModel: 'qwen3-8b',
      tools: ['research_topic', 'outline_generator', 'hook_creator'],
      systemPrompt: `Write engaging video scripts optimized for viewer 
        retention and SEO.`,
      temperature: 0.9,
    },
    {
      id: 'video_editor',
      role: 'Video Editor',
      cloudModel: 'video-generation-model',  // Custom model
      tools: ['ffmpeg', 'scene_detection', 'transition_generator'],
      systemPrompt: `Edit video footage based on script timing and pacing.`,
      temperature: 0.5,
    },
    {
      id: 'voice_artist',
      role: 'Voice Synthesis',
      cloudModel: 'elevenlabs-v2',
      tools: ['text_to_speech', 'voice_cloning', 'audio_mixing'],
      systemPrompt: `Generate natural voiceover from script with proper pacing.`,
      temperature: 0.6,
    },
  ],

  requiredTools: ['ffmpeg', 'elevenlabs-api'],
  
  estimatedCost: {
    perVideo: 5.00,  // USD
    localOnly: 0.50,
    cloudGPU: 12.00,
  },
};
```

### 4.4 Code Review Team Template

```typescript
// templates/code-review/team.ts

export const CodeReviewTeam: AgentTemplate = {
  id: 'code-review-v1',
  name: 'Code Review & Security Audit',
  description: 'Comprehensive code analysis and security scanning',
  supervisor: 'BossAgent',
  
  agents: [
    {
      id: 'security_auditor',
      role: 'Security Specialist',
      localModel: 'granite-8b-code',
      tools: ['snyk_scan', 'dependency_check', 'cve_lookup'],
      systemPrompt: `Scan code for security vulnerabilities, exposed secrets, 
        and dependency issues.`,
      temperature: 0.2,
    },
    {
      id: 'style_reviewer',
      role: 'Code Style Reviewer',
      localModel: 'codellama-13b',
      tools: ['eslint', 'prettier', 'custom_rules'],
      systemPrompt: `Review code for style consistency, best practices, 
        and maintainability.`,
      temperature: 0.3,
    },
    {
      id: 'test_generator',
      role: 'Test Generator',
      cloudModel: 'codellama-34b',
      tools: ['vitest', 'jest', 'playwright'],
      systemPrompt: `Generate comprehensive unit and integration tests for 
        the codebase.`,
      temperature: 0.5,
    },
  ],

  requiredTools: ['snyk', 'eslint', 'vitest'],
  
  estimatedCost: {
    perPR: 0.25,  // USD
    localOnly: 0.05,
    cloudGPU: 1.00,
  },
};
```

---

## Phase 5: White-Label & Personalization

### 5.1 User Branding System

**Objective:** Allow users to customize branding (Zed-style personalization).

```typescript
// app/lib/branding/BrandingContext.tsx

interface UserBranding {
  logo: string;           // URL or base64
  primaryColor: string;   // Hex color
  accentColor: string;
  fontFamily: string;
  companyName: string;
  footerText?: string;
}

export const BrandingProvider = ({ children }) => {
  const [branding, setBranding] = useState<UserBranding>(defaultBranding);

  // Load user branding from backend
  useEffect(() => {
    const loadBranding = async () => {
      const userBrand = await fetchUserBranding();
      if (userBrand) setBranding(userBrand);
    };
    loadBranding();
  }, []);

  return (
    <BrandingContext.Provider value={{ branding, setBranding }}>
      <style>{`
        :root {
          --brand-primary: ${branding.primaryColor};
          --brand-accent: ${branding.accentColor};
          --brand-font: ${branding.fontFamily};
        }
      `}</style>
      {children}
    </BrandingContext.Provider>
  );
};
```

### 5.2 Enterprise White-Label

```typescript
// app/routes/settings.branding.tsx

export default function BrandingSettings() {
  const { branding, setBranding } = useBranding();
  const isPro = useSubscription().tier === 'enterprise';

  if (!isPro) {
    return <UpgradePrompt feature="Custom Branding" />;
  }

  return (
    <div>
      <h2>Custom Branding</h2>
      
      <LogoUpload
        current={branding.logo}
        onUpload={(file) => setBranding({ ...branding, logo: file })}
      />
      
      <ColorPicker
        label="Primary Color"
        value={branding.primaryColor}
        onChange={(color) => setBranding({ ...branding, primaryColor: color })}
      />
      
      <Input
        label="Company Name"
        value={branding.companyName}
        onChange={(e) => setBranding({ ...branding, companyName: e.target.value })}
      />

      <PreviewPanel branding={branding} />
    </div>
  );
}
```

### 5.3 Attribution Requirements

**For all white-label deployments:**

```html
<!-- Footer attribution (required by Apache-2.0 fork terms) -->
<footer>
  <p>Powered by <a href="https://agentstacks.io">AgentStacks</a></p>
  <p>AgentStacks is a fork of <a href="https://github.com/get-convex/chef">Chef</a></p>
  <p>© {year} {userBranding.companyName}</p>
</footer>
```

---

## Phase 6: TruthOS Integration

### 6.1 Desktop ↔ Cloud Handoff

```typescript
// truthos-app/src/lib/agentstacks-client.ts

export class AgentStacksClient {
  private apiUrl = 'https://api.agentstacks.io';

  async runAgentTeam(request: AgentRequest): Promise<AgentResult> {
    // Check if task should run locally or in cloud
    const shouldUseCloud = this.estimateShouldUseCloud(request);

    if (!shouldUseCloud) {
      return this.runLocalAgent(request);
    }

    // Offload to AgentStacks cloud
    return fetch(`${this.apiUrl}/agent/run`, {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${this.getToken()}` },
      body: JSON.stringify({
        team: request.teamId,
        task: request.task,
        priority: request.priority,
      }),
    }).then(res => res.json());
  }
}
```

### 6.2 Unified Authentication

```typescript
// Shared keychain between TruthOS and AgentStacks

interface AgentStacksAuth {
  userId: string;
  apiKey: string;
  teams: string[];        // Available team templates
  subscription: Tier;
}

// In TruthOS
const auth = await authenticateWithAgentStacks({
  githubToken: truthOSAuth.github,
  email: truthOSAuth.email,
});

// Store in system keychain
keytar.setPassword('agentstacks.io', auth.userId, auth.apiKey);
```

---

## Implementation Roadmap (Revised)

**Total Duration: 18-20 weeks**  
**Approach: Iterative with validation checkpoints**

### Week 1-3: Phase 1A - Foundation & Rebranding
**Objective:** Establish project foundation with comprehensive testing

- [ ] Replace all logos and visual assets
- [ ] Update README, LICENSE, ATTRIBUTION
- [ ] Rename packages (agentstacks-agent, agentstacks-shot)
- [ ] Search/replace: Chef → AgentStacks
- [ ] Create "Powered by Chef" attribution badge
- [ ] Set up CI/CD pipelines for new branding
- [ ] **VALIDATION CHECKPOINT 1:** Full build test, attribution compliance review

### Week 4-7: Phase 1B - Backend Migration (Foundation)
**Objective:** Establish custom backend with parallel testing

- [ ] Set up PostgreSQL database
- [ ] Implement STM (Session) schema
- [ ] Create MemoryService abstraction layer
- [ ] Set up development/testing environments
- [ ] **PARALLEL MODE:** Run Convex + new stack simultaneously
- [ ] Migrate sample data (100 conversations)
- [ ] **VALIDATION CHECKPOINT 2:** Performance benchmarking vs Convex baseline

### Week 8-11: Phase 2 - Backend Migration (Advanced)
**Objective:** Complete custom backend stack

- [ ] Set up ChromaDB for vector search
- [ ] Set up Apache AGE for graph relationships
- [ ] Integrate Memvid for biblical search
- [ ] Implement LTM and LIFE tiers
- [ ] Full data migration script
- [ ] **RISK MITIGATION:** Feature flag for Convex fallback
- [ ] **VALIDATION CHECKPOINT 3:** Data integrity validation (zero loss target)

### Week 12-13: Phase 3 - Cloud Compute Foundation
**Objective:** Establish cloud infrastructure with cost controls

- [ ] Northflank API integration
- [ ] Basic ComputeRouter implementation
- [ ] Cost tracking dashboard
- [ ] Auto-shutdown safeguards
- [ ] **VALIDATION CHECKPOINT 4:** Cost monitoring and budget alerts

### Week 14-15: Phase 4A - Agent Templates (Core Development)
**Objective:** Build first specialized agent team with validation

- [ ] **Bible Study Team implementation** (Priority template)
- [ ] Template testing harness
- [ ] Integration with 3-tier memory system
- [ ] Basic documentation
- [ ] **USER TESTING PROTOCOL:** Recruit 5 beta testers
- [ ] **VALIDATION CHECKPOINT 5:** Bible Study team performance review

### Week 16-17: Phase 4B - Agent Templates (Validation & Iteration)
**Objective:** Validate and refine agent teams based on user feedback

- [ ] Beta release of Bible Study Team
- [ ] Collect and analyze user feedback
- [ ] Performance optimization based on real usage
- [ ] Cost validation against estimates
- [ ] Documentation improvements
- [ ] **RISK TRIGGER:** If user satisfaction < 80%, extend phase by 2 weeks
- [ ] **VALIDATION CHECKPOINT 6:** User satisfaction ≥ 80% before proceeding

### Week 18-19: Phase 4C - Additional Templates & White-Label
**Objective:** Launch additional templates with white-label capabilities

- [ ] Video Production Team implementation
- [ ] Code Review Team implementation
- [ ] User branding UI foundation
- [ ] Enterprise customer early access program
- [ ] **VALIDATION CHECKPOINT 7:** Template performance across all types

### Week 20: Phase 5 - TruthOS Integration & Launch Prep
**Objective:** Complete integration and prepare for launch

- [ ] AgentStacks client SDK
- [ ] Shared authentication with TruthOS
- [ ] Desktop ↔ Cloud handoff
- [ ] Final end-to-end testing
- [ ] Launch preparation and documentation
- [ ] **FINAL VALIDATION CHECKPOINT:** All systems operational

---

## Risk Mitigation Strategies & Triggers

**Objective:** Proactive identification and management of project risks with specific trigger points for intervention.

### High-Priority Risks & Mitigation Strategies

#### 1. Backend Migration Complexity (HIGH IMPACT)
**Risk:** Data loss or corruption during Convex → Custom backend migration
**Probability:** Medium | **Impact:** Critical

**Mitigation Strategies:**
- **Parallel Run Mode:** Run both systems simultaneously for 2 weeks
- **Data Validation:** Implement checksums and integrity validation for every migration
- **Rollback Plan:** Maintain Convex as fallback with feature flag
- **Backup Strategy:** Daily backups of both old and new systems

**Risk Triggers:**
- 🔴 **CRITICAL:** >0.1% data corruption in validation tests → Extend migration by 2 weeks
- 🟡 **WARNING:** Performance regression >20% vs Convex → Optimize before proceeding
- 🟡 **WARNING:** Migration time >4 hours → Optimize data transfer mechanisms

#### 2. Cloud Compute Dependencies (HIGH IMPACT)
**Risk:** Northflank/RunPod availability issues or API changes
**Probability:** High | **Impact:** High

**Mitigation Strategies:**
- **Multi-Provider Strategy:** Northflank primary, RunPod fallback
- **Local Fallback:** Graceful degradation to local models
- **Cost Monitoring:** Budget alerts at 80% of monthly allocation
- **API Monitoring:** Health checks every 5 minutes

**Risk Triggers:**
- 🔴 **CRITICAL:** Provider downtime >1 hour → Activate RunPod fallback
- 🟡 **WARNING:** GPU costs >$0.75 per task → Review task routing logic
- 🟡 **WARNING:** Auto-shutdown failures >5% → Manual intervention required

#### 3. Agent Team Validation (MEDIUM IMPACT)
**Risk:** Specialized agent teams don't meet user needs or performance targets
**Probability:** Medium | **Impact:** Medium-High

**Mitigation Strategies:**
- **Incremental Development:** Build and validate one team at a time
- **User Feedback Loop:** Weekly surveys and usage analytics
- **Performance Benchmarks:** Clear success criteria before proceeding
- **Iterative Improvement:** 2-week optimization periods

**Risk Triggers:**
- 🔴 **CRITICAL:** User satisfaction <70% after 2 weeks → Redesign team approach
- 🟡 **WARNING:** Cost per task >150% of estimate → Optimize agent configurations
- 🟡 **WARNING:** Response time >2x target → Performance optimization sprint

#### 4. Technical Complexity Creep (MEDIUM IMPACT)
**Risk:** Scope expansion beyond 18-20 week timeline
**Probability:** High | **Impact:** Medium

**Mitigation Strategies:**
- **Feature Freeze:** Core features locked by Week 12
- **Phase Gates:** Each phase must complete before next begins
- **Weekly Scope Reviews:** Regular assessment of feature additions
- **MVP Approach:** Focus on essential features first

**Risk Triggers:**
- 🔴 **CRITICAL:** Timeline slip >4 weeks → Reduce scope or increase resources
- 🟡 **WARNING:** New feature requests >2 per week → Document for Phase 2
- 🟡 **WARNING:** Technical debt >20% of sprint capacity → Dedicated refactor sprint

### Risk Response Protocols

**Daily Monitoring:**
- Build status and deployment health
- Cloud compute costs and usage
- Agent performance metrics
- User feedback and satisfaction scores

**Weekly Risk Assessment:**
- Review all risk triggers and thresholds
- Adjust mitigation strategies as needed
- Update risk register with new issues
- Escalate critical risks to stakeholders

**Escalation Matrix:**
- **Team Lead:** Technical issues, scope changes
- **Product Manager:** User feedback, feature requests  
- **Engineering Manager:** Resource allocation, timeline issues
- **Executive Sponsor:** Budget overruns, strategic pivots

---

## User Testing Protocols

**Objective:** Systematic validation of new features with real users to ensure product-market fit.

### Testing Framework Structure

#### Phase-Based Testing Approach

**1. Internal Testing (Weeks 1-12)**
- Team validation of core functionality
- Technical correctness verification
- Performance benchmarking
- Security and compliance checks

**2. Closed Beta (Weeks 13-17)**
- 10-15 trusted external testers
- Focused on agent team validation
- Detailed feedback collection
- Iterative improvements

**3. Open Beta (Weeks 18-20)**
- 50-100 users across different use cases
- Stress testing under real usage
- Cost model validation
- Final polish and optimization

### Specialized Agent Team Testing Protocols

#### Bible Study Team Testing Protocol

**Test Scenarios:**
1. **Scripture Research:** "Find verses about forgiveness in difficult situations"
2. **Cross-Reference Analysis:** "Connect the parable of the prodigal son to other passages"
3. **Teaching Materials:** "Create a 4-week sermon series on hope"
4. **Historical Context:** "Explain the cultural background of Paul's letter to the Romans"

**Success Criteria:**
- Accuracy: >90% factual correctness (verified by theological experts)
- Completeness: All three agents contribute relevant information
- Cost: <$0.50 per complete research session
- User Satisfaction: >8/10 rating from beta testers
- Response Time: <60 seconds for complete analysis

**Testing Process:**
- Recruit 5 beta testers with theological background
- Run 20 test scenarios over 2 weeks
- Collect detailed feedback on accuracy and usability
- Measure actual costs vs estimates
- Iterate on agent prompts and tool integrations

#### Video Production Team Testing Protocol

**Test Scenarios:**
1. **Short Educational Video:** "Create a 2-minute explainer on photosynthesis"
2. **Marketing Video:** "Generate a promotional video for a tech startup"
3. **Tutorial Video:** "Script and storyboard for basic coding tutorial"
4. **Social Media Content:** "Create engaging video content for LinkedIn"

**Success Criteria:**
- Script Quality: >80% user approval rating
- Visual Coherence: Smooth transitions and consistent style
- Cost: <$5 per minute of final video
- Production Time: <30 minutes for 2-minute video
- Technical Quality: HD output, clear audio, proper formatting

**Testing Process:**
- Partner with 3 content creators or marketers
- Test different video lengths and styles
- Validate cost estimates with real usage
- Collect feedback on visual quality and effectiveness
- Optimize pipeline based on bottleneck analysis

#### Code Review Team Testing Protocol

**Test Scenarios:**
1. **Security Audit:** "Review Node.js API for security vulnerabilities"
2. **Style Guide Compliance:** "Check React component against company standards"
3. **Performance Analysis:** "Identify performance bottlenecks in Python service"
4. **Test Coverage:** "Generate tests for authentication module"

**Success Criteria:**
- Security Detection: >95% accuracy for common vulnerabilities
- Style Consistency: >90% adherence to coding standards
- Test Generation: >80% test coverage for reviewed code
- Cost: <$0.25 per PR review
- Performance: <10 seconds for complete analysis

**Testing Process:**
- Work with 3 software engineering teams
- Review real pull requests and codebases
- Validate findings against expert manual reviews
- Measure accuracy of security and style detection
- Calibrate agent sensitivity to reduce false positives

### User Feedback Collection Methods

**Quantitative Metrics:**
- Task completion rates
- Time-to-completion measurements
- Cost accuracy vs estimates
- Error rates and failure modes
- User satisfaction scores (1-10 scale)

**Qualitative Feedback:**
- Weekly surveys with open-ended questions
- In-app feedback forms after each agent interaction
- Video recordings of user testing sessions
- Interview sessions with power users
- Community discussion forums

**Data Analysis:**
- Weekly aggregation of all feedback metrics
- Identification of patterns and trends
- Root cause analysis for negative feedback
- Feature usage analytics
- Performance bottleneck identification

### Testing Environment Setup

**Development Environment:**
- Isolated test data and user accounts
- Realistic test scenarios and datasets
- Monitoring and logging for all interactions
- A/B testing framework for feature comparisons

**Beta Testing Platform:**
- Staged rollout capabilities
- Feature flags for controlled testing
- User segmentation for different test groups
- Automated data collection and analysis
- User onboarding and support systems

**Production Monitoring:**
- Real-time performance dashboards
- User behavior analytics
- Cost tracking and budget alerts
- Error reporting and escalation
- Success metrics validation

---

## Success Metrics (Revised for Extended Timeline)

**Updated measurement framework for 18-20 week development cycle.**

### Phase 1A: Foundation & Rebranding (Weeks 1-3)
**Target Metrics:**
- ✅ All "Chef" references successfully replaced (100% coverage)
- ✅ Build pipeline operational with new branding (zero build failures)
- ✅ Attribution compliance verified in all user-facing content
- ✅ Performance baseline established (response times documented)
- ✅ Internal team satisfaction ≥8/10 with rebrand quality

**Measurement Methods:**
- Automated text replacement verification tools
- Build system monitoring and alerts
- Manual UI/UX review by design team
- Performance benchmarking against Chef baseline
- Team retrospective surveys

### Phase 1B: Backend Migration Foundation (Weeks 4-7)
**Target Metrics:**
- ✅ PostgreSQL integration functional (100% API coverage)
- ✅ MemoryService abstraction layer operational
- ✅ Parallel testing environment stable (zero data corruption)
- ✅ Performance within 15% of Convex baseline
- ✅ Development team productivity maintained (no velocity decrease)

**Measurement Methods:**
- API endpoint testing with automated test suites
- Data integrity validation with checksums
- Performance monitoring with real-time dashboards
- Development velocity tracking (story points per sprint)
- Code quality metrics (test coverage, linting, etc.)

### Phase 2: Backend Migration Completion (Weeks 8-11)
**Target Metrics:**
- ✅ ChromaDB vector search operational (<500ms query time)
- ✅ Apache AGE graph database integrated (<1s traversal time)
- ✅ Memvid biblical search functional (accuracy ≥95%)
- ✅ Full data migration completed (zero data loss)
- ✅ Feature parity with Convex achieved (100% feature coverage)

**Measurement Methods:**
- Query performance benchmarking
- Data migration audit with integrity checks
- Faithfulness accuracy testing with biblical scholars
- Feature comparison matrix with Chef implementation
- Load testing with realistic data volumes

### Phase 3: Cloud Compute Foundation (Weeks 12-13)
**Target Metrics:**
- ✅ GPU instance spin-up time <60 seconds (≤90% reliability)
- ✅ Cost tracking accuracy ≥95% (compared to provider billing)
- ✅ Auto-shutdown functionality ≥99% success rate
- ✅ Multi-provider failover testing successful
- ✅ Budget alert system operational (zero budget overruns)

**Measurement Methods:**
- Provider API response time monitoring
- Cost reconciliation with Northflank/RunPod billing
- Automated shutdown script success rates
- Provider availability and performance tracking
- Budget monitoring and alert verification

### Phase 4A: Agent Templates Core Development (Weeks 14-15)
**Target Metrics (Bible Study Team):**
- ✅ Agent coordination and communication verified
- ✅ Integration with 3-tier memory system functional
- ✅ Cost per query <$0.50 (target: $0.30-0.45)
- ✅ Response time <60 seconds for complete analysis
- ✅ Beta tester recruitment completed (5 participants)

**Measurement Methods:**
- Agent communication log analysis
- End-to-end system integration testing
- Real-time cost tracking during test scenarios
- Performance monitoring with timing metrics
- User recruitment and onboarding tracking

### Phase 4B: Agent Templates Validation (Weeks 16-17)
**Target Metrics:**
- ✅ User satisfaction ≥80% (Bible Study Team)
- ✅ Actual costs within 20% of estimates
- ✅ Task completion rate ≥90% across all scenarios
- ✅ Zero critical bugs or system failures
- ✅ User feedback loop operational (weekly surveys)

**Measurement Methods:**
- Weekly user satisfaction surveys (quantitative)
- In-depth user interviews (qualitative feedback)
- Real cost tracking vs budget predictions
- Task completion analytics and failure analysis
- Bug tracking and resolution metrics

### Phase 4C: Additional Templates & White-Label (Weeks 18-19)
**Target Metrics:**
- ✅ Video Production Team: <$5 per video, ≥75% user satisfaction
- ✅ Code Review Team: <$0.25 per PR, ≥90% accuracy
- ✅ White-label system: 5 enterprise customers onboarded
- ✅ Attribution compliance: 100% across all deployments
- ✅ Cross-platform compatibility verified (desktop + web)

**Measurement Methods:**
- Template-specific performance benchmarks
- Enterprise customer onboarding success rate
- Attribution compliance automated scanning
- Cross-platform testing matrix
- Customer success metrics and retention

### Phase 5: TruthOS Integration & Launch (Week 20)
**Target Metrics:**
- ✅ Desktop-cloud handoff seamless (≤5 second transition time)
- ✅ Unified authentication functional across platforms
- ✅ End-to-end user journey tested (≥90% success rate)
- ✅ System performance: ≤2s local, ≤60s cloud responses
- ✅ Security review passed (zero critical vulnerabilities)

**Measurement Methods:**
- User journey completion tracking
- Authentication flow performance testing
- Comprehensive security audit (penetration testing)
- Load testing with simulated user traffic
- Final production readiness checklist

### Overall Project Success Criteria

**Technical Success:**
- All systems operational with 99.9% uptime target
- Performance benchmarks met across all components
- Zero critical security vulnerabilities
- Complete feature parity with original Chef functionality

**Business Success:**
- Cost model validated across all tiers
- User satisfaction ≥80% across all agent teams
- Enterprise customer interest confirmed (5+ signed LOIs)
- Revenue model ready for launch (pricing and packaging defined)

**User Success:**
- Agent teams demonstrate clear value over existing solutions
- White-label system enables successful enterprise deployments
- Desktop-cloud integration provides seamless user experience
- Attribution compliance maintains legal and community standing

---

## Technical Considerations

### Backward Compatibility

**Convex Deprecation Strategy:**
- Maintain Convex integration for 6 months post-launch
- Feature flag: `USE_LEGACY_CONVEX_BACKEND`
- Migration wizard for existing users
- Export/import tools for data portability

### Performance Targets

| Metric | Target | Current (Chef) |
|--------|--------|----------------|
| Local agent response | < 2s | ~3s |
| Cloud GPU spin-up | < 45s | N/A |
| Vector search (LTM) | < 500ms | ~800ms |
| Graph traversal (LIFE) | < 1s | N/A |

### Scalability

- **Users:** 100K concurrent (horizontal PostgreSQL scaling)
- **Agents:** 1M agent runs/day (task queue with Redis)
- **Storage:** 10TB vector embeddings (ChromaDB clustering)

### Security

- [ ] API key rotation every 90 days
- [ ] Encrypt data at rest (PostgreSQL, ChromaDB)
- [ ] RBAC for agent templates
- [ ] Rate limiting per user tier
- [ ] Audit logging for all agent actions

---

## Business Model

### Pricing Tiers

**Free Tier:**
- Local agents only
- Basic templates (1 agent)
- Community support
- Attribution required

**Pro ($20/month):**
- 10 hours cloud GPU/month
- All agent templates
- Priority support
- Remove some attribution

**Enterprise (Custom):**
- Unlimited cloud compute
- White-label branding
- Custom agent teams
- Dedicated support
- On-premise deployment option

**Church/Nonprofit (FREE):**
- Pro tier features
- Sacred carve-out for 501(c)(3)
- Bible Study team priority

---

## Success Metrics

### Phase 1 (Rebranding)
- ✅ All "Chef" references replaced
- ✅ Build passes with new naming
- ✅ Attribution visible in UI/docs

### Phase 2 (Backend)
- ✅ 100% feature parity with Convex
- ✅ < 10% performance regression
- ✅ Zero data loss in migration

### Phase 3 (Cloud Compute)
- ✅ Sub-60s GPU spin-up time
- ✅ < $0.50/agent-run average cost
- ✅ 99.9% auto-shutdown reliability

### Phase 4 (Templates)
- ✅ 3+ production templates
- ✅ < $1 per template run
- ✅ 90%+ user satisfaction

### Phase 5 (White-Label)
- ✅ 5+ enterprise customers
- ✅ Full brand customization
- ✅ Attribution compliance 100%

### Phase 6 (TruthOS)
- ✅ Seamless desktop/cloud handoff
- ✅ Unified auth flow
- ✅ 50%+ tasks auto-routed correctly

---

## Next Steps

### Immediate Actions (This Week)

1. **Review Updated Blueprint** with stakeholders - Focus on 18-20 week timeline and validation checkpoints
2. **Secure Extended Resources** - Budget and timeline adjustments for comprehensive validation approach
3. **Set Up Project Tracking** - GitHub Projects, Linear, or similar with validation checkpoint tracking
4. **Establish Risk Monitoring** - Daily build status, cost tracking, and user feedback systems

### Phase 1A Preparation (Week 1)

5. **Create Feature Branches** for each phase with validation requirements
6. **Set Up Parallel Testing Environment** - Convex + new backend stack configuration
7. **Begin Phase 1A: Foundation & Rebranding** (Weeks 1-3) with comprehensive testing
8. **Establish Weekly Checkpoint Reviews** - Validation gates before phase progression

### User Recruitment & Beta Setup (Week 2-3)

9. **Recruit Beta Testers** - 5 theological experts, 3 content creators, 3 engineering teams
10. **Set Up User Testing Infrastructure** - Feedback collection, analytics, and monitoring systems
11. **Design User Testing Protocols** - Structured scenarios for each agent team template
12. **Prepare Attribution Compliance Systems** - Automated monitoring for Apache 2.0 requirements

### Validation Framework (Week 3)

13. **Implement Risk Trigger Monitoring** - Automated alerts for timeline, cost, and quality thresholds
14. **Set Up Cost Tracking & Budget Alerts** - GPU usage monitoring with 80% budget alert system
15. **Create User Satisfaction Measurement** - Weekly surveys, in-app feedback, and success metrics
16. **Establish Performance Benchmarking** - Automated tests for response times, accuracy, and reliability

### Success Criteria for Progression

17. **Phase Gate Reviews** - Each phase must meet validation checkpoints before proceeding
18. **Weekly Stakeholder Demos** - Validate progress and gather feedback for iteration
19. **Risk Assessment Updates** - Weekly review and adjustment of mitigation strategies
20. **Plan for Extended Timeline** - Be prepared for 20-week development cycle with built-in validation phases

---

## Appendix

### A. File Structure Changes

```diff
- chef/
+ AgentStacks-Chef/
  ├── app/
- ├── chef-agent/          → agentstacks-agent/
- ├── chefshot/            → agentstacks-shot/
  ├── convex/              (deprecated in Phase 2)
+ ├── backend/             (NEW)
+│   ├── memory/
+│   ├── compute/
+│   └── api/
+ ├── templates/           (ENHANCED)
+│   ├── bible-study/
+│   ├── video-production/
+│   └── code-review/
  ├── test-kitchen/
  └── ...
```

### B. Key Dependencies

**New Dependencies:**
- `pg` - PostgreSQL client
- `chromadb` - Vector database
- `apache-age-js` - Graph database client
- `@northflank/sdk` - Cloud GPU provider
- `@runpod/sdk` - Spot GPU provider

**Deprecated Dependencies:**
- `convex` (Phase 2+)
- All `@convex-dev/*` packages (Phase 2+)

### C. Environment Variables

```env
# AgentStacks Backend
POSTGRES_URL=postgresql://localhost:5432/agentstacks
CHROMADB_URL=http://localhost:8000
APACHE_AGE_URL=postgresql://localhost:5432/agentstacks?options=-c search_path=ag_catalog,public
MEMVID_API_KEY=your_memvid_key

# Cloud Compute
NORTHFLANK_API_KEY=your_northflank_key
RUNPOD_API_KEY=your_runpod_key
AUTO_SHUTDOWN_MINUTES=15

# Model Providers (existing)
ANTHROPIC_API_KEY=your_key
OPENAI_API_KEY=your_key
GOOGLE_API_KEY=your_key

# Feature Flags
USE_LEGACY_CONVEX_BACKEND=false
ENABLE_CLOUD_COMPUTE=true
ENABLE_WHITE_LABEL=true
```

---

**End of Blueprint**

*This is a living document. Update as implementation progresses.*