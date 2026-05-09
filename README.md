# Blog Writing Agent (LangGraph + Streamlit)

Generate a structured technical blog post from a topic using a LangGraph pipeline, with optional:

- Web research via Tavily (citations grounded to provided URLs)
- Image/diagram planning + generation (saved under `images/`) and auto-inserted into the final Markdown

The UI is a Streamlit app (`bwa_frontend.py`). The graph/pipeline lives in (`bwa_backend.py`).

## What this project does

- **Input**: a topic (and an “as-of” date)
- **Pipeline**:
  - Router decides whether research is needed
  - (Optional) Research via Tavily
  - Orchestrator creates a plan (sections/tasks)
  - Workers write each section
  - Reducer merges sections, decides whether images are needed, generates images, and places them into Markdown
- **Output**:
  - A Markdown file saved to the project folder (for example `my_blog_title.md`)
  - Optional images saved under `images/`

## Project structure (files)

- `bwa_frontend.py`
  - Streamlit UI (topic input, progress, preview, downloads)
  - Shows past generated `*.md` files from the project folder
- `bwa_backend.py`
  - LangGraph pipeline (router → research → plan → workers → reducer)
  - Uses OpenAI chat model for text (`ChatOpenAI`)
  - Uses Tavily for web search if `TAVILY_API_KEY` is set
  - Uses Google Gemini image generation if `GOOGLE_API_KEY` is set

## Requirements

- Python **3.10+** (recommended 3.11)
- Windows/macOS/Linux

## Step-by-step setup (first run)

### 1) Create and activate a virtual environment

From the project folder:

```bash
python -m venv .venv
.\.venv\Scripts\activate
```

### 2) Install dependencies

This repo does not currently include a `requirements.txt`, so install the needed packages directly:

```bash
pip install -U streamlit pandas pydantic python-dotenv langgraph langchain-core langchain-openai langchain-community tavily-python google-genai
```

Notes:
- `langchain-community` is needed for Tavily integration used in `bwa_backend.py`.
- `google-genai` is only needed if you want image generation.

### 3) Create your `.env`

Create a file named `.env` in the project folder.

Minimum (text generation):

```env
OPENAI_API_KEY=your_openai_key_here
```

Optional (web research):

```env
TAVILY_API_KEY=your_tavily_key_here
```

Optional (image generation):

```env
GOOGLE_API_KEY=your_google_api_key_here
```

### 4) Run the app

```bash
streamlit run bwa_frontend.py
```

## How to use (UI)

- Enter a **Topic**
- Choose an **As-of date**
- Click **Generate Blog**
- Use the tabs to view:
  - **Plan** (outline/tasks)
  - **Evidence** (URLs used when research is enabled)
  - **Markdown Preview**
  - **Images** (generated images in `images/`)
  - **Logs**
- Download:
  - Markdown file
  - Bundle zip (Markdown + `images/`)

## Outputs (where files go)

- The final blog Markdown is written to the **project root** as:
  - `<blog_title_slug>.md`
- Images are written to:
  - `images/<filename_from_image_plan>`

If no images are requested by the pipeline, it still writes the Markdown output.

## Step-by-step “upgrade” / update guide

### Upgrade 1: Update Python packages

Run (inside your activated `.venv`):

```bash
pip install -U streamlit pandas pydantic python-dotenv langgraph langchain-core langchain-openai langchain-community tavily-python google-genai
```

If something breaks after upgrading:
- Recreate the virtual environment:

```bash
deactivate
rmdir /s /q .venv
python -m venv .venv
.\.venv\Scripts\activate
pip install -U streamlit pandas pydantic python-dotenv langgraph langchain-core langchain-openai langchain-community tavily-python google-genai
```

### Upgrade 2: Switch or update the text model

In `bwa_backend.py`, the text model is set here:

- `llm = ChatOpenAI(model="gpt-4.1-mini")`

You can change the `model=` value to another OpenAI chat model you have access to.

### Upgrade 3: Enable/disable research

Research only runs if:
- The router decides it’s needed **and**
- `TAVILY_API_KEY` is set

To force “no research”, you can remove `TAVILY_API_KEY` from `.env`.

### Upgrade 4: Enable/disable images

Images are only generated if:
- The reducer decides images are useful **and**
- `GOOGLE_API_KEY` is set

To force “no images”, remove `GOOGLE_API_KEY` from `.env`.

## Troubleshooting

- **Blank Evidence tab**: `TAVILY_API_KEY` missing or no results returned.
- **Images not appearing**:
  - Check `GOOGLE_API_KEY`
  - Check the `images/` folder exists and contains files after a run
- **App runs but no file saved**:
  - The backend writes the Markdown using `Path(filename).write_text(...)` in the project directory.
  - Ensure the process has write permissions to the folder.

