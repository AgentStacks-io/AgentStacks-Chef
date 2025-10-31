# Phase 1: AgentStacks Rebranding - Immediate Action Plan

**Status:** Ready to Execute  
**Estimated Time:** 2-3 days  
**Risk Level:** Low (visual changes only)

---

## Overview

This phase focuses on rebranding all user-facing elements from Chef to AgentStacks while maintaining proper attribution. We'll replace logos, update text, rename packages, and ensure the app builds successfully.

---

## Pre-Flight Checklist

- [ ] Fork is cloned locally
- [ ] `pnpm i` completes successfully
- [ ] `pnpm dev` runs without errors
- [ ] Git branch created: `git checkout -b rebrand/phase1`
- [ ] Backup created (just in case)

---

## Step 1: Replace Visual Assets (30 minutes)

### 1.1 Copy AgentStacks Icons to Public Directory

```bash
# From project root
cp agentstacks/icons/agentstacks_clt.svg public/agentstacks.svg
cp agentstacks/icons/letterpress-dark.svg public/github-header-dark.svg
cp agentstacks/icons/letterpress-light.svg public/github-header-light.svg
cp agentstacks/icons/agentstacks_mac-thin.svg public/favicon.svg
cp agentstacks/icons/agentstacks-main_1024_no-bg.png public/apple-touch-icon.png
```

### 1.2 Remove Old Chef Logo

```bash
# Keep as backup initially, remove later
mv public/chef.svg public/_chef.svg.backup
```

### 1.3 Create Favicon (if needed)

```bash
# Use ImageMagick or online tool to convert SVG to ICO
# For now, we can use the SVG as-is in most browsers
```

### 1.4 Verification

- [ ] Open `public/` directory
- [ ] Confirm all new files are present
- [ ] Check file sizes (should be < 500KB each)

---

## Step 2: Update Package Metadata (45 minutes)

### 2.1 Root package.json

**File:** `package.json`

**Changes:**
```json
{
  "name": "agentstacks",
  "description": "Multi-agent orchestration platform built on Chef",
  "dependencies": {
    "agentstacks-agent": "workspace:*",
    "agentstacks-shot": "workspace:*"
  }
}
```

### 2.2 Workspace Configuration

**File:** `pnpm-workspace.yaml`

```yaml
packages:
  - 'agentstacks-shot'  # was: chefshot
  - 'test-kitchen'
  - 'agentstacks-agent' # was: chef-agent
```

### 2.3 Chef Agent Package

**File:** `chef-agent/package.json`

```json
{
  "name": "agentstacks-agent",
  "version": "1.0.0",
  "description": "AgentStacks orchestration engine (fork of Chef)",
  "type": "module"
}
```

### 2.4 ChefShot Package

**File:** `chefshot/package.json`

```json
{
  "name": "agentstacks-shot",
  "version": "1.0.0",
  "description": "Run prompts through AgentStacks via browser automation",
  "bin": {
    "agentstacks-shot": "./chefshot.js"
  }
}
```

### 2.5 Rebuild Dependencies

```bash
# Remove old node_modules and lockfile
rm -rf node_modules
rm pnpm-lock.yaml

# Reinstall with new package names
pnpm i
```

### 2.6 Verification

```bash
# Check workspace packages are linked correctly
pnpm list --depth=0

# Should show:
# agentstacks-agent
# agentstacks-shot
```

---

## Step 3: Update Import Statements (1-2 hours)

### 3.1 Find All Imports

```bash
# Find all imports of old package names
rg "from ['\"]chef-agent" --type ts --type tsx --type js --type jsx
rg "from ['\"]chefshot" --type ts --type tsx --type js --type jsx
rg "import.*chef-agent" --type ts --type tsx
rg "import.*chefshot" --type ts --type tsx
```

### 3.2 Search and Replace

**Option A: Using VS Code/Cursor**
- Find: `from "chef-agent`
- Replace: `from "agentstacks-agent`
- Replace All in Workspace

- Find: `from "chefshot`
- Replace: `from "agentstacks-shot`
- Replace All in Workspace

