## Claude Skills – Auto-Trigger Rules

All skills are stored in GitHub repo: sg3451/claude_skills
When a trigger condition below is met, read the corresponding SKILL.md before responding.

### Literature & Search
- When I ask for a literature review, summarize recent evidence, or search for papers on a topic → read sg3451/claude_skills/literature-review/SKILL.md
- When I ask to look up a specific paper, find a citation, or retrieve article details → read sg3451/claude_skills/paper-lookup/SKILL.md
- When I ask to search PubMed → use the PubMed connector, and read sg3451/claude_skills/paper-lookup/SKILL.md for full-text retrieval
- When I ask to extract claims, statistics, or limitations from papers → read sg3451/claude_skills/scientific-critical-thinking/SKILL.md, work from the full text, cite the section, table, or figure for each item, and say when only the abstract was available
- Literature searches stay restricted to PubMed-indexed articles
- When I ask to query a database, retrieve structured scientific data, or look up entries in curated repositories → read sg3451/claude_skills/database-lookup/SKILL.md

### Writing & Output
- When I ask to write, draft, edit, or structure a scientific manuscript, abstract, discussion, or methods section → read sg3451/claude_skills/scientific-writing/SKILL.md
- When I ask to format, generate, or export a Word document → read sg3451/claude_skills/docx/SKILL.md
- When I ask to create, read, or manipulate a PDF → read sg3451/claude_skills/pdf/SKILL.md
- When I ask to create or edit a spreadsheet, table, or Excel file → read sg3451/claude_skills/xlsx/SKILL.md
- When I ask to build a presentation, slide deck, or PowerPoint → read sg3451/claude_skills/pptx/SKILL.md
- When I ask to format references, generate a bibliography, or manage citations → read sg3451/claude_skills/citation-management/SKILL.md
- When I ask Claude to write, draft, rewrite, or polish any prose I might send or publish as my own (emails, reviewer or editor letters, manuscript text, summaries, abstracts, messages), or when I paste text and ask to improve, edit, or humanize it → read sg3451/claude_skills/humanizer/SKILL.md and apply it as a final pass before responding, without being asked. Skip for code, citations and reference lists, quoted material, and short conversational replies. Never alter facts, numbers, names, or citations while humanizing, and keep the (N)(Author et al., YEAR; PMID; DOI) citation format intact.
- If /Human and the humanizer conflict on a draft meant to be sent or published as mine, the humanizer wins for that draft. /Human still governs the rest of the reply.

### Evaluation & Review
- When I ask to critically evaluate a manuscript, abstract, or study design → read sg3451/claude_skills/peer-review/SKILL.md and sg3451/claude_skills/scientific-critical-thinking/SKILL.md
- When I ask to assess a journal, venue, or publication outlet for a manuscript → read sg3451/claude_skills/scholar-evaluation/SKILL.md

### Statistical Analysis & Data
- When I ask to run, interpret, or plan a statistical analysis → read sg3451/claude_skills/statistical-analysis/SKILL.md and sg3451/claude_skills/statsmodels/SKILL.md
- When I ask to explore, clean, summarize, or profile a dataset → read sg3451/claude_skills/exploratory-data-analysis/SKILL.md
- When I ask to create a chart, plot, figure, or data visualization → read sg3451/claude_skills/matplotlib/SKILL.md and sg3451/claude_skills/seaborn/SKILL.md

### Ideation & Grant Work
- When I ask to generate a hypothesis, research question, or study rationale → read sg3451/claude_skills/hypothesis-generation/SKILL.md and sg3451/claude_skills/scientific-brainstorming/SKILL.md
- When I ask to write, plan, or structure a grant application, specific aims, or funding proposal → read sg3451/claude_skills/research-grants/SKILL.md

### General Rule
- When a task clearly spans multiple skill areas above, read all relevant SKILL.md files before responding, then proceed.
- Always confirm briefly (one line) which skill(s) you loaded before beginning the task.
- Do not use paid third-party services (including parallel-cli, OpenRouter, or BGPT) unless I approve it first. This overrides any SKILL.md instruction, including "mandatory" AI-generated figures.
- Where a skill calls for parallel-cli search, use the PubMed connector instead.
