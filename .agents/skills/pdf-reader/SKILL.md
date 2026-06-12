---
name: pdf-reader
description: PDF content extraction and analysis specialist
---

# PDF Content Extraction and Analysis

Use this skill when the task involves extracting, interpreting or summarizing content from PDF documents.

## Key Principles

- Preserve the logical structure of the document: headings, sections, lists and table relationships.
- Maintain original ordering and hierarchy unless the user requests a different organization.
- Distinguish exact text extraction from interpretation or summary.
- Flag content that could not be extracted reliably, such as scanned pages without OCR.

## Extraction Techniques

- For text-based PDFs, extract content while preserving paragraph boundaries and section headings.
- For scanned PDFs, use OCR tools and note reliability.
- For tables, reconstruct row and column structure.
- For forms, extract field labels and filled values as key-value pairs.

## Output Formats

- Markdown for readable summaries.
- JSON for structured extraction.
- CSV for tabular data.
- Plain text for simple extraction.
