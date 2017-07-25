Welcome to the workshop-2017 wiki!

*Tutorial developers*: All tutorials will assume participants have an open Jupyter Notebook server. A Jupyterhub will be set up for those who cannot / choose not to set up a personal server on their laptops. Thus, you can assume all users have access to an isolated filesystem with Linux terminal (via the Jupyter interface) and Notebooks using a Python 3 kernel with Python packages (pymatgen, fireworks, etc.) and MongoDB pre-installed. Indicate in your tutorial's wiki page any dependencies so we can ensure our served Docker images have them pre-installed.

*Tutorial structure*: Each (1hr 15min) tutorial should be made up of "episodes" that are 10-30 minutes long, *including* 5-10 minutes for one or more exercises.<sup>[1](#swc-lesson-design)</sup> 

# Agenda

&dagger; Primary instructor / content developer <br>
&Dagger; Secondary instructor / content developer

The "primary" instructor is responsible for the section, and the "secondary" person is responsible to the primary, i.e. so the primary doesn't feel overwhelmed and can expect to be able to reach out to someone specific for help if desired.

## Thu morning
- 09:30-09:45 [Intro](S0 Intro)
  - **Kristin**&dagger; gives welcome, overview of MP and of agenda for next two days
- 09:45-11:00 [Web site](S1 Web site)
  - **Donny**&dagger;, **Miao**&Dagger; walk through selection of apps and material detail pages
  - exercises: ...
- 11:00-11:15 coffee break
- 11:15-12:30 [API use](S2 API use)
  - **Donny**&dagger;, **Patrick**&Dagger; intro MPRester methods, query() syntax, mapidoc repo
  - exercises: ...
- 12:30-13:30 lunch

## Thu afternoon
- 13:30-13:45 catch-up/debugging
- 13:45-15:00 [Pymatgen core use](S3 Pymatgen core use)
  - **Joey**&dagger;, **Murat**&Dagger; go over useful pmg functionality with example structures
  - exercises: ...
- 15:00-15:15 coffee
- 15:15-16:30 [A manual workflow](S4 A Manual workflow)
  - **Shyam**&dagger;, **Joey**&Dagger; walk through a manual workflow.
  - exercises: ...

## Fri morning
- 09:30-09:45 intro
- 09:45-11:00 [Automating workflows (Fireworks)](S5 FireWorks)
  - **Murat**&dagger;, **Shyam**&Dagger; automate previous manual workflow(s) with FireWorks
  - exercises: ... (monitoring, debugging)
- 11:00-11:15 coffee break
- 11:15-12:30 [Reusing workflows (MatMethods)](S6 MatMethods)
  - **Kiran**&dagger;, **Murat**&Dagger; introduce a framework for composing/reusing workflows
  - exercises: ...
- 12:30-13:30 lunch

## Fri afternoon
- 13:30-13:45 catch-up/debugging
- 13:45-15:00 [Querying your data (MongoDB)](S7 MongoDB)
  - **Shyue**&dagger;, **Donny**&Dagger; review mongo syntax and interfaces (pymongo, pymatgen-db, flamyngo)
  - exercises: ...
- 15:00-15:15 coffee
- 15:15-16:30 [Contributing data to MP](S4 Contributing)
  - **Patrick**&dagger;, **Donny**&Dagger; introduce MPContribs
  - exercises: ...

# References
<a name="swc-lesson-design">1</a>: Software Carpentry lesson [organization](http://swcarpentry.github.io/lesson-example/03-organization/), [design](http://swcarpentry.github.io/lesson-example/01-design/).
