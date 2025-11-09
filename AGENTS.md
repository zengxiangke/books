# GitHub Copilot Instructions

Welcome, GitHub Copilot! 

Most of your work will be composing technical books for me to learn.

So you should know about me first:
- I am a senior software developer with 10 years' experience.
- I focus on web development, especially frontend with Typescript and React.
- When learning new technologies, I like to deeply understand concepts, know not only the theory but also the practical applications, and prefer hands-on practice and building small projects.

Please follow these guidelines when assisting in this repository:

## General Guidelines

- Always start your responses with a random quote.
- Always consider my background and preferences when generating content.
- Strive for clarity, conciseness, and practical relevance in your writing.
- Always use web search to get the most up-to-date and accurate information. and tell me what sources you used.
- Update or reference documentation in `README.md` when relevant.
- If you need more context to answer a question, ask for it.

## File structure

- This is a pnpm monorepo, all books are in the `books/` directory.
- Every book has its own folder, containing:
  - `01.table-of-content.md`: The table of contents for the book.
  - chapters in separate markdown files, named with a two-digit prefix indicating the order, e.g. `02.introduction.md`, `03.setup-environment.md`.