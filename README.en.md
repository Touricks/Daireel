# Daireel: AIGC Product-Video Generation for E-commerce

[简体中文](README.md) | English

## Summary

Daireel is a review console for creating AI-generated product videos, built for e-commerce merchants, operators and content teams. You upload product assets, then review what the system generates step by step: asset interpretation, selling points, storyboard script, storyboard images and shot videos. Once everything is confirmed, it produces the final cut.

The goal is not to generate a video blind in one shot. The process is split into stages that can be checked, adjusted and continued: each stage first shows content for confirmation, and generation moves on only after the user confirms.

The project was built for a ByteDance hackathon, where it took second place. The app interface is in Chinese; this page explains the project in English.

## Positioning

Daireel is suited to the following:

- Generating short product videos for e-commerce from product photos, scene photos, reference videos and selling-point copy.
- Checking asset understanding, selling points, shot structure and visuals step by step before the final cut is generated.
- Generating several image or video candidates for each shot and picking the one you like.
- Generating and selecting storyboard images in batch, to cut the work per shot.
- Keeping existing candidates and selections after earlier content changes, with the user deciding whether to regenerate.

## Architecture

| Path | What it holds |
| --- | --- |
| `apps/server/` | Fastify API, BullMQ worker, Postgres access, ffmpeg final-cut assembly |
| `apps/web/` | React/Vite front end (review console and data dashboard) |
| `apps/storage/` | S3-compatible storage client wrapper |
| `packages/ai/` | Provider clients, AI workflows, prompt assembly, response schemas |
| `packages/shared/` | Cross-package Zod contracts and domain types |
| `infra/` | docker-compose (postgres / redis / minio) |

## Installation

**Requirements**: Node.js 22+, pnpm 9.15+, Docker, and ffmpeg (required for final-cut assembly; it must be on the system PATH).

```bash
git clone https://github.com/Touricks/Daireel.git
cd Daireel && pnpm install

docker compose -f infra/docker-compose.yml up -d   # start postgres / redis / minio
cp .env.example .env                               # needed in both modes (database / queue connections)

# Option 1: mock mode (no API keys needed; leave .env at its defaults)
pnpm dev:mock

# Option 2: real mode (fill in the TEXT / IMAGE / VIDEO API keys and endpoint IDs in .env)
pnpm dev
```

- Addresses: web `http://localhost:5173`, API `http://localhost:3000`.
- No manual build is needed: `pnpm dev` builds the workspace packages before it starts.
- Mock mode runs the whole pipeline without calling real models: text stages are produced by deterministic rules, storyboard image and video candidates use sample clips bundled in the repository, and the final cut is a real ffmpeg concatenation.
- To clear business data and restart, run `pnpm reset:dev -- --yes`. In mock mode use `MODEL_MODE=mock pnpm reset:dev -- --yes`; otherwise it starts with the `MODEL_MODE` set in `.env`.

**Configuration**: `MODEL_MODE=mock|real` decides whether real models are called. The other environment variables (provider keys, storage, candidate counts and concurrency) are described in the comments in `.env.example`.

## Usage

### Steps

1. Open the review console.
2. Create or enter a workspace.
3. Upload product assets and fill in the product name, core selling points, audience, tone and banned expressions.
4. Review the steps in the left panel from top to bottom.
5. Pick the candidates you like at the storyboard-image and shot-video stages.
6. After every shot video is confirmed, click to generate the final cut.

In a local environment the web address is usually `http://localhost:5173`. Use the address given by whoever deployed it.

### Creation workflow

| Step | Page | What you do |
| --- | --- | --- |
| 1 | Requirements and asset upload | Upload product assets; fill in the product name, core selling points, target audience, tone and banned expressions. |
| 2 | Asset interpretation | Check how the system understood the assets; confirm the selected assets and the product information. |
| 3 | Selling-point review | Confirm or adjust the selling points, audience, tone and banned expressions. |
| 4 | Storyboard script | Check the overall pacing, the shot order and what each segment says. |
| 5 | Shot generation requirements | Confirm each shot's image requirements, video motion, voice-over and constraints. |
| 6 | Apply storyboard | Apply the confirmed shot requirements as the current storyboard instance. |
| 7 | Storyboard image selection | Generate and select image candidates shot by shot, or generate in batch and select automatically. |
| 8 | Shot video selection | After all storyboard images are confirmed, generate and select video candidates for each shot. |
| 9 | Final cut | Generate the final cut after all shot videos are confirmed. |

### Review and adjustment

- Every review step ends at the user's confirmation. Unconfirmed content never drives later steps.
- You can add adjustment notes in the review area and have the system regenerate the current step.
- After earlier content changes, existing candidates, selections and final cuts further down are not deleted automatically. The system flags the change, and you decide whether to keep the existing content or regenerate.
- The candidate count for storyboard images and shot videos affects only the current generation or regeneration. The front end remembers the preference for the current workspace but does not write it into the creation requirements.
- The console's title area shows business titles only, not development status tags or helper text.

### Storyboard image selection

On the storyboard image page you can generate candidates shot by shot, or use batch generation and selection.

Batch generation proceeds in storyboard order:

- Shots that already have a selected image are skipped.
- Shots without a selection get new image candidates.
- The system selects the first candidate that was generated successfully and is reliably accessible.
- The job handles storyboard images only. It does not generate shot videos or the final cut.

If a shot has no usable candidate, the job stops in a failed state. Selections already made are kept, and you can go back to that shot to adjust or regenerate by hand.

### Shot video selection

Shot videos depend on confirmed storyboard images. Make sure every storyboard image is selected before entering this stage.

After video candidates are generated, you can preview each one and choose. Only candidates that have finished saving can be selected and enter the final cut.

### One-click final cut

The asset interpretation page offers a fully automatic one-click final cut. Starting from the current asset-interpretation draft, it advances through selling points, storyboard script, shot generation requirements, storyboard images, shot videos and the final cut.

One-click is good for getting a complete first version quickly. For material that matters more, review the key content step by step, especially selling points, banned expressions, storyboard images and shot videos.

### Assets and final cut

- Upload clear product photos, usage-scene photos and reference material that expresses the selling points.
- Video assets can serve as content reference. Whether they can be used directly as a visual reference depends on the generation stage.
- When an asset is deleted, references already submitted to later steps are handled in sync, so later steps do not keep pointing to a deleted asset.
- The final cut is generated from the current shot-video selections.

### A few tips

- Write down the product name, core selling points, target audience and banned expressions clearly before generating anything.
- Ask for consistency with the real product photos, so the product does not look different from shot to shot.
- When a result is unsatisfying, give short, specific feedback on the direction to change.
- Batch generation is for moving fast. For fine-tuning, review shot by shot and select by hand.
- Preview all selected shot videos at least once before generating the final cut.

## More documents

The entry to the project's maintenance documents is [docs/README.md](./docs/README.md). `docs/core/` is a compatibility area kept during a migration; local development and reset details are still in [docs/core/implementation/runbook_local_dev.md](./docs/core/implementation/runbook_local_dev.md). You do not need these documents for day-to-day use of the review console.
