---
name: markitdown
description: Convert files to Markdown with Microsoft's MarkItDown (PDF, Word, PowerPoint, Excel, HTML, images, audio, CSV, JSON, ZIP, YouTube links). Use when the user shares a document and wants it read, summarized, turned into page content, or saved as Markdown.
---

# MarkItDown: convert files to Markdown

MarkItDown is Microsoft's open-source converter: https://github.com/microsoft/markitdown

## Setup (once per machine)

Check first, and install only if it's missing (needs Python 3.10+):
```bash
markitdown --version || pip install 'markitdown[all]'
```
For only some formats, install the matching extras instead, e.g. `pip install 'markitdown[pdf,docx,pptx,xlsx]'`.

## Convert a file

```bash
markitdown input.pdf -o output.md      # save to a file
markitdown input.docx                  # print to the terminal
cat input.pdf | markitdown             # read from a pipe
```

From Python:
```python
from markitdown import MarkItDown
result = MarkItDown().convert("input.xlsx")
print(result.text_content)
```

## Steps

1. Find the file the user means. Uploaded files are listed in the conversation; files in the repo are under the working directory.
2. Convert it with `markitdown <file> -o <name>.md`. Put scratch output in the scratchpad, and only save into the repo if the user wants to keep it.
3. Read the Markdown and do what the user asked: summarize, pull out doctors, prices or hours, or turn it into page content.
4. If the content goes onto the site, follow the `bilingual-content` skill (Arabic and English).

## Tips

- **Scanned PDFs or photos** come out empty or short: there's no text layer. Say so, and read the image directly instead.
- **Arabic text** converts fine from Word and HTML. From PDFs it can come out in the wrong order or with broken letters; check it before using it.
- **Excel** becomes one Markdown table per sheet.
- **Patient data:** don't save converted files with patient names, phone numbers or medical records into the repo.
