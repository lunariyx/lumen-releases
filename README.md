# Lumen

A small, fast AI launcher for Windows 10 and 11. Press a hotkey anywhere, ask a question, get an answer, and keep going. Pip, a little yellow screen pet, keeps you company.

This repository only holds the downloads. The source code lives in a separate private repository.

## Install

1. Open [Releases](../../releases/latest) and download `Lumen_Setup.exe`.
2. Run it. No admin rights are needed, and it installs just for your Windows account.
3. Windows may show "Windows protected your PC" because the installer isn't code-signed. Click **More info**, then **Run anyway**.
4. The first launch walks you through connecting an AI provider and picking a theme.

Lumen works with Gemini (free tier), OpenAI, or a Claude API key in Lite mode. In Full mode it uses your own Claude Code with a Claude Pro or Max plan.

## Updates

Lumen checks this repository for new versions and asks before installing anything. You can switch on auto-update, or turn update checks off, in Settings → Updates.

## Extras

Extra voices, speech models and Pip skins are attached to releases as separate downloads. Lumen fetches them for you from Settings, so you don't need to download them by hand.

## Your data

API keys are kept in Windows Credential Manager. Settings, themes and history stay on your PC in `%APPDATA%\Lumen`. Nothing is sent anywhere except to the AI provider you choose.
