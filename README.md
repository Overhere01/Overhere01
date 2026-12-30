# David Darrell Nesbitt

Curious product manager in Seattle. I build small AI tools that run on your own computer, and I publish how well they work, including where they fall short.

## AI agents, workflows and RAG

- **[helpdesk-agent](https://github.com/Overhere01/helpdesk-agent)**: an IT help-desk agent that picks its own next step: search the guides, look up a ticket or draft a new one. A person approves every ticket. It handled 20 of 24 test requests correctly.
- **[answer-checker](https://github.com/Overhere01/answer-checker)**: a fixed workflow that checks every claim in an AI answer against the page it cites, then corrects or refuses it. It caught 15 of 20 planted mistakes and left 18 of 20 good answers unchanged.
- **[citewise](https://github.com/Overhere01/citewise)**: ask questions about your PDFs and get answers that cite the page. It says so when the documents don't cover a question, and it runs as an MCP server for Claude and other clients.
- **[llm-jury](https://github.com/Overhere01/llm-jury)**: three local models score each AI answer, and a person reviews the ones they split on. Checked against 50 hand-labelled answers; results are preliminary.
- **[rag-injection-sandbox](https://github.com/Overhere01/rag-injection-sandbox)**: hides attack instructions in documents, then measures which guardrails stop them from hijacking a RAG app.
- **[health-calc-mcp](https://github.com/Overhere01/health-calc-mcp)**: health calculators as MCP tools, tested on local models with and without them. An 8B model went from 27 to 40 correct out of 40; a weaker one still missed 13. [Explore the results](https://overhere01.github.io/health-calc-mcp/).

## Computer vision

- **[video-auto-blur](https://github.com/Overhere01/video-auto-blur)**: finds and blurs faces and license plates in video. [Try the demo](https://overhere01.github.io/video-auto-blur/).
- **[alpr-edge-cv](https://github.com/Overhere01/alpr-edge-cv)**: reads license plates from gate video into a log, and marks uncertain reads for a person to check.
- **[photo-restore-cv](https://github.com/Overhere01/photo-restore-cv)**: finds scratches and dust on scanned photos and repairs only those pixels.
- **[yolo-apple-bench](https://github.com/Overhere01/yolo-apple-bench)**: speed and accuracy of every YOLO26 model size on Apple Silicon.

## Apps

- **[nutrition-label-checker](https://github.com/Overhere01/nutrition-label-checker)**: checks a photo of a US nutrition label against simple grain, sugar and calorie rules. [Try it in your browser](https://overhere01.github.io/nutrition-label-checker/).
- **[kidney-result-explainer](https://github.com/Overhere01/kidney-result-explainer)**: shows why the same kidney blood test means different things by age and sex, and how exact the result is. For learning, not diagnosis. [Try it in your browser](https://overhere01.github.io/kidney-result-explainer/).

[LinkedIn](https://www.linkedin.com/in/davidnesbitt/)
