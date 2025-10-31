# White-Label & User Branding Strategy

**Version:** 1.0  
**Date:** January 2025  
**Owner:** AgentStacks Product Team  
**License:** Apache-2.0

---

## Vision Statement

> "Every user should feel ownership over their AgentStacks environment, just like Zed makes you feel it's *your* IDE with your GitHub avatar in the corner. We want that same psychological shift—from 'I'm using someone else's tool' to 'This is MY platform.'"

AgentStacks will offer **progressive personalization**—starting with simple avatar/logo customization in the free tier, scaling up to full white-label deployment for enterprise customers.

---

## The Zed Inspiration

### What Zed Does Right

1. **Personal Avatar in UI:** Your GitHub avatar appears in the top-right corner
2. **Minimal Product Branding:** Zed doesn't plaster their logo everywhere
3. **Feels Like Your Space:** The moment you log in, it feels personalized
4. **Subtle Nudge to Ownership:** You start thinking "my workspace" not "Zed's app"

### What We'll Adopt

```
┌─────────────────────────────────────────────┐
│  [User Logo]        AgentStacks    [Avatar] │  ← Your branding visible
├─────────────────────────────────────────────┤
│                                             │
│  Your Projects                              │
│  Your Agent Teams                           │
│  Your Cloud Compute                         │
│                                             │
└─────────────────────────────────────────────┘
│ Powered by AgentStacks | Fork of Chef      │  ← Attribution footer
└─────────────────────────────────────────────┘
```

**Key Principle:** The more a user customizes their environment, the more invested they become in the platform.

---

## Personalization Tiers

### Tier 1: Personal (FREE)

**What's Customizable:**
- User avatar (from GitHub/Google OAuth)
- Display name
- Accent color (from predefined palette)
- Project naming

**Where It Appears:**
- Top-right corner (avatar)
- Project cards (your projects, your color)
- Sidebar (your name)

**Attribution Required:**
- Footer: "Powered by AgentStacks"
- About page: Full attribution

**Use Case:** Individual developers who want their workspace to feel personal.

---

### Tier 2: Pro ($20/month)

**Everything in Personal, PLUS:**
- Custom workspace logo (SVG/PNG upload)
- Full color customization (primary, accent, background)
- Custom domain (workspace.agentstacks.io → custom.com)
- Branded export (agent outputs include your logo)

**Where It Appears:**
- Your logo in top-left (alongside AgentStacks wordmark)
- Your colors throughout UI
- Your domain in URLs
- Your logo watermark on exported files

**Attribution Required:**
- Reduced footer: Small "Powered by AgentStacks" badge
- About page: Attribution maintained

**Use Case:** Freelancers, consultants, small agencies presenting work to clients.

---

### Tier 3: Enterprise (Custom Pricing)

**Everything in Pro, PLUS:**
- Full white-label (remove all AgentStacks branding)
- Custom fonts
- Custom email templates
- Branded agent responses
- Custom onboarding flow
- Multi-tenant support (your customers get sub-brands)

**Where It Appears:**
- Everywhere—full control over all UI elements
- Your branding on all user-facing surfaces
- Your company in all communications

**Attribution Required:**
- Footer only: Tiny "Powered by AgentStacks" (opt-out available)
- Legal docs: Attribution in terms of service
- Source code comments: Credit maintained

**Use Case:** Enterprises, SaaS companies building on AgentStacks, white-label resellers.

---

### Tier 4: Sacred Carve-Out (FREE for 501(c)(3))

**Everything in Pro tier, FREE for:**
- Churches
- Nonprofits
- Ministries
- Educational institutions

**Special Features:**
- Ministry-specific templates
- Biblical agent teams included
- Priority support for outreach work

**Attribution Required:**
- Standard Pro tier attribution
- Option to add "Supporting [Your Ministry]" to footer

**Use Case:** Your sacred mission—equipping ministries with AI tools.

---

## Technical Architecture

### 1. Brand Asset Storage

