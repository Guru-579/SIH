# Mobile App

## Multilingual AI Farming Assistant Features

Implemented scaffolding and stubs for a multilingual (English, Hindi, Telugu, Punjabi) farmer assistant providing:

- OTP based phone authentication (demo endpoints `/api/auth/send-otp`, `/api/auth/verify-otp`).
- Default location: Kovvada / Bhimavaram (lat/lon fallback) where location permissions denied.
- Dashboard with quick-access feature cards (Soil, Weather, Pest/Disease, Market Prices, AI Assistant) and notification bell with weather alert badge.
- Soil Health Card analysis screen supporting camera or gallery upload; integration point `/api/analyze-soil-health` (OCR + extraction) with recommendation rendering and audio (TTS) button.
- Pest & Disease detection screen with camera/gallery, integration point `/api/analyze-pest-disease` returning detected issue + treatment; audio button.
- Weather screen using OpenWeatherMap (add env `EXPO_PUBLIC_OPENWEATHER_KEY`) with current, short-term forecast, derived heuristic alerts, audio summary.
- Market Prices screen (stub) with Bhimavaram mandi sample price data + audio summary; replace with real eNAM API later.
- AI Chat assistant screen calling `/integrations/chat-gpt/conversationgpt4` and optional translation via Google Translate integration; multi-language toggle + audio placeholder.
- Feedback component per major analytic screen writing to local in-memory analytics stub.
- i18n context (`src/i18n`) with resource dictionary; extend keys as needed.
- Audio text-to-speech via `expo-speech` abstraction in `services/audio`.
- Basic recommendation logic in `services/recommendations` (rule-based placeholder).
- Notification store (Zustand) linking weather alerts to dashboard badge.

### Folder Additions
`src/i18n` (translations + provider)
`src/services` (weather, market, audio, analytics, recommendations, notifications)
`src/components/Feedback.jsx`
New screens: `weather.jsx`, `market-prices.jsx`.

### Environment Setup
Add to your app config (.env, app.json extra, or eas secrets):
```
EXPO_PUBLIC_OPENWEATHER_KEY=YOUR_KEY
```

### Next API Work (Server Side Needed)
- Implement OCR + parsing pipeline for Soil Health Card (Tesseract, AWS Textract, Google Vision, or EasyOCR) at `/api/analyze-soil-health` returning normalized parameters.
- Implement pest/disease model inference endpoint (e.g., TF Lite, TorchServe, Roboflow Hosted) at `/api/analyze-pest-disease` with standardized JSON.
- Replace chat + translate integration with secured backend proxy, applying domain-specific prompt moderation and caching.
- Wire real eNAM or government mandi price API with district filtering & daily caching.
- Persist feedback & analytics events to backend (currently local).
- Implement secure OTP delivery provider (e.g., Twilio, MSG91) instead of demo response exposing OTP.

### Security & Privacy Considerations
- Replace demo OTP flow; never expose OTPs in responses for production.
- Secure all API endpoints with auth token after OTP verification.
- Avoid storing raw images long-term; purge after analysis or get explicit consent.
- Anonymize analytics (hash phone number, no precise location without consent).

### Localization Roadmap
- Expand translation keys for dynamic agronomic terms.
- Pre-translate common agronomy advice templates to minimize runtime translation API calls.

### Extending Recommendations
- Introduce crop-specific nutrient sufficiency ranges and create a scoring model.
- Integrate seasonal + weather forecast adaptation (e.g., modify nitrogen split if heavy rain predicted).

### Voice Features Roadmap
- Add speech-to-text (e.g., platform STT, Azure Cognitive Services, Google STT) wrapper and integrate Mic button in AI Chat & quick ask on dashboard.
- Cache generated audio files per recommendation to reduce TTS latency.

### Testing Suggestions
- Unit test recommendation rule engine (to be expanded).
- Snapshot test translation resource presence.
- Integration test weather alert derivation logic.

### Known Limitations (To Implement Later)
- No offline caching strategy beyond React Query defaults.
- No pagination/history for AI chat beyond current session.
- Stubbed market data & recommendations simplified.

---
Contributions: Extend `resources` in `translations.js`, add new features under `services/`, and ensure screens call centralized services for consistency.
