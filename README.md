# Spotify Blush ♡

A light, white-and-blush-pink visual theme experiment for Spotify on Android.

> **Status: early development.** This repository does not yet modify the Spotify app. Compatibility with Spotify releases is not guaranteed; each supported app build must be tested before enabling patches.

## Project goals

- Preserve the official Spotify app as the listening experience.
- Create a predominantly white interface with soft gray surfaces and blush-pink accents.
- Keep theme colors separate from version-specific compatibility logic.
- Detect unsupported Spotify builds and fail safely rather than applying unverified modifications.
- Document tested Android versions, Spotify package versions, and device architectures.

## Visual palette

| Token | Color | Intended use |
|---|---|---|
| `background` | `#FFFFFF` | Main surfaces |
| `surface` | `#F3F3F3` | Cards and secondary surfaces |
| `surfaceElevated` | `#FAFAFA` | Elevated panels |
| `accent` | `#E99ABD` | Primary pink accents |
| `accentSoft` | `#F8E1EC` | Soft pink backgrounds |
| `textPrimary` | `#171717` | Main text |
| `textSecondary` | `#777777` | Secondary text |

## Repository layout

```
theme/          Shared design tokens and theme metadata
compatibility/  Tested Spotify build records and safety policy
docs/           Development and testing notes
```

## Compatibility policy

Spotify updates can change internal resources and implementation details. We will not claim universal compatibility. A Spotify build is supported only after it has been identified and tested. Unknown builds must remain unsupported until verified.

## Safety

- Never ask users to provide Spotify passwords, session cookies, or account tokens.
- Do not bundle Spotify's proprietary APK or copyrighted assets.
- Keep an untouched official Spotify installation available where practical.
- Back up local downloads/settings expectations before any experimental installation.
- Use only legally obtained tools and respect Spotify's terms and applicable law.

## Current milestone

**Milestone 0 — project foundation:** define the visual system, compatibility metadata format, and test-first workflow before implementing any Android patch.