```typescript
// backend/branding/BrandAsset.ts

interface BrandAsset {
  id: string;
  userId: string;
  tier: 'personal' | 'pro' | 'enterprise' | 'sacred';
  assets: {
    logo: {
      url: string;
      svg?: string;  // Preferred format
      png?: string;  // Fallback
      size: number;  // bytes
    };
    avatar: {
      url: string;   // From OAuth or custom upload
    };
    colors: {
      primary: string;    // hex
      accent: string;
      background: string;
      text: string;
    };
    fonts?: {
      heading: string;  // Google Fonts or custom
      body: string;
    };
  };
  customDomain?: string;
  createdAt: Date;
  updatedAt: Date;
}
```

### 2. Database Schema

```sql
-- PostgreSQL schema for branding

CREATE TABLE user_branding (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  tier VARCHAR(20) NOT NULL,
  
  -- Assets stored as JSONB for flexibility
  logo_url TEXT,
  logo_svg TEXT,  -- Inline SVG for performance
  avatar_url TEXT,
  
  -- Colors
  color_primary VARCHAR(7) DEFAULT '#3B82F6',  -- Tailwind blue-500
  color_accent VARCHAR(7) DEFAULT '#8B5CF6',   -- Tailwind purple-500
  color_background VARCHAR(7) DEFAULT '#FFFFFF',
  color_text VARCHAR(7) DEFAULT '#1F2937',     -- Tailwind gray-800
  
  -- Typography (Enterprise only)
  font_heading TEXT,
  font_body TEXT,
  
  -- Custom domain (Pro+)
  custom_domain TEXT UNIQUE,
  domain_verified BOOLEAN DEFAULT FALSE,
  
  -- Metadata
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  
  CONSTRAINT valid_tier CHECK (tier IN ('personal', 'pro', 'enterprise', 'sacred'))
);

-- Index for fast lookups
CREATE INDEX idx_user_branding_user_id ON user_branding(user_id);
CREATE INDEX idx_user_branding_custom_domain ON user_branding(custom_domain);
```

### 3. React Context Provider

```typescript
// app/lib/branding/BrandingContext.tsx

import { createContext, useContext, useEffect, useState } from 'react';

interface Branding {
  tier: 'personal' | 'pro' | 'enterprise' | 'sacred';
  logo?: string;
  avatar?: string;
  colors: {
    primary: string;
    accent: string;
    background: string;
    text: string;
  };
  fonts?: {
    heading: string;
    body: string;
  };
  customDomain?: string;
}

const BrandingContext = createContext<{
  branding: Branding;
  updateBranding: (updates: Partial<Branding>) => Promise<void>;
  resetToDefault: () => void;
} | null>(null);

export function BrandingProvider({ children }: { children: React.ReactNode }) {
  const [branding, setBranding] = useState<Branding>(DEFAULT_BRANDING);
  const { user } = useAuth();

  useEffect(() => {
    if (user) {
      loadUserBranding(user.id).then(setBranding);
    }
  }, [user]);

  const updateBranding = async (updates: Partial<Branding>) => {
    const updated = { ...branding, ...updates };
    await saveBranding(user.id, updated);
    setBranding(updated);
  };

  return (
    <BrandingContext.Provider value={{ branding, updateBranding, resetToDefault }}>
      <style>{generateCustomCSS(branding)}</style>
      {children}
    </BrandingContext.Provider>
  );
}

function generateCustomCSS(branding: Branding): string {
  return `
    :root {
      --brand-primary: ${branding.colors.primary};
      --brand-accent: ${branding.colors.accent};
      --brand-bg: ${branding.colors.background};
      --brand-text: ${branding.colors.text};
      ${branding.fonts ? `
        --brand-font-heading: ${branding.fonts.heading};
        --brand-font-body: ${branding.fonts.body};
      ` : ''}
    }
    
    .brand-logo {
      background-image: url('${branding.logo || '/agentstacks.svg'}');
    }
  `;
}
```

### 4. UI Component: Brand Customizer

