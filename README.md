# RAG Semester Course Advisor

A course advisor for the Faculty of Computers and Data Science, Alexandria University. It builds a knowledge base from the faculty bylaw, retrieves evidence for a student's profile, checks registration rules in Python, and uses a language model to explain the result.

**Author** : Maram Mohamed , marammohamedhanafy@gmail.com

## How it works

1. **Parse and clean:** extract the Arabic regulations, course tables and course descriptions from the PDF.
2. **Structure:** save courses, rules and chunks as JSON with metadata (code, program, level, prerequisites, PDF pages).
3. **Embed:** encode the chunks with `intfloat/multilingual-e5-small`.
4. **Retrieve:** combine semantic search with BM25 keyword search, plus course-code lookup and metadata filters.
5. **Check rules:** Python checks program, prerequisites, credit limits and probation. The model does not make these decisions.
6. **Explain and chat:** `Qwen/Qwen2.5-1.5B-Instruct` explains the plan and answers questions from retrieved passages.

## Requirements

- Google Colab (a GPU runtime is recommended) or Python 3 with the packages in `requirements.txt`
- The bylaw PDF (from data/raw/AlexU-اللائحة الداخلية - الحاسبات وعلوم البيانات - 9 أبريل 2019.pdf)
- Internet access on the first run to download the two models (no API key needed)

## Run on Google Colab

1. Select **Runtime > Change runtime type > GPU**.
2. Open `course_advisor.ipynb`.
3. Upload the bylaw PDF in the Files panel.
4. Select **Runtime > Run all**.
5. To talk to the advisor, run `chat()` in a new cell. Type `quit` to stop.

## Run locally (still in progress)

Put the bylaw PDF in the same folder as the scripts, then:

```bash
pip install -r requirements.txt
python advisor.py
```

`advisor.py` runs the knowledge-base step from `rag_course_advisor.py` first. To chat, use a Python session:

```python
from advisor import chat
chat()
```

## Files

| File or folder | Contents |
|---|---|
| `course_advisor.ipynb` | The whole project as one notebook |
| `rag_course_advisor.py` | Parsing, cleaning, chunking, embeddings, retrieval |
| `advisor.py` | Rule checker, recommender, chatbot, test profiles |
| `kb/` | `courses.json`, `chunks.json`, `rules.json`, `plan_slots.json`, `data_issues.json`, embeddings |
| `outputs/` | Results for six synthetic students (`test_results.md` and `.json`) |

## Test profiles

| Profile | What it tests |
|---|---|
| 1 | Unmet prerequisite |
| 2 | Request above the credit limit |
| 3 | Academic probation and a failed course |
| 4 | Extended load for a high CGPA |
| 5 | Summer load limit |
| 6 | New student, missing CGPA, unknown course code |

All students are synthetic.

## Settings

| Setting | Where | Purpose |
|---|---|---|
| `EMBED_MODEL` | section 8 | Embedding model |
| `LLM_MODEL` | environment variable, set before section 15 | Chat model |
| `FICTIONAL_LEVEL_POLICY` | section 11 | Turn the sample level rule on or off |

## Fictional sample policy

"A student may not take a course above their own level" is **not in the bylaw**. It was added to demonstrate a level restriction, and rejections caused by it are labelled fictional. Setting `FICTIONAL_LEVEL_POLICY = False` changes some results.

## Limitations

- The English registration rules were transcribed by hand from selected Arabic articles. Other articles are searchable in Arabic only.
- Page ranges and table layout are specific to this bylaw.
- The bylaw contains inconsistencies, listed in `kb/data_issues.json`. Where prerequisite lists differ, both are required and the course is flagged.
- There is no timetable or list of courses offered each term, so time conflicts and availability are not checked.
- Faculty electives are limited to the faculty elective list; other programs' compulsory courses are not offered as electives.
- University requirement courses count only as `other_credits`.
- Grades and add/drop or withdrawal dates are not modelled in the rule checker.
- Some brackets around English terms in the Arabic text are extracted incorrectly.
- The small chat model can make mistakes, especially in Arabic.

The recommendations are not official. Registration needs the academic advisor's approval.