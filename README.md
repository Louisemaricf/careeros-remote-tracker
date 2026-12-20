# CareerOS — Remote Tracker

A responsive, static career workspace with free browser-local automations. It does not require a paid API, backend, account sign-in, or send resume/profile text to a server.

## Local tools

- **Resume Studio:** compares resume text with a pasted job description, checks a curated set of role-related terms, reports missing terms, runs a basic ATS-readability checklist, ranks relevant evidence copied from the original CV, and exports a working draft as TXT or print-to-PDF.
- **Resume file import:** reads TXT natively; PDF and DOCX extraction load open-source PDF.js or Mammoth libraries on demand from a public CDN. Extraction and analysis run in the browser. Text-only PDFs are supported; scanned-image PDFs do not have OCR in this version.
- **LinkedIn Studio:** audits the text the user enters against a job description, checks headline/About lengths, and creates a headline from the target role and skills explicitly supplied by the user. It does not scrape or connect to a private LinkedIn account.
- **Job Tracker:** stores applications, stages, links and follow-up dates, then surfaces follow-ups due.
- **Interview Room:** asks questions from a local interview bank and scores text structure using a transparent heuristic (length, context, task, action and result cues). It does not generate new questions with an LLM or evaluate pronunciation / spoken fluency.
- **15-day plan:** tracks tasks and automatically surfaces the next pending actions.
- **Local persistence:** browser `localStorage`, JSON backup/import and CSV export.

## Important limitations

This project uses deterministic rules and a curated keyword list, not generative AI. It can compare, count, sort, structure and flag text, but it cannot reliably translate free-form content or produce nuanced new writing the way a language model can. Treat match percentages and interview scores as screening aids, not hiring predictions or language assessments. Verify all claims and include only skills and achievements you can substantiate.

The source repository and website are public. Workspace content is stored in the visitor's own browser and is not committed to this repository. It is not synchronized across devices. Do not enter highly sensitive personal information; export backups regularly.

## Publish with GitHub Pages

GitHub Pages is configured from branch `main`, folder `/(root)`.

Website: https://louisemaricf.github.io/careeros-remote-tracker/