```typescript
// app/routes/settings.branding.tsx

export default function BrandingSettings() {
  const { branding, updateBranding } = useBranding();
  const { subscription } = useSubscription();
  const [logoPreview, setLogoPreview] = useState<string | null>(null);

  const handleLogoUpload = async (file: File) => {
    // Validate file
    if (!['image/svg+xml', 'image/png'].includes(file.type)) {
      toast.error('Please upload SVG or PNG only');
      return;
    }
    if (file.size > 500_000) {  // 500KB limit
      toast.error('File too large. Max 500KB');
      return;
    }

    // Upload to storage
    const url = await uploadBrandAsset(file);
    await updateBranding({ logo: url });
    setLogoPreview(url);
    toast.success('Logo updated!');
  };

  // Check tier permissions
  const canCustomizeLogo = ['pro', 'enterprise', 'sacred'].includes(subscription.tier);
  const canCustomizeFonts = subscription.tier === 'enterprise';

  return (
    <div className="space-y-8">
      <h1>Brand Your Workspace</h1>

      {/* Logo Upload */}
      <section>
        <h2>Workspace Logo</h2>
        {!canCustomizeLogo && (
          <UpgradePrompt 
            feature="Custom Logo" 
            requiredTier="Pro"
            benefits={[
              'Upload your logo (SVG/PNG)',
              'Appears in all agent outputs',
              'Professional client presentations'
            ]}
          />
        )}
        {canCustomizeLogo && (
          <div className="flex items-center gap-4">
            <div className="w-32 h-32 border rounded-lg flex items-center justify-center">
              {logoPreview || branding.logo ? (
                <img src={logoPreview || branding.logo} alt="Logo" />
              ) : (
                <p className="text-gray-400">No logo uploaded</p>
              )}
            </div>
            <div>
              <FileUpload
                accept="image/svg+xml,image/png"
                onUpload={handleLogoUpload}
                label="Upload Logo"
              />
              <p className="text-sm text-gray-500 mt-2">
                SVG recommended. Max 500KB.
              </p>
            </div>
          </div>
        )}
      </section>

      {/* Color Customization */}
      <section>
        <h2>Brand Colors</h2>
        <div className="grid grid-cols-2 gap-4">
          <ColorPicker
            label="Primary Color"
            value={branding.colors.primary}
            onChange={(color) => updateBranding({ 
              colors: { ...branding.colors, primary: color }
            })}
          />
          <ColorPicker
            label="Accent Color"
            value={branding.colors.accent}
            onChange={(color) => updateBranding({ 
              colors: { ...branding.colors, accent: color }
            })}
          />
        </div>
      </section>

      {/* Font Customization (Enterprise) */}
      {canCustomizeFonts && (
        <section>
          <h2>Custom Fonts</h2>
          <FontSelector
            label="Heading Font"
            value={branding.fonts?.heading}
            onChange={(font) => updateBranding({
              fonts: { ...branding.fonts, heading: font }
            })}
          />
        </section>
      )}

      {/* Preview */}
      <section>
        <h2>Preview</h2>
        <BrandPreview branding={branding} />
      </section>
    </div>
  );
}
```

---

## User Experience Flow

### Onboarding: First-Time User

```
1. Sign Up with GitHub/Google
   ↓
2. Welcome Screen
   "Let's make this yours!"
   [Shows their avatar from OAuth]
   ↓
3. Quick Customization (Optional)
   "Choose your accent color"
   [Color palette with 8 options]
   ↓
4. Dashboard
   [Avatar appears in top-right]
   [Accent color applied to highlights]
   "Welcome to YOUR AgentStacks workspace, [Name]!"
```

**Key Insight:** Immediate personalization creates psychological ownership.

---

### Upgrading to Pro: Unlocking Full Branding

```
1. User clicks "Upgrade to Pro"
   ↓
2. Feature Comparison
   ✅ Custom logo
   ✅ Full color control
   ✅ Branded exports
   ✅ Custom domain
   ↓
3. Payment Flow
   ↓
4. Branding Setup Wizard
   "Let's set up your brand"
   - Upload logo
   - Choose colors
   - Preview how clients see your work
   ↓
5. Celebration
   "Your workspace is now fully branded!"
   [Confetti animation]
   [Preview of branded agent output]
```

