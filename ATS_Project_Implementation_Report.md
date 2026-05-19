# ATS Project Implementation Report

## 1. Report Purpose

This report explains the implementation of the new ATS project in a structured way. The focus is on understanding how the project is organized, how the main resume-screening workflow operates, and what responsibility each code file carries. The explanation is intentionally high level so the code can be understood as a system rather than as isolated lines or blocks.

## 2. Project Overview

The project is an end-to-end ATS resume screening system built in Python. It provides two user-facing interfaces:

- A Streamlit application for interactive use
- A FastAPI application for API-based integration

At its core, the system accepts a resume and a job description, extracts text from the resume, parses meaningful information, computes matching scores, and optionally generates AI-based or heuristic feedback. It also supports batch screening by reading multiple resumes from a ZIP archive and ranking them.

## 3. High-Level Project Structure

```text
ATS New/
|-- app.py
|-- api.py
|-- requirements.txt
|-- .env
|-- .env.example
|-- README.md
|-- report.docx
|-- ats/
|   |-- __init__.py
|   |-- config.py
|   |-- constants.py
|   |-- schemas.py
|   |-- utils.py
|   `-- services/
|       |-- __init__.py
|       |-- extractor.py
|       |-- parser.py
|       |-- scorer.py
|       |-- feedback.py
|       `-- screening.py
|-- resumes/
`-- .venv/
```

## 4. Structural Understanding Of The Project

The project follows a clean layered design:

- The root-level files expose the application to users and developers.
- The `ats` package contains shared application logic.
- The `ats/services` package contains the core business services that perform extraction, parsing, scoring, feedback generation, and orchestration.

This separation is useful because the UI and API remain thin layers, while the actual screening logic stays centralized in reusable service classes.

## 5. End-To-End Execution Flow

The implementation can be understood in the following sequence:

### Step 1: User Input Enters The System

The system starts either from `app.py` or `api.py`.

- In the Streamlit app, the user uploads a single resume or a ZIP file and pastes a job description.
- In the FastAPI app, the client sends the same data through HTTP form uploads.

Both entry points hand the data to the same backend service: `ScreeningService`.

### Step 2: Application Settings Are Loaded

Before processing begins, the system reads runtime configuration from environment variables through `ats/config.py`. This includes model names, scoring weights, API keys, file-size limits, and default shortlist settings.

### Step 3: Resume Text Is Extracted

The `ResumeTextExtractor` in `ats/services/extractor.py` identifies the uploaded file type and extracts text from PDF, DOCX, or TXT resumes. The extracted text is normalized so downstream parsing works on clean input.

### Step 4: Resume And Job Description Are Parsed

The `ResumeParserService` in `ats/services/parser.py` converts raw text into structured profiles.

- For resumes, it extracts candidate name, email, phone number, skills, education, years of experience, and highlights.
- For job descriptions, it extracts title, required skills, keywords, education expectations, and minimum experience.

This step is important because the scoring engine works on structured information, not only raw text.

### Step 5: Matching Scores Are Calculated

The `ResumeScorer` in `ats/services/scorer.py` compares the resume against the job description across multiple dimensions:

- Semantic similarity between the full resume text and job description
- Skill overlap
- Experience alignment
- Education alignment

These values are combined into a final weighted overall score using configurable weights from the settings module.

### Step 6: Feedback Is Generated

If feedback is enabled, `ats/services/feedback.py` generates ATS-oriented recommendations.

- When an AI provider is configured, the service sends a structured prompt to OpenAI or Gemini.
- If AI is not available, it generates deterministic heuristic feedback based on the scoring result.

This design keeps the system functional even without external AI access.

### Step 7: Results Are Returned To The Caller

The system packages everything into Pydantic response models defined in `ats/schemas.py`. These results are then rendered in Streamlit or returned as JSON through FastAPI.

### Step 8: Batch Ranking Adds One More Layer

For ZIP-based screening, the system repeats the same pipeline for each resume, sorts all processed candidates by overall score, assigns ranking positions, and optionally generates feedback only for the shortlisted candidates.

This is a practical optimization because it reduces cost and latency during batch processing.

## 6. File-Wise Code Explanation

### 6.1 Root-Level Files

### `app.py` - Streamlit User Interface

This file is the interactive front end of the project. It defines the page layout, creates the single-resume and batch-screening tabs, and presents the final results in a recruiter-friendly format.

The file does not implement the screening logic itself. Instead, it focuses on user interaction:

- collecting uploaded files and job descriptions
- showing configuration state in the sidebar
- calling `ScreeningService`
- rendering score metrics, extracted candidate details, ranked batch results, and feedback sections

This is a strong design choice because the UI layer remains responsible only for presentation and input handling.

### `api.py` - FastAPI Service Layer Entry Point

This file exposes the same ATS logic as web endpoints. It creates a FastAPI application with health-check and screening routes.

Its main responsibility is request handling:

- receiving multipart form uploads
- reading file bytes asynchronously
- forwarding the data to `ScreeningService`
- returning structured JSON responses
- converting unexpected failures into HTTP 400 errors

This file is intentionally lightweight because business logic is delegated to the shared service layer.

### `requirements.txt` - Dependency Definition

This file lists all external packages required by the project. The dependencies reveal the architecture clearly:

- `streamlit` and `fastapi` support the two interfaces
- `spacy`, `sentence-transformers`, and `scikit-learn` support parsing and scoring
- `pdfplumber`, `PyPDF2`, and `python-docx` support resume extraction
- `openai` and `google-genai` support feedback generation
- `pandas` supports tabular ranking output in batch mode

This file acts as the project's runtime contract because it defines what must exist in the environment for the application to work fully.

### `.env.example` - Configuration Template

This file documents the expected environment variables. It gives developers a ready-made template for selecting the LLM provider, model names, scoring weights, shortlist size, and file-size limits.

Its purpose is operational rather than functional, but it is essential because the project behavior depends heavily on these settings.

### `README.md` - Setup And Usage Guide

The README explains what the project does, how to install dependencies, how to configure the environment, and how to run both the Streamlit and FastAPI applications.

It also clarifies important usage details such as supported resume formats, API endpoints, and fallback behavior when AI is not configured.

### 6.2 Core Package Files

### `ats/__init__.py` - Package Marker

This file simply marks `ats` as a Python package and provides a minimal package description. It has no business logic, but it helps organize the project as an importable module.

### `ats/config.py` - Centralized Runtime Configuration

This file defines the `Settings` dataclass and the `get_settings()` accessor. It is the configuration center of the application.

Its responsibilities include:

- loading environment variables
- storing model names and provider details
- storing score weights and defaults
- checking whether AI feedback is actually available
- normalizing scoring weights so the overall formula remains stable

The use of a cached settings loader is helpful because configuration is created once and reused across the application.

### `ats/constants.py` - Shared Domain Constants

This file stores reusable constant values used during parsing and validation.

It includes:

- a large `COMMON_SKILLS` set for keyword-based skill matching
- `DEGREE_KEYWORDS` for education detection
- `SUPPORTED_EXTENSIONS` for file validation

Keeping these values outside the parser improves maintainability because domain dictionaries can evolve without changing core parsing logic.

### `ats/schemas.py` - Data Models And System Contracts

This file defines the main Pydantic models used throughout the project.

It introduces structured objects for:

- resume profiles
- job description profiles
- score breakdowns
- AI feedback
- single screening results
- batch screening responses

This file is extremely important architecturally because it gives the system a stable data contract between services, UI, and API layers.

### `ats/utils.py` - Small Shared Helper Functions

This file contains small reusable functions that support multiple parts of the system.

Its helpers are focused on:

- text cleanup
- score clamping
- safe keyword matching
- extracting JSON objects from model responses

These functions are intentionally generic and low level. They reduce duplication and keep higher-level services easier to read.

### 6.3 Service Layer Files

### `ats/services/__init__.py` - Service Package Marker

This file identifies `services` as a package and provides a short descriptive string. It has no operational logic but supports clean modular organization.

### `ats/services/extractor.py` - Resume Text Extraction

This file handles raw file reading and text extraction. Its central class, `ResumeTextExtractor`, works as the gateway from uploaded binary files to plain text.

The implementation is designed with graceful fallbacks:

- PDF extraction first tries `pdfplumber`
- if that is unavailable or fails, it falls back to `PyPDF2`
- DOCX extraction uses `python-docx`
- TXT files are decoded directly

After extraction, the text is normalized and validated to ensure the rest of the pipeline receives usable content.

This file is important because all later parsing and scoring depend on having clean, extractable text.

### `ats/services/parser.py` - Resume And Job Description Parsing

This file transforms raw text into structured profiles. It is one of the most important intelligence layers in the project.

The parser uses spaCy when available, but it also includes a blank-model fallback so the system still works even if the preferred NLP model is missing. That makes the application more resilient in different runtime environments.

Its responsibilities include:

- extracting contact information with regular expressions
- identifying names using named-entity recognition with fallback heuristics
- matching known skills from the shared constants list
- detecting education markers
- estimating experience from year-based patterns
- generating short highlights from sentences or lines
- building keyword lists for job descriptions

This file is where unstructured documents become structured business data.

### `ats/services/scorer.py` - Matching And Ranking Logic

This file calculates how well a resume matches a job description. It combines semantic and rule-based scoring into one interpretable result.

The scoring strategy is layered:

- semantic matching uses `sentence-transformers` when available
- if that model cannot load, the system falls back to TF-IDF cosine similarity
- skill matching checks overlap between extracted resume skills and required job skills
- experience matching compares extracted years against the minimum expectation
- education matching checks degree overlap and uses a reduced fallback score when education is unclear

The final score is a weighted combination controlled by `config.py`. This makes the system adjustable without requiring changes to the scoring code itself.

### `ats/services/feedback.py` - AI And Heuristic Feedback Generation

This file produces the qualitative explanation layer of the ATS system. While scoring tells how much a resume matches, this service explains why.

The design supports two feedback modes:

- AI-generated feedback through OpenAI or Gemini
- heuristic fallback feedback when no provider is configured or an API call fails

The file contains a system prompt that forces a structured JSON response, a parser that converts the returned content into the `AIFeedback` schema, and a heuristic engine that builds practical recommendations from match scores, missing skills, education gaps, and experience mismatch.

This file gives the project a more recruiter-friendly and candidate-friendly output instead of only numerical scoring.

### `ats/services/screening.py` - Central Workflow Orchestrator

This file is the backbone of the project. `ScreeningService` coordinates all the lower-level services and exposes the core use cases of the application.

Its main jobs are:

- validating uploaded file size
- parsing the job description once
- extracting resume text
- invoking the parser and scorer
- building final result objects
- running AI feedback when requested
- processing ZIP archives in batch mode
- sorting and ranking candidates
- converting results into a DataFrame for UI export and visualization

This file is the clearest representation of the project's business workflow because it connects extraction, parsing, scoring, and feedback into one end-to-end pipeline.

## 7. How The Files Work Together

The system follows a clean dependency direction:

- `app.py` and `api.py` depend on `ScreeningService`
- `ScreeningService` depends on extractor, parser, scorer, and feedback services
- services depend on shared configuration, constants, schemas, and utility helpers

This means the outer layers depend on the inner logic, but the core logic is not tightly coupled to a specific interface. Because of that, the same backend behavior can serve both the UI and API without duplication.

## 8. Design Strengths Of The Current Implementation

The codebase has several strong implementation characteristics:

- clear separation between interface code and business logic
- reusable service-oriented backend structure
- fallback mechanisms for NLP, semantic scoring, and AI feedback
- structured Pydantic models that make data flow explicit
- support for both single and batch resume screening
- configurable scoring behavior through environment variables

These choices make the project practical for real-world use and easier to extend.

## 9. Conclusion

The ATS project is implemented as a layered resume-screening platform with two entry points and one shared backend pipeline. The design centers around `ScreeningService`, which orchestrates text extraction, profile parsing, score calculation, and feedback generation.

From a code understanding perspective, the most important thing is not any single file in isolation, but the way responsibilities are split:

- interface files collect input and show output
- shared package files define configuration and data structures
- service files perform the actual ATS processing

Because of that separation, the project is easy to read, maintain, and scale. A new developer can understand the project fastest by first reading `app.py` or `api.py`, then `screening.py`, and then the supporting service files in the order of extractor, parser, scorer, and feedback.
