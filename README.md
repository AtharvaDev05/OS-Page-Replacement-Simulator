# OS Page Replacement Algorithm Simulator

An interactive web application that visualizes classic **page replacement algorithms** from operating systems. Step through a reference string frame-by-frame, watch memory updates in real time, and compare how FIFO, LRU, Optimal, and MRU behave under the same workload.

Built with vanilla HTML, CSS, and JavaScript on the frontend, and a lightweight Express server for local hosting.

---

## Features

- **Four algorithms:** FIFO, LRU, Optimal (OPT), and MRU
- **Step-by-step animation** with adjustable speed (0.5x–3x)
- **Live stats:** current page, page faults, and hit/miss indicators
- **Color-coded frames:** hits, replacements, new pages, and faults
- **Built-in reference:** editable reference string and frame count (1–10)
- **Educational tabs:** pros, cons, and explanations for each algorithm
- **Responsive UI** with a modern dashboard layout

---

## Demo

1. Enter a reference string, e.g. `1 3 0 3 5 6 3`
2. Set frames to `3`
3. Pick an algorithm and click **Run Simulation**

---

## Algorithms

| Algorithm | Policy |
|-----------|--------|
| **FIFO** | Replace the page that has been in memory the longest |
| **LRU** | Replace the page that was used least recently |
| **Optimal** | Replace the page that will not be used for the longest time in the future (theoretical benchmark) |
| **MRU** | Replace the most recently used page |

---

## Prerequisites

- [Node.js](https://nodejs.org/) (v16 or newer recommended)
- npm (included with Node.js)
- A GitHub account (for publishing the repo)

---

## Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/os-page-replacement-simulator.git
cd os-page-replacement-simulator

# Install dependencies
npm install
```

---

## Usage

```bash
# Start the server
npm start

# Or run with auto-reload during development
npm run dev
```

Open your browser at **http://localhost:3001**

### Quick walkthrough

1. Enter a **reference string** — page numbers or letters separated by spaces (e.g. `7 0 1 2 0 3 0 4`)
2. Set the **number of frames** (1–10)
3. Choose an **algorithm**
4. Adjust **animation speed** if needed
5. Click **Run Simulation**
6. Use **Pause** / **Resume** and **Reset** as needed

---

## Project Structure

```
os_page_algo_final/
├── server.js              # Express static file server
├── package.json
├── public/
│   ├── index.html         # Main UI
│   ├── css/
│   │   └── styles.css     # Layout and animations
│   └── js/
│       └── main.js        # Simulation logic and algorithms
└── README.md
```

---

## Tech Stack

| Layer | Technologies |
|-------|----------------|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express |
| Tooling | nodemon (dev) |

---

## Example Reference Strings

| String | Frames | Good for testing |
|--------|--------|------------------|
| `1 3 0 3 5 6 3` | 3 | Classic textbook example |
| `7 0 1 2 0 3 0 4` | 3 | FIFO vs LRU comparison |
| `A B C D A B E F` | 4 | Letter-based input |

---

## Background

This project is a web port of a Python/Tkinter page replacement simulator, redesigned with animations and an educational UI for OS coursework and self-study.

---

## License

This project is open source. Feel free to use and modify it for learning purposes.