**Option B: Using sed (Mac/Linux)**

```bash
# Update chef-agent imports
find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" \) \
  -not -path "*/node_modules/*" \
  -exec sed -i '' 's/from "chef-agent/from "agentstacks-agent/g' {} +

# Update chefshot imports
find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" \) \
  -not -path "*/node_modules/*" \
  -exec sed -i '' 's/from "chefshot/from "agentstacks-shot/g' {} +
```

### 3.3 Common Files to Check

- `app/routes/**/*.tsx`
- `app/components/**/*.tsx`
- `app/lib/**/*.ts`
- `test-kitchen/**/*.ts`
- `convex/**/*.ts`

### 3.4 Verification

```bash
# Should return no results
rg "from ['\"]chef-agent" --type ts --type tsx
rg "from ['\"]chefshot" --type ts --type tsx

# Test build
pnpm run typecheck
```

---

## Step 4: Update User-Facing Text (2-3 hours)

### 4.1 README.md

**File:** `README.md`

**Key Changes:**

1. **Header Image:** Already updated to use `github-header-dark.svg` / `github-header-light.svg`

2. **Attribution Section (ADD AFTER HEADER):**

```markdown
---

**AgentStacks** is a fork of the open-source project [Chef](https://github.com/get-convex/chef) by Convex.

We're grateful to the Convex team for creating such a powerful foundation for multi-agent orchestration. 
AgentStacks extends Chef with specialized agent teams, custom backend integrations, and cloud compute orchestration.

[![Powered by Chef](https://img.shields.io/badge/Powered%20by-Chef-blue)](https://github.com/get-convex/chef)

---
```

3. **Search/Replace:**
   - "Chef" → "AgentStacks" (user-facing text only)
   - "chef.dev" → "agentstacks.io"
   - "github.com/get-convex/chef" → "github.com/agentstacks-io/agentstacks-chef"

4. **Installation Commands:**

```markdown
git clone https://github.com/agentstacks-io/agentstacks-chef.git
cd agentstacks-chef
```

### 4.2 App Routes (Homepage, About, etc.)

**File:** `app/routes/_index.tsx`

Search for:
```typescript
title: "Chef - AI App Builder"
description: "Chef builds full-stack apps"
```

Replace with:
```typescript
title: "AgentStacks - Multi-Agent Orchestration"
description: "AgentStacks builds full-stack apps with specialized agent teams"
```

### 4.3 Template Files

**File:** `template/src/App.tsx` (and similar)

Replace any hardcoded "Chef" references with "AgentStacks"

### 4.4 Documentation Files

- `CONTRIBUTING.md` - Update references
- `DEVELOPMENT.md` - Update setup instructions
- Any other `.md` files in root

### 4.5 Automated Search/Replace

**CAUTION:** Only replace in specific contexts to avoid breaking code.

```bash
# Safe replacements (user-facing text)
# Manual review recommended after each

# Update README
sed -i '' 's/Chef is the only/AgentStacks is the only/g' README.md
sed -i '' 's/Visit Chef/Visit AgentStacks/g' README.md

# Update meta tags in routes
find app/routes -name "*.tsx" -exec sed -i '' 's/title: "Chef/title: "AgentStacks/g' {} +
```

---

## Step 5: Create Attribution Files (30 minutes)

### 5.1 Create ATTRIBUTION.md

**File:** `ATTRIBUTION.md`

```markdown
# Attribution

AgentStacks is a fork of **Chef** by Convex.

## Original Project

- **Name:** Chef
- **Repository:** https://github.com/get-convex/chef
- **License:** Apache-2.0
- **Copyright:** Convex, Inc.

## Changes Made in This Fork

1. Rebranded user interface from Chef to AgentStacks
2. Added custom backend integration (PostgreSQL, ChromaDB, Apache AGE)
3. Implemented cloud compute orchestration (Northflank, RunPod)
4. Created specialized agent team templates
5. Added white-label branding capabilities

## Original Contributors

We are grateful to all contributors to the original Chef project.
See the [original contributor list](https://github.com/get-convex/chef/graphs/contributors).

## License

This project maintains the Apache-2.0 license of the original Chef project.
All modifications are also licensed under Apache-2.0.

Copyright 2025 Vessels Publishing LLC
```

