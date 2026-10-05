# Technical Overview

CrewDeck is a Windows Electron application with a React renderer built by Vite.

## Major components

- **Electron main process:** window lifecycle, tray behavior, desktop notifications, permissions, deep links, updater, app lock, and screen-source selection.
- **React renderer:** authentication and all community interfaces.
- **Supabase:** authentication, PostgreSQL data, Row Level Security, Realtime updates, Storage, and Edge Functions.
- **LiveKit:** voice rooms and screen-sharing media.
- **GitHub Releases:** Setup distribution and automatic-update metadata.

## Desktop security model

The renderer uses context isolation, disabled Node integration, and sandboxing. A narrow preload bridge exposes only required desktop capabilities. Unexpected navigation and new windows are denied, external links are validated, and media permissions are restricted to trusted application content.

Privileged database functions live outside the exposed API schema and are reached through narrow public wrappers. Notification creation validates an authenticated relationship instead of accepting arbitrary recipients.

## Custom URL protocols

- `crewdeck://` is the primary protocol for opening supported app routes, including password recovery.
- `cptspacedust://` remains registered for compatibility with older links.

## Updates

`electron-updater` reads release metadata from `CptSpaceDust/CrewDeck`. Published assets include the Setup executable, its block map, and `latest.yml`.
