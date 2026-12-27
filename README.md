# InterviewX

Practise technical interviews in the browser. Pick a role and a topic, answer questions against the clock, and get feedback after each answer. It works without an API key.

![The start page of InterviewX](docs/screenshot.png)

## Features

- 6 roles, 11 topics and 3 levels, with 3, 5 or 10 questions per interview
- Topics: DSA, JavaScript, React, Python, Java, SQL, operating systems, DBMS, computer networks, system design and AI/ML
- A timer that you can pause, and hints for the questions
- Scores for technical accuracy, problem solving and communication, with a sample answer
- A final report that you can print or download as JSON
- A history of your last 50 interviews, kept only in your browser

## How answers are scored

| Mode | When | How |
| --- | --- | --- |
| Local | No key | Looks for expected keywords, words that show reasoning, length and structure |
| Gemini | `GEMINI_API_KEY` is set, or you enter a key in the setup window | `gemini-2.5-flash` compares the answer with a sample answer |
| OpenAI | Only `OPENAI_API_KEY` is set | `gpt-4o-mini` does the same |

If an AI request fails, the app uses the local mode. Local scores are a rough guide, because a good answer in other words can score low.

## Run it locally

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/Amit0730/interviewx-ai.git
cd interviewx-ai
npm install
npm run dev
```

Open http://localhost:3000.

For AI feedback, create a file named `.env.local` with one of these keys. Never commit this file.

```bash
GEMINI_API_KEY=your_key
OPENAI_API_KEY=your_key
```

With a key, your answers are sent to Google or OpenAI. A key that you enter in the setup window is sent to the app's server with each answer.

## Known issues

- There are 33 questions, three per topic. Longer interviews are filled with questions from other topics.
- The level does not change during an interview yet. The server suggests the next level, but the page does not use it.
- Google has [deprecated](https://ai.google.dev/gemini-api/docs/deprecations) `gemini-2.5-flash` and passes requests on to a newer model. You can set a current model in `lib/evaluator.ts`.

## Add a question

Add an entry to `QUESTION_BANK` in `lib/questions.ts`. Each one has a question, expected keywords, criteria, hints and a sample answer.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS, canvas-confetti
