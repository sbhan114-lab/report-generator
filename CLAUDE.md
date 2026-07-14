# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A weekly project status report generator (프로젝트 진행 현황 보고서 생성기). It is a single self-contained
HTML file (`index.html`) with no build system, dependencies, or backend — a form for entering project
status data that generates a downloadable Word (`.doc`) report client-side.

The UI and generated report are in Korean.

## Running the app

There is no build, lint, or test tooling in this repo (no `package.json`, no bundler, no test runner).
To work on it, just open `index.html` directly in a browser, or serve it locally, e.g.:

```
python3 -m http.server 8000
```

Verify changes by loading the page, filling out the form, and clicking "📄 워드 파일 생성 & 다운로드" to confirm
a `.doc` file downloads with the expected content.

## Architecture

Everything lives in `index.html`: styles in a `<style>` block, markup in `<body>`, and logic in a single
`<script>` block at the end. There is no module system — all functions are global and wired up via inline
`onclick`/`oninput` handlers in the markup.

**Form sections (each a `.card`):** 기본 정보 (project name, report date, progress slider), 이번 주 완료 사항
(completed items), 다음 주 계획 (next week's plans), 이슈 / 리스크 (issues/risks), and Action Items (a table
of content/assignee/due-date rows).

**Dynamic list pattern:** 완료/계획/이슈 sections share one pattern — `addItem(listId, placeholder)` appends a
`.list-item` (single text input + remove button) to a container by id, and `removeItem(btn)` removes the
row containing the clicked button. Action Items uses the analogous `addActionItem()`, which appends a
`.action-item` row with three inputs (content, assignee, due date) instead of one.

**Report generation (`generateDoc()`):** Reads all form values (`getListValues(listId)` collects non-empty
input values from a list container), builds an HTML string styled to look like a Word document (inline
`<style>`, tables, progress bar), and triggers a download via `Blob` + `URL.createObjectURL`. The blob's
MIME type is `application/msword`, which is what makes Word open the HTML as a `.doc` file — this is an
HTML-as-Word trick, not a real `.doc`/OOXML file. The downloaded filename is
`{projectName}_진행현황보고서_{reportDate}.doc`.

When adding a new form field that should appear in the generated report, you generally need to touch three
places: the form markup (new `.field`/`.card`), the read logic in `generateDoc()`, and the corresponding
section in the `html` template string inside `generateDoc()`.