### 5.2 Update LICENSE

**File:** `LICENSE`

Add to top:

```
This is a fork of Chef (https://github.com/get-convex/chef)
Original Copyright: Convex, Inc.
Fork Copyright: Vessels Publishing LLC 2025

Both original and fork are licensed under Apache-2.0.
```

(Keep existing Apache-2.0 license text)

### 5.3 Create NOTICE File

**File:** `NOTICE`

```
AgentStacks
Copyright 2025 Vessels Publishing LLC

This product includes software developed by Convex, Inc. (Chef)
https://github.com/get-convex/chef

Licensed under the Apache License, Version 2.0
```

---

## Step 6: Update Configuration Files (30 minutes)

### 6.1 TypeScript Config

**File:** `tsconfig.json`

Update `exclude` if it references old directory names:

```json
{
  "exclude": [
    "node_modules",
    "agentstacks-agent",
    "agentstacks-shot"
  ]
}
```

### 6.2 ESLint Config

**File:** `eslint.config.mjs`

Check for any hardcoded paths to `chef-agent` or `chefshot`

### 6.3 Vite Config

**File:** `vite.config.ts`

Verify no hardcoded references to old package names

---

## Step 7: Test Everything (1 hour)

### 7.1 Clean Build

```bash
# Clean everything
rm -rf node_modules
rm -rf .cache
rm -rf build
rm pnpm-lock.yaml

# Fresh install
pnpm i
```

### 7.2 Type Check

```bash
pnpm run typecheck
# Should complete with no errors
```

### 7.3 Build

```bash
pnpm run build
# Should complete successfully
```

### 7.4 Development Server

```bash
pnpm run dev
# Should start on http://127.0.0.1:5173 (or similar)
```

**Manual Testing Checklist:**
- [ ] Homepage loads
- [ ] AgentStacks logo appears (not Chef logo)
- [ ] No console errors
- [ ] Navigation works
- [ ] Settings page loads

### 7.5 Lint

```bash
pnpm run lint
# Fix any issues found
```

---

## Step 8: Commit & Document (30 minutes)

### 8.1 Git Status

```bash
git status
# Review all changed files
```

### 8.2 Stage Changes

```bash
# Stage in logical groups

# Visual assets
git add public/
git add agentstacks/

# Package configs
git add package.json pnpm-workspace.yaml
git add chef-agent/package.json chefshot/package.json

# Attribution
git add ATTRIBUTION.md NOTICE LICENSE README.md

# Code changes
git add app/ convex/ test-kitchen/
```

### 8.3 Commit

```bash
git commit -m "Phase 1: Rebrand Chef to AgentStacks

- Replace all logos and visual assets
- Update package names (agentstacks-agent, agentstacks-shot)
- Update import statements throughout codebase
- Add proper attribution to Chef/Convex
- Update README and documentation
- Maintain Apache-2.0 license

All tests passing. No functional changes.

Ref: AGENTSTACKS_BLUEPRINT.md Phase 1"
```

### 8.4 Update Progress Tracker

**File:** `GEMINI.md` (or create `PROGRESS.md`)

```markdown
## Phase 1: Rebranding ✅ COMPLETE

**Completed:** 2025-01-XX

### What Was Done
- ✅ Replaced all Chef logos with AgentStacks branding
- ✅ Renamed packages: chef-agent → agentstacks-agent
- ✅ Renamed packages: chefshot → agentstacks-shot
- ✅ Updated all import statements
- ✅ Added attribution to Chef/Convex in README, ATTRIBUTION.md
- ✅ Created NOTICE file
- ✅ Updated LICENSE with fork copyright
- ✅ Verified build passes
- ✅ Verified dev server runs

### Metrics
- Files changed: ~150
- Import statements updated: ~200
- Build time: ~45s
- No broken functionality

### Next Steps
- Begin Phase 2: Backend Migration Planning
```

