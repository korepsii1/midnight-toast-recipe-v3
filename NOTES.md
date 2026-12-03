# Notes — Midnight Toast v3

## Why this recipe

v2 ("The Midnight S'mores Toast", 594 chars) finished round 2 at #855/2,638 (44.4%) —
outside the paid zone (only rank 1 pays $2). v3 is a total replacement, not a tweak:
a banana brulee toast — caramel glass made in a dry pan, no torch needed.

## Advisor ranking (12 fresh drafts, all six advisors)

Consensus winner: **THE 2AM BANANA BRULEE TOAST** — #1 with Groq, Nvidia
(the judge model, z-ai/glm-5.3-flash), Cloudflare and Cohere; #2 with
OpenRouter (Ernie) and OVHcloud (Qwen3.6-27B). Runners-up: Miso-Honey
(Nvidia #2, OVHcloud #3), Honey-Butter Crunch (Cloudflare/Cohere #2),
Chocolate-Chilli (Groq/Ernie #2).

Why it wins: the pan-brulee trick is a real, repeatable technique (not just
pretty words), the caramel-glass + warm banana contrast is the most
mouthwatering image in the field, it is exactly 1 slice + 4 pantry
ingredients (butter, banana, sugar, cinnamon), and it is done in 3 minutes.

## Entry

415 characters (gate: 1–600), trailing newline. Revision after first draft:
"Crack through the glassy top with your teeth" tightened to "Bite through the
glassy top" — same image, fewer words. `main.ts` resolves the repo
directory from its own file location and writes to `MAKEFUN_OUTPUT_DIR`
(default `/output`) — never a cwd-relative path, never `./out`.
