Welcome to the workshop-2017 wiki!

*Tutorial developers*: All tutorials will assume participants have an open Jupyter Notebook server. A Jupyterhub will be set up for those who cannot / choose not to set up a personal server on their laptops. Thus, you can assume all users have access to an isolated filesystem with Linux terminal (via the Jupyter interface) and Notebooks using a Python 3 kernel with Python packages (pymatgen, fireworks, etc.) and MongoDB pre-installed. Indicate in your tutorial's wiki page any dependencies so we can ensure our served Docker images have them pre-installed.

*Tutorial structure*: Each (1hr 15min) tutorial should be made up of "episodes" that are 10-30 minutes long, *including* 5-10 minutes for one or more exercises.<sup>[1](#swc-lesson-design)</sup> 

# Agenda

&dagger; Primary instructor / content developer <br>
&Dagger; Secondary instructor / content developer

The "primary" instructor is responsible for the section, and the "secondary" person is responsible to the primary, i.e. so the primary doesn't feel overwhelmed and can expect to be able to reach out to someone specific for help if desired.

## Wed morning
**Donny**&dagger;, and **Joey**&dagger; lead [Python/Jupyter primer](Python-Jupyter-Primer) (optional for participants)
- 09:30-10:15 Basics of the Jupyter Notebook, running Python, basic data types
- 10:15-10:45 Control flow
- 10:45-11:05 Libraries
- 11:05-11:20 break
- 11:20-11:55 Writing Functions
- 11:55-12:30 Dictionaries

## Thu morning
- 09:30-09:45 [Intro](S0-Intro)
  - **Kristin**&dagger; gives welcome, overview of MP and of agenda for next two days
- 09:45-11:00 [Web site](S1-Website)
  - **Donny**&dagger;, **Miao**&Dagger; Web site - walk through apps and material detail pages
  - exercises: ...
- 11:00-11:15 coffee break
- 11:15-12:30 [Pymatgen core use](S2-Pymatgen-core)
  - **Joey**&dagger;, **Matt**&Dagger; Pymatgen core use – going over useful functionality
  - exercises: ...
- 12:30-13:30 lunch

## Thu afternoon
- 13:30-13:45 catch-up/debugging
- 13:45-15:00 [API use](S3-API-use)
  - **John**&dagger;, **Donny**&Dagger; intro MPRester methods, query() syntax, mapidoc repo
  - exercises: ...
- 15:00-15:15 coffee
- 15:15-16:30 [Pymatgen adventures](S4-Pymatgen-adventures)
  - **Shyam**&dagger;, **Joey**&Dagger; Pymatgen adventures - case studies, use of MP API
  - exercises: ...

## Fri morning
- 09:30-09:45 intro
- 09:45-11:00 [Software tools for calculating materials properties in high-throughput](S5-Workflows-intro)
  - **Anubhav**&dagger;, **Shyam**&Dagger; Automatic workflows (Atomate) – a standard libary
  - exercises: ... (monitoring, debugging)
- 11:00-11:15 coffee break
- 11:15-12:30 [Workflow walk through](S6-walk-through)
  - **Kiran**&dagger;, **Anubhav**&Dagger; Atomate deep dive - case studies
  - exercises: ...
- 12:30-13:30 lunch

## Fri afternoon
- 13:30-13:45 catch-up/debugging
- 13:45-15:00 [Contributing data to MP](S7-Contributing)
  - **Patrick**&dagger;, **Mackensie**&Dagger; introduce MPContribs
  - exercises: ...
- 15:00-15:15 coffee
- 15:15-16:30 [Free play](S8-Freeplay)
  - **Matt**&dagger;, **Kiran**&Dagger; Integrative case studies based on participant feedback
  - exercises: ...

# References
<a name="swc-lesson-design">1</a>: Software Carpentry lesson [organization](http://swcarpentry.github.io/lesson-example/03-organization/), [design](http://swcarpentry.github.io/lesson-example/01-design/).