---

## Attribution Rules by Tier

### Personal (Free)

**Required:**
```html
<footer>
  <p>Powered by <a href="https://agentstacks.io">AgentStacks</a></p>
  <p>AgentStacks is a fork of <a href="https://github.com/get-convex/chef">Chef</a></p>
</footer>
```

**Cannot Be Removed:** Attempting to remove triggers downgrade warning.

---

### Pro

**Required:**
```html
<footer>
  <div class="flex items-center gap-2 text-sm text-gray-500">
    <span>© 2025 {userBranding.companyName}</span>
    <span>•</span>
    <a href="https://agentstacks.io" class="text-gray-400">
      Powered by AgentStacks
    </a>
  </div>
</footer>
```

**Badge Style (Alternative):**
```html
<img src="/badges/powered-by-agentstacks.svg" alt="Powered by AgentStacks" />
```

---

### Enterprise

**Required (Minimal):**
```html
<!-- Footer badge (can be small, bottom-right) -->
<div class="fixed bottom-2 right-2 opacity-50 hover:opacity-100">
  <a href="https://agentstacks.io">
    <img src="/badges/agentstacks-minimal.svg" width="80" />
  </a>
</div>
```

**Opt-Out Available:** Contact sales to remove entirely (custom contract).

---

## Multi-Tenant Architecture (Enterprise Feature)

### Use Case

**Example:** A digital agency uses AgentStacks to build AI tools for their clients.

- **Agency:** "Hunter's Digital Agency"
- **Client 1:** "Joe's Coffee Shop"
- **Client 2:** "Sarah's Bookstore"

**Structure:**
```
AgentStacks Platform
└── Hunter's Digital Agency (Tenant)
    ├── Agency Dashboard (Hunter's branding)
    ├── Client 1 Portal (Joe's Coffee branding)
    └── Client 2 Portal (Sarah's Bookstore branding)
```

### Technical Implementation

```typescript
// Multi-tenant branding hierarchy

interface TenantBranding {
  tenantId: string;
  parentTenantId?: string;  // For sub-tenants
  branding: Branding;
  allowSubTenants: boolean;  // Enterprise feature
}

// Lookup order:
// 1. Check if user has sub-tenant branding
// 2. Fall back to parent tenant branding
// 3. Fall back to AgentStacks default

async function resolveBranding(userId: string): Promise<Branding> {
  const subTenant = await db.query(`
    SELECT * FROM tenant_branding 
    WHERE user_id = $1 AND parent_tenant_id IS NOT NULL
  `, [userId]);

  if (subTenant) return subTenant.branding;

  const parentTenant = await db.query(`
    SELECT * FROM tenant_branding 
    WHERE user_id = $1 AND parent_tenant_id IS NULL
  `, [userId]);

  if (parentTenant) return parentTenant.branding;

  return DEFAULT_BRANDING;
}
```

---

## Business Model Impact

### Revenue Projections

| Tier | Monthly Price | Est. Conversion | Est. Users (Year 1) | Annual Revenue |
|------|---------------|-----------------|---------------------|----------------|
| Personal | $0 | - | 10,000 | $0 |
| Pro | $20 | 5% | 500 | $120,000 |
| Enterprise | $500/seat | 1% | 100 (10 orgs) | $600,000 |
| Sacred | $0 | - | 200 | $0 (mission) |
| **TOTAL** | - | - | **10,800** | **$720,000** |

### Conversion Drivers

**Personal → Pro:**
- "Make this look like your company"
- "Impress clients with branded outputs"
- "Get your custom domain"

**Pro → Enterprise:**
- "Manage clients as sub-tenants"
- "Remove all AgentStacks branding"
- "White-label for resale"

---

## Implementation Roadmap

