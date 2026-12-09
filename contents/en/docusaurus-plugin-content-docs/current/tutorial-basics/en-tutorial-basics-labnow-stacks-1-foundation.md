---
sidebar_position: 11
id: labnow-stacks-1-foundation
slug: /tutorial-basics/labnow-stacks-1-foundation
---
# LabNow Stacks - Foundation

The [Lab Foundation build workflow](https://github.com/LabNow-ai/lab-foundation/blob/main/.github/workflows/build-docker.yml) defines these standard images. GPU-enabled images are documented separately in [GPU stacks](en-tutorial-basics-labnow-stacks-2-gpu).

## Base and language images

| Image                                      | Workflow-defined contents                                                          |
| :----------------------------------------- | :--------------------------------------------------------------------------------- |
| `atom`                                     | Ubuntu-based foundation image with basic utilities.                                |
| `base`                                     | Common OS utilities and Python 3.13; the workflow aliases `python-3.13` as `base`. |
| `python-3.7`, `python-3.13`, `python-3.14` | Base images for the listed Python versions.                                        |
| `node`, `bun`                              | Node.js and Bun environments.                                                      |
| `jdk`                                      | Java image; built from JDK 8, 17, 25, and 27, with JDK 17 aliased as `jdk`.        |
| `go`, `go-stack`                           | Go environment; `go-stack` also includes the base Node.js profile.                 |
| `julia`, `rust`                            | Julia and Rust environments.                                                       |

## Standard software stacks

| Image                | Build profiles and notes                                                                                                                                        |
| :------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `core`               | Broad Python, R, Node.js, Java, and LaTeX profiles, including Python data science, database, NLP, computer vision, chemistry, TensorFlow, and PyTorch profiles. |
| `py-data`            | Python data-science, MKL, and database profiles.                                                                                                                |
| `py-chem`            | Python data-science, MKL, chemistry, and PyTorch profiles.                                                                                                      |
| `py-std`             | Python data-science, MKL, database, NLP, computer-vision, and chemistry profiles.                                                                               |
| `py-jdk`             | Python standard profile plus Java.                                                                                                                              |
| `r-base`, `r-std`    | Minimal R profile; or R base and data-science profiles with Java for `r-std`.                                                                                   |
| `data-science-stack` | Python base and database, R base and data science, Node.js, and Julia.                                                                                          |
| `full-stack`         | Python base and database, R base and data science, Node.js, Java with Maven, Julia, Go, and Rust.                                                               |

The workflow publishes to the registry configured by `REGISTRY_DST` (default: `quay.io`). Its image definitions and build profiles may change; see the linked workflow for the current source of truth.
