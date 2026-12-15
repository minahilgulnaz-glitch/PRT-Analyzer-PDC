# PRT-Analyzer-PDC

Parallel Ray Tracer and performance analyzer, built in Google Colab for the Parallel and Distributed Computing (PDC) lab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minahilgulnaz-glitch/PRT-Analyzer-PDC/blob/main/NOTEBOOK_NAME.ipynb)

## About

A ray tracer renders an image by tracing a ray for every pixel. Each pixel is independent, so the work can be shared across many workers. This project renders the same scene serially and in parallel, then measures how much faster the parallel version really is.

## What it does

- Renders a scene with a ray tracer: [scene details, e.g. spheres, lights, image size]
- Runs a serial version and a parallel version: [method, e.g. multiprocessing / threads]
- Measures execution time for different numbers of workers
- Calculates speedup and efficiency, and shows them as charts

## Performance metrics

- **Speedup** = T(1) / T(p), where T(1) is the serial time and T(p) the time with p workers
- **Efficiency** = Speedup / p

## How to run

1. Click the **Open In Colab** badge above.
2. Choose **Runtime → Run all**.
3. The rendered image, timing table and charts appear below the cells.

## Results

| Workers | Time (s) | Speedup | Efficiency |
| --- | --- | --- | --- |
| 1 | [ ] | 1.00 | 1.00 |
| 2 | [ ] | [ ] | [ ] |
| 4 | [ ] | [ ] | [ ] |

[One or two lines on what you observed, e.g. why speedup is less than ideal.]

## Team

- Minahil Gulnaz
- Tayyaba Amjad

Course: Parallel and Distributed Computing (CS-426L)
