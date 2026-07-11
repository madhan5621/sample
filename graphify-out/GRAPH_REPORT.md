# Graph Report - .  (2026-07-11)

## Corpus Check
- Corpus is ~26,874 words - fits in a single context window. You may not need a graph.

## Summary
- 65 nodes · 68 edges · 9 communities (7 shown, 2 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 7 edges (avg confidence: 0.91)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Package Dependencies|Package Dependencies]]
- [[_COMMUNITY_Auth API Endpoints|Auth API Endpoints]]
- [[_COMMUNITY_Authentication Flow|Authentication Flow]]
- [[_COMMUNITY_Express Server|Express Server]]
- [[_COMMUNITY_Deployment Architecture|Deployment Architecture]]
- [[_COMMUNITY_History API|History API]]
- [[_COMMUNITY_Entry UI Animation|Entry UI Animation]]
- [[_COMMUNITY_Dev Dependencies|Dev Dependencies]]
- [[_COMMUNITY_Vercel Config|Vercel Config]]

## God Nodes (most connected - your core abstractions)
1. `Authentication Flow` - 5 edges
2. `Login Page` - 5 edges
3. `Life Trajectory Simulator` - 5 edges
4. `Supabase Backend` - 4 edges
5. `scripts` - 3 edges
6. `Entry Sequence Animation` - 3 edges
7. `Auth-Aware Redirect Logic` - 3 edges
8. `LocalStorage Session Management` - 3 edges
9. `NEXUS Application` - 2 edges
10. `Deployment Architecture` - 2 edges

## Surprising Connections (you probably didn't know these)
- `Life Trajectory Simulator` --conceptually_related_to--> `Auth Guard Pattern`  [INFERRED]
  public/nexus-mobile-fixed.html → README.md
- `Login Page` --conceptually_related_to--> `Authentication Flow`  [INFERRED]
  public/login.html → README.md
- `LocalStorage Session Management` --shares_data_with--> `JWT Security`  [INFERRED]
  public/login.html → README.md
- `Life Trajectory Simulator` --references--> `Simulation History Feature`  [EXTRACTED]
  public/nexus-mobile-fixed.html → README.md
- `Glassmorphism UI Design` --semantically_similar_to--> `Background Particle System`  [INFERRED] [semantically similar]
  public/login.html → public/effect.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Authentication Pipeline** — public_effect_auth_aware_redirect, public_login_login_page, public_login_localstorage_session, nexus_readme_auth_guard, nexus_readme_jwt_security [INFERRED 0.85]
- **Page Navigation Flow** — public_index_redirect_shim, public_effect_entry_sequence, public_login_login_page, public_nexus_mobile_fixed_simulator [EXTRACTED 1.00]
- **Cyberpunk UI Design System** — public_effect_particle_system, public_effect_progress_ring, public_login_glassmorphism_design, public_nexus_mobile_fixed_threejs_visualization [INFERRED 0.75]

## Communities (9 total, 2 thin omitted)

### Community 0 - "Package Dependencies"
Cohesion: 0.17
Nodes (11): dependencies, bcryptjs, jsonwebtoken, @supabase/supabase-js, description, main, name, scripts (+3 more)

### Community 1 - "Auth API Endpoints"
Cohesion: 0.18
Nodes (6): bcrypt, jwt, supabase, bcrypt, supabase, { createClient }

### Community 2 - "Authentication Flow"
Cohesion: 0.25
Nodes (11): Authentication Flow, Auth Guard Pattern, Bcrypt Password Hashing, JWT Security, Simulation History Feature, Auth-Aware Redirect Logic, LocalStorage Session Management, Login Page (+3 more)

### Community 3 - "Express Server"
Cohesion: 0.25
Nodes (7): app, cors, express, historyHandler, loginHandler, path, registerHandler

### Community 4 - "Deployment Architecture"
Cohesion: 0.40
Nodes (6): Deployment Architecture, NEXUS Application, Row Level Security Policy, Service Role Key Pattern, Supabase Backend, Vercel Deployment

### Community 6 - "Entry UI Animation"
Cohesion: 0.40
Nodes (5): Entry Sequence Animation, Background Particle System, Progress Ring Loading UI, Index Redirect Shim, Glassmorphism UI Design

### Community 7 - "Dev Dependencies"
Cohesion: 0.50
Nodes (4): devDependencies, cors, dotenv, express

## Knowledge Gaps
- **34 isolated node(s):** `{ createClient }`, `jwt`, `supabase`, `bcrypt`, `jwt` (+29 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Supabase Backend` connect `Deployment Architecture` to `Authentication Flow`?**
  _High betweenness centrality (0.022) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Authentication Flow` (e.g. with `Auth Guard Pattern` and `Login Page`) actually correct?**
  _`Authentication Flow` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `{ createClient }`, `jwt`, `supabase` to the rest of the system?**
  _35 weakly-connected nodes found - possible documentation gaps or missing edges._