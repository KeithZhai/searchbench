# Drift: 2026-12-07_f17f5c0 -> 2026-12-15_4227642

| vendor | tasks | n | support@5 change | flagged | yes <-> no flips |
|---|---|---|---|---|---|
| exa | other | 48 | +0.01 [+0.00, +0.03] | no | - |
| exa | fresh | 12 | +0.00 [+0.00, +0.00] | no | - |
| firecrawl | other | 48 | -0.29 [-0.42, -0.17] | yes | web_v1_002 (yes -> no), web_v1_049 (yes -> no), web_v1_050 (yes -> no), web_v1_051 (yes -> no), web_v1_052 (yes -> no), web_v1_053 (yes -> no), web_v1_054 (yes -> no), web_v1_055 (yes -> no), web_v1_056 (yes -> no), web_v1_057 (yes -> no), web_v1_058 (yes -> no), web_v1_059 (yes -> no) |
| firecrawl | fresh | 12 | -0.08 [-0.25, +0.00] | no | web_v1_033 (yes -> no) |
| tavily | other | 48 | +0.01 [-0.04, +0.07] | no | web_v1_058 (no -> yes) |
| tavily | fresh | 12 | +0.00 [+0.00, +0.00] | no | - |

A vendor is flagged when the 95% paired bootstrap CI of the change excludes 0. `fresh` tasks are reported separately: drift there may be the world changing (new releases, edited pages), not the vendor.

