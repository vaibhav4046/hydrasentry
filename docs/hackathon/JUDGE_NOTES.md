# Judge notes (HydraDB Build Blitz, June 2026)

Archived from the README. Some statements are as of the hackathon; for example the native stdio MCP server has since shipped (see the main README).


- **One call proves it:** `POST https://backend-three-puce-75.vercel.app/runs/judge-demo` returns the full canonical artifact. The `memory_poisoning_refund` scenario scores **87 / HIGH / confidence 0.92** deterministically, with no keys and no network.
- **Determinism is intentional, not a mock.** The risk engine, demo answers, derived graph, schedule dates, and OTA seed dates are fixed so the run reproduces offline every time. Real LLM/HydraDB paths are strictly opt-in and never required for the demo.
- **REAL vs DERIVED is labelled honestly.** The graph reads **REAL HYDRADB QUERY_PATHS** only when a real HydraDB key parses live `query_paths`; the hosted backend runs demo mode, so it is correctly labelled **DERIVED SCENARIO GRAPH FALLBACK**. Derived/local graphs are never presented as real HydraDB output (enforced in `graph_extractor.py` and `report.py`).
- **Known honest hedges:** the MCP gateway is HTTP (MCP-inspired), **not** native stdio; scheduling is **simulated**; no model is fine-tuned; the SkillMake live pull is an opt-in best-effort fetch of a public install URL with an offline cached fallback. See [Limitations](../../README.md#limitations-honest).
- **Owned tenants only.** All scenarios run against `hydrasentry-owned-test`; bug-bounty mode is off by default.

