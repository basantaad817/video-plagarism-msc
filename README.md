# Video Plagiarism & Similarity Detection Engine

A high-performance, general-purpose video similarity and visual plagiarism detection application. Add reference videos to a persistent library, compare new videos against the entire library, and inspect frame-by-frame visual evidence with time-aligned sequence matching.

---

## Key Features

- **Supabase Cloud + SQLite Dual Backend:** Video files are stored in Supabase Storage (`Plagarism` bucket), and video metadata and 1,280-dimension frame feature vectors are persisted directly in **Supabase PostgreSQL** (`video_references` table), with automatic zero-config **SQLite** (`data/library.db`) local fallback. No file-based JSON catalogs.
- **Two-Phase Staging & Confirmation:** Adding a video to the library first compares it against existing references, highlights any matching segments and frame similarities, and requires user confirmation before committing the reference to the library.
- **Monotonic Frame Alignment:** Rather than naive nearest-neighbor frame counting, it uses temporal sequence alignment to find true contiguous copied intervals even under speed variations, edits, or re-encodings.
- **Visual Evidence Lightbox & Players:** Interactive modal previews show high-resolution side-by-side frame comparisons with similarity scores and direct in-browser video playback at the exact matching timestamps.
- **Model Encoders:** Uses `EfficientNetV2B0` by default for a balanced visual descriptor and supports `MobileNetV2` as a faster, smaller-weight alternative. Both use TensorFlow/Keras ImageNet weights and emit normalized frame vectors for cosine comparison.
- **Configurable Upload Limits:** Configured for 50 MB uploads and up to 30 minutes (1,800s) duration by default.

---

## Quick Start (Installation & Setup)

### 1. Prerequisites
- Python 3.10 or 3.11 (Python 3.11 recommended for TensorFlow wheels).
- (Optional) FFmpeg installed on system PATH.

### 2. Setup Virtual Environment

**On Windows (PowerShell):**
```powershell
# Create virtual environment
python -m venv .venv

# Activate virtual environment
.\.venv\Scripts\Activate.ps1

# Install required dependencies
pip install -r requirements.txt
```

**On Linux / macOS (Bash):**
```bash
# Create virtual environment
python3 -m venv .venv

# Activate virtual environment
source .venv/bin/activate

# Install required dependencies
pip install -r requirements.txt
```

---

### 3. Environment Configuration (`.env`)

The project comes pre-bundled with `.env`. If creating from scratch or modifying credentials, ensure your `.env` contains:

```env
HOST=127.0.0.1
PORT=8000
DATA_DIR=./data
REFERENCE_DIR=./data/videos
MAX_UPLOAD_MB=50
MAX_VIDEO_SECONDS=1800
SAMPLE_FPS=1
MAX_FRAMES=1800
TOP_K=5
MATCH_THRESHOLD=0.78
MIN_MATCH_SECONDS=2.0
MODEL_ENCODER=efficientnetv2b0
CORS_ORIGINS=http://localhost:8000

# Supabase Storage & Database Configuration
SUPABASE_URL=https://ahttiocitcjcahjzbhbd.supabase.co
SUPABASE_BUCKET=Plagarism
SUPABASE_SERVICE_ROLE_KEY=your-server-only-secret
SUPABASE_FALLBACK_LOCAL=false
```

---

### 4. Supabase PostgreSQL Table Setup (If using a new Supabase Project)

If setting up on a new Supabase project, run the following SQL snippet in your **Supabase Dashboard $\rightarrow$ SQL Editor**:

```sql
CREATE TABLE IF NOT EXISTS public.video_references (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    object_key TEXT NOT NULL,
    storage_backend TEXT DEFAULT 'supabase',
    duration FLOAT8 NOT NULL,
    width INT4,
    height INT4,
    frame_count INT4 NOT NULL,
    model TEXT NOT NULL,
    frames JSONB NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Enable Row Level Security and allow access
ALTER TABLE public.video_references ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Allow public all" ON public.video_references FOR ALL USING (true) WITH CHECK (true);
```

*Note: If Supabase PostgreSQL is not connected, the app automatically and transparently falls back to local SQLite (`data/library.db`).*

---

### 5. Run the Application

```powershell
python app.py
```

Open your browser and navigate to:
**[http://localhost:8000](http://localhost:8000)**

---

## Application Workflow

1. **Compare a Video:** Upload any `.mp4`, `.mov`, `.avi`, or `.webm` (up to 50 MB) in the **Compare** tab to check it against all existing references in your library.
2. **Review Aligned Evidence:**
   - Inspect overall similarity percentage and color-coded match status.
   - View matching segment time ranges (e.g. `Query 00:05 - 00:12` $\leftrightarrow$ `Source 00:00 - 00:07`).
   - Click any frame thumbnail to inspect the full-resolution comparison lightbox.
   - Click **VIDEO ▶** or **SOURCE ▶** to play the videos directly from the matching timestamp.
3. **Add to Library:**
   - Upload a video under **Add to library**.
   - The engine automatically checks the video against existing references.
   - Review candidate matches, then click **"Confirm & Add to Library"** to commit the video and its embeddings to Supabase Storage and PostgreSQL.
4. **Manage References:**
   - View your current library references in the right sidebar.
   - Click the play icon on any reference to stream it from Supabase.
   - Remove individual references or use **"Clear all"** to reset the library.

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Service health, encoder info, storage backend, and database engine |
| `GET` | `/api/library` | Retrieves public reference list (lightweight, without frame vectors) |
| `GET` | `/api/library/<id>/video` | Streams or redirects to the reference video (Supabase CDN or local) |
| `POST` | `/api/library/compare-add` | Multipart upload: compares query video against library and stages reference |
| `POST` | `/api/library/confirm` | JSON payload `{"stagingToken": "..."}`: commits staged video to database & storage |
| `DELETE` | `/api/library/<id>` | Deletes reference from database and object storage |
| `POST` | `/api/library/clear` | Removes all references from database and storage |
| `POST` | `/api/compare` | Direct comparison against reference library without adding |

---

## Architecture & Technical Details

- **Embeddings:** Extracted at 1 sample per second (`SAMPLE_FPS=1`) using convolutional neural networks (EfficientNetV2B0), normalized to unit length.
- **Pairwise Alignment:** Computes cosine similarity matrix $S_{ij} = q_i \cdot r_j$ and extracts continuous monotonic matching chains where frame similarities exceed threshold ($0.78$) over a minimum duration ($2.0\text{ s}$).
- **Database Indexing:** SQLite WAL mode and Supabase PostgreSQL JSONB indexing ensure single-row atomic operations with sub-millisecond retrieval times.