### Phase 1: Foundation (Week 1-2)
- [ ] Design brand asset database schema
- [ ] Implement BrandingContext provider
- [ ] Create basic color customization UI
- [ ] Avatar integration from OAuth

### Phase 2: Pro Features (Week 3-4)
- [ ] Logo upload system (S3/CloudFlare R2)
- [ ] Full color picker UI
- [ ] Custom domain setup
- [ ] Branded export templates

### Phase 3: Enterprise (Week 5-6)
- [ ] Multi-tenant architecture
- [ ] Font customization
- [ ] White-label mode toggle
- [ ] Custom email templates

### Phase 4: Polish (Week 7-8)
- [ ] Onboarding wizard
- [ ] Brand preview panel
- [ ] Upgrade prompts
- [ ] Analytics (track branding engagement)

---

## Success Metrics

### Engagement Metrics
- **Personalization Rate:** % of users who customize at least one branding element
- **Upgrade Trigger:** How many users upgrade after customizing?
- **Brand Retention:** Do users who brand their workspace have higher retention?

### Target KPIs (6 months)
- 70% of users customize avatar/color
- 15% of free users customize (and see upgrade prompt)
- 40% of Pro users upload custom logo
- 80% of Enterprise customers use white-label

---

## Legal & Licensing Considerations

### Apache-2.0 Compliance

**Required Attribution (Non-Negotiable):**
- Source code must maintain original copyright notices
- NOTICE file must list original authors (Chef/Convex)
- Derivative works must be licensed under Apache-2.0

**User-Facing Attribution (Our Policy):**
- Free/Pro tiers: Visible "Powered by AgentStacks" + "Fork of Chef"
- Enterprise tier: Minimal badge (can be small/bottom-right)
- Enterprise opt-out: Requires custom contract, higher pricing

### Trademark Usage

**Users Can:**
- Use their own trademarks in their branded workspace
- Present work to clients under their brand
- Resell services built on AgentStacks

**Users Cannot:**
- Claim they built AgentStacks
- Use "AgentStacks" trademark without permission
- Remove Apache-2.0 license from source code

---

## Competitive Analysis

### How Others Handle White-Label

| Platform | Free Tier | Paid Tier | White-Label |
|----------|-----------|-----------|-------------|
| **Retool** | "Powered by Retool" | Removable badge | Full white-label ($$$) |
| **Bubble** | Heavy branding | Reduced branding | Full white-label |
| **Vercel** | Footer badge | Optional badge | Not offered |
| **Supabase** | Footer badge | Removable | Not offered |
| **AgentStacks** | Footer + attribution | Small badge | Minimal badge or opt-out |

**Our Advantage:** More generous than competitors, honoring open-source roots while still monetizing premium features.

---

## Open Questions & Decisions Needed

### 1. Sacred Tier Attribution
**Question:** Should nonprofits be required to keep attribution, or can they opt out?
**Recommendation:** Keep attribution (builds community, shows we support them), but make it optional.

### 2. Reseller License
**Question:** Can Enterprise customers resell AgentStacks-powered products?
**Recommendation:** Yes, with revenue share or seat licensing model.

### 3. Open-Source Self-Hosting
**Question:** If someone self-hosts AgentStacks (Apache-2.0 allows it), can they remove branding?
**Recommendation:** Yes (license permits), but cloud-hosted version requires attribution.

---

## Next Steps

1. **Validate with Users:**
   - Survey: "Would you pay for custom branding?"
   - Interview: 5 potential Pro customers
   - Demo: Show mockups to early adopters

2. **Technical Spike:**
   - Proof-of-concept for brand context
   - Logo upload to S3
   - CSS variable injection

3. **Design System:**
   - Create rebranding UI mockups
   - Design "Powered by" badges
   - Preview panel designs

4. **Legal Review:**
   - Confirm Apache-2.0 compliance
   - Draft terms of service for white-label
   - Create reseller agreement template

---

**The Goal:** Make every user feel like AgentStacks is *their* platform, while building sustainable revenue and honoring our open-source roots.

🎨 Let's make branding a first-class feature, not an afterthought.