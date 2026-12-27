# Recent-anime-release-app

A dark-themed Tkinter desktop application that scrapes recently updated anime releases from HiAnime, fetches cover art asynchronously from the Kitsu API, and opens selected episodes in Opera.

---

## Use Case & How It Works

Keeping track of newly updated anime episodes usually requires refreshing a streaming site and clicking through listings. `anime_notification2.py` provides a lightweight desktop viewer that aggregates the latest updates into a scrollable card feed:

1. **Scrape Recent Releases (`fetch_recent_anime`)**: Sends an HTTP `GET` request to `https://hianime.to/recently-updated` and parses `div.film-detail` elements with `BeautifulSoup` to extract each anime's title, release time (`span.fdi-item`), and relative episode path.
2. **Display & Filter (`show_gui`, `AnimeCard`)**: Renders up to 30 entries inside a scrollable `1000x800` Tkinter canvas (`#1A1B26` background, `#1F2937` cards, `#88CCCA` accents). Users can filter the feed by title substring with **Search** or reload the list with **Refresh**.
3. **Async Poster Loading (`PosterFetcher`)**: A background `asyncio` event loop running on a daemon `threading.Thread` cleans each title (stripping episode, season, part, bracketed, and colon suffixes), queries `https://kitsu.io/api/edge/anime?filter[text]=...&page[limit]=1` via `aiohttp`, caches the poster URL in memory, and resizes/center-crops the image to `140x200` with `Pillow`.
4. **Launch in Browser (`open_in_opera`)**: Clicking **Watch Now** on any card resolves the full `https://hianime.to` URL and opens it in Opera via `subprocess.run`.

---

## Architecture & Visuals

![Architecture](docs/architecture.svg)

```mermaid
flowchart LR
    A[HiAnime\nrecently-updated] -->|requests + BeautifulSoup| B[fetch_recent_anime]
    B -->|top 30 items| C[Tkinter GUI\nAnimeCard Feed]
    C -->|clean_title + async task| D[PosterFetcher]
    D -->|aiohttp + cache| E[Kitsu REST API]
    E -->|posterImage.medium + Pillow| C
    C -->|Watch Now click| F[open_in_opera]
    F -->|subprocess.run| G[Opera Browser]
```

---

## Tech Stack

- **Language**: Python 3
- **GUI**: `tkinter`, `tkinter.ttk` (standard library)
- **HTTP & Scraping**: `requests`, `beautifulsoup4`, `aiohttp`
- **Image Processing**: `Pillow` (`PIL.Image`, `PIL.ImageTk`)
- **Concurrency & System**: `asyncio`, `threading`, `subprocess`, `re`, `urllib.parse` (standard library)

---

## Repository Structure

```text
Recent-anime-release-app/
├── anime_notification2.py   # Main Tkinter GUI, HiAnime scraper, Kitsu async poster fetcher, Opera launcher
├── docs/
│   └── architecture.svg     # Component & data-flow diagram
└── README.md                # Project documentation
```

---

## Setup & Usage

### 1. Prerequisites
- **Python 3.x** (with `tkinter` support; included in standard Windows/macOS installers, or install `python3-tk` on Linux)
- **Opera Browser** (used by `open_in_opera` to launch episode links)

### 2. Install Dependencies

```bash
git clone https://github.com/Royson-salis-18/Recent-anime-release-app.git
cd Recent-anime-release-app
pip install requests beautifulsoup4 aiohttp pillow
```

### 3. Configure Browser Path (If Needed)

In [`anime_notification2.py`](anime_notification2.py), `open_in_opera()` currently points to a Windows Opera executable path:

```python
opera_path = r"C:\Users\royso\AppData\Local\Programs\Opera\opera.exe"
```

Update `opera_path` to match your local Opera installation (or another browser executable) before running.

### 4. Run the Application

```bash
python anime_notification2.py
```

---

## Contact

- **Author**: Royson Salis
- **Email**: roysonsalis2005@gmail.com
