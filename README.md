# Figure Thread

Connect a question to the smallest useful pair of figure captions and paragraphs in a paper.

[Open Figure Thread](https://winterlabs.srv1165436.hstgr.cloud/figure-thread/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/figure-thread/watch.html) · [Read the project notes](projects/figure-thread/README.md)

[![Figure Thread film poster](projects/figure-thread/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/figure-thread/watch.html)

Built for [SciVQA 2027 · Evidence Retrieval](https://nfdi4ds.github.io/nslp-sdp-2027/docs/scivqa_shared_task.html). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/figure-thread/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/figure-thread/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py figure-thread
```

To test the hosted app and film playback, run `python test/flows.py figure-thread --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/figure-thread/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/13cacecd8fa3fef98d2916a39995440928a303d0/projects/figure-thread/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/13cacecd8fa3fef98d2916a39995440928a303d0/motion/figure-thread) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/figure-thread.mp4). The film’s SHA-256 digest is `077440a0ec33054dce609bbac225ad04e766ae6a207f2238399a02c9d3474991`.
