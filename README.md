# Chorus AI Council

One task, many minds. Chorus brings selected AI models together for independent drafts, configurable peer review and a final synthesis by an editor model. Disagreement can remain; synthesis is not proof of consensus or accuracy.

## Try it locally

```sh
npm install
npm run dev
```
Choose **View scripted demo (no key)** for an illustrative walkthrough. It uses authored examples, not actual model API output. To run a real council: load the catalog, connect an API account you control, select models and review rounds, then submit a non-sensitive task. OpenRouter and direct provider availability, browser CORS, usage limits and provider fees vary; there is no guarantee of free requests. Paid models are off by default.

## Privacy and release scope
- This separately prepared candidate has no Gmail integration or owner-specific OAuth configuration. Provider API keys are held in page memory only (no automatic persistent vault). The OpenRouter OAuth PKCE verifier is transient session storage; reload clears connected model keys.
- The model catalog and optional GitHub discovery intentionally call public endpoints only when requested. Each selected model provider receives the task and shared drafts when you run a real council. Their own privacy and billing terms apply. Do not submit secrets or sensitive personal information.
- The scripted demo requires no provider key and sends no model requests. The real provider paths need an authorized user-supplied account and separate testing.

## Release status
Released under the MIT license. Dependencies remain subject to their respective licenses.
