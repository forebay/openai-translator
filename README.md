# openai-translator

Old Java code that converts OpenAI's message format to and from a neutral one; it is being replaced.

## State

It works and its tests pass, but nobody develops it further, and nothing new should use it. The same conversion lives in
C in [forebay-library](https://github.com/forebay/forebay-library) today, as its `openai` service, and is to become a
plugin of its own. The versions up to 1.3.0 on npm and GitHub are this code.

## What is in here

- `openai/` holds the conversion in Java: whole requests and answers, and an answer that arrives piece by piece.
- `teavm-openai/` turns it into JavaScript, and `src/` wraps that for TypeScript.

## Build and test

You need Node.js 20 or newer and a Java 17 JDK.

```
npm ci
npm test
./gradlew check
```

## License

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
