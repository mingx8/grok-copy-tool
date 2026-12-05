# Small Shop Copy Generator (Grok API)

A tiny web tool that helps small local shops (cafés, brunch spots, drink stands) write menu descriptions and Instagram posts. Enter your shop name, type, menu items and tone, and it asks xAI's Grok to write:

- a short description for every menu item
- 1–3 Instagram captions with hashtags

The interface is in Traditional Chinese for shop owners in Taiwan, and the copy can come out in Traditional Chinese, English, or both.

**Live demo:** https://mingx8.github.io/grok-copy-tool/

## Built on the Grok API

The page calls xAI's [Responses API](https://docs.x.ai/) (`POST https://api.x.ai/v1/responses`) straight from the browser with `fetch`. You can pick the model (`grok-4.3` by default, also `grok-4.20-0309-non-reasoning` and `grok-4.7`). Requests are sent with `store: false`, and the model is asked to reply in JSON so the result can be shown as separate cards with copy buttons. Model output is rendered as plain text only, never as HTML.

## Bring your own key

There is no backend. To generate copy you paste your own xAI API key:

- The key stays in your browser. It is only sent to `api.x.ai`, and a Content-Security-Policy on the page blocks connections to anywhere else.
- It is kept in memory by default. Tick "remember on this device" to save it in `localStorage`; untick to remove it.
- Usage is billed to your own xAI account. Get a key at the [xAI Console](https://console.x.ai/).

Without a key you can still press "看範例" to see a hand-written sample of the output (clearly marked as a sample, not generated).

## Run it

It is a single static `index.html` with no build step. Open it in a browser, or serve the folder with any static host (it runs on GitHub Pages).

## How it was made

This project was built with AI-assisted coding: the idea and requirements are mine, and the code was written and tested together with an AI coding assistant.

## Status

The interface and the request format were tested. If a browser blocks the cross-origin call to `api.x.ai`, the page shows a clear message instead of failing silently.