---

## Troubleshooting

### Issue: "Cannot find module 'chef-agent'"

**Solution:**
```bash
# Rebuild node_modules
rm -rf node_modules
pnpm i

# Check workspace links
pnpm list agentstacks-agent
```

### Issue: Build fails with type errors

**Solution:**
```bash
# Check all import statements are updated
rg "chef-agent" --type ts
rg "chefshot" --type ts

# Rebuild
pnpm run build
```

### Issue: Images not showing

**Solution:**
```bash
# Verify files exist
ls -la public/agentstacks.svg
ls -la public/github-header-*.svg

# Check file permissions
chmod 644 public/*.svg
```

### Issue: Dev server won't start

**Solution:**
```bash
# Check for port conflicts
lsof -i :5173

# Clear cache
rm -rf .cache node_modules/.cache

# Try again
pnpm run dev
```

---

## Success Criteria

Phase 1 is complete when:

- [ ] ✅ All Chef logos replaced with AgentStacks branding
- [ ] ✅ Package names updated (agentstacks-agent, agentstacks-shot)
- [ ] ✅ All imports using new package names
- [ ] ✅ `pnpm run typecheck` passes
- [ ] ✅ `pnpm run build` succeeds
- [ ] ✅ `pnpm run dev` runs without errors
- [ ] ✅ Attribution to Chef visible in README
- [ ] ✅ ATTRIBUTION.md and NOTICE created
- [ ] ✅ Changes committed to `rebrand/phase1` branch
- [ ] ✅ No references to "Chef" in user-facing UI (except attribution)

---

## Estimated Timeline

| Task | Time | Complexity |
|------|------|------------|
| Replace visual assets | 30m | Low |
| Update package metadata | 45m | Medium |
| Update import statements | 1-2h | Medium |
| Update user-facing text | 2-3h | Medium |
| Create attribution files | 30m | Low |
| Update config files | 30m | Low |
| Test everything | 1h | Low |
| Commit & document | 30m | Low |
| **TOTAL** | **6-9h** | **Medium** |

**Recommendation:** Spread over 2-3 days with testing breaks.

---

## What NOT to Change (Yet)

**DO NOT change these in Phase 1:**

- ❌ `convex/` directory structure (Phase 2)
- ❌ Convex backend dependencies (Phase 2)
- ❌ Environment variable names starting with `CONVEX_` (Phase 2)
- ❌ Database schema or queries (Phase 2)
- ❌ Authentication system (Phase 2)
- ❌ Core agent logic (Phase 3+)

These will be addressed in later phases.

---

## Post-Phase 1 Checklist

After completing Phase 1:

1. **Smoke Test:**
   - Create a new project in AgentStacks UI
   - Run a simple prompt
   - Verify it generates code
   - Check all branding is AgentStacks (not Chef)

2. **Documentation Review:**
   - Read through README as a new user
   - Verify installation instructions work
   - Check all links are valid

3. **Share for Feedback:**
   - Deploy to staging environment (if available)
   - Share with trusted users
   - Gather feedback on branding

4. **Plan Phase 2:**
   - Review `AGENTSTACKS_BLUEPRINT.md` Phase 2
   - Set up database infrastructure (PostgreSQL, ChromaDB, AGE)
   - Begin architecture planning for backend migration

---

## Quick Commands Reference

```bash
# Fresh install after package rename
rm -rf node_modules pnpm-lock.yaml && pnpm i

# Find old references
rg "chef-agent" --type ts
rg "chefshot" --type tsx

# Test suite
pnpm run typecheck  # Type checking
pnpm run build      # Production build
pnpm run dev        # Dev server
pnpm run lint       # Linting

# Git workflow
git checkout -b rebrand/phase1
git add <files>
git commit -m "message"
git push origin rebrand/phase1
```

---

**Ready to Begin?** Start with Step 1 and work sequentially. Take breaks between steps to verify changes.

Good luck! 🚀