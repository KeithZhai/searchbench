# Drift: 2026-12-15_4227642 -> 2026-12-21_538e0f4

| vendor | tasks | n | support@5 change | flagged | yes <-> no flips |
|---|---|---|---|---|---|
| exa | other | 48 | -0.02 [-0.06, +0.00] | no | web_v1_016 (yes -> no) |
| exa | fresh | 12 | +0.00 [+0.00, +0.00] | no | - |
| firecrawl | other | 48 | +0.15 [-0.03, +0.31] | no | web_v1_013 (yes -> no), web_v1_015 (yes -> no), web_v1_019 (yes -> no), web_v1_022 (yes -> no), web_v1_024 (yes -> no), web_v1_039 (no -> yes), web_v1_041 (yes -> no), web_v1_044 (no -> yes), web_v1_049 (no -> yes), web_v1_050 (no -> yes), web_v1_051 (no -> yes), web_v1_054 (no -> yes), web_v1_055 (no -> yes), web_v1_056 (no -> yes), web_v1_057 (no -> yes), web_v1_058 (no -> yes), web_v1_059 (no -> yes) |
| firecrawl | fresh | 12 | -0.12 [-0.38, +0.08] | no | web_v1_034 (yes -> no), web_v1_035 (yes -> no) |
| tavily | other | 48 | -0.04 [-0.12, +0.04] | no | web_v1_015 (no -> yes), web_v1_041 (yes -> no), web_v1_058 (yes -> no) |
| tavily | fresh | 12 | +0.00 [+0.00, +0.00] | no | - |

A vendor is flagged when the 95% paired bootstrap CI of the change excludes 0. `fresh` tasks are reported separately: drift there may be the world changing (new releases, edited pages), not the vendor.

