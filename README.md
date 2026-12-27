# Production scheduling

<a href="https://aradyaacovi.github.io/#p-schedule"><img src="docs/cover.png" width="100%" alt="Production scheduling: the total penalty goes from 250 to 207 after the search"></a>

One machine, ten jobs, each with a due date. Finishing early costs storage and finishing late costs a penalty. This program looks for the order and the start times that keep the total cost low.

<a href="https://aradyaacovi.github.io/#p-schedule"><img src="docs/button-try.png" height="40" alt="Try it in the browser"></a>

[![CI](https://github.com/aradyaacovi/production-scheduling-optimization/actions/workflows/ci.yml/badge.svg)](https://github.com/aradyaacovi/production-scheduling-optimization/actions/workflows/ci.yml)

## My part

A course project in production planning, done by two people. I:

- defined the problem and the requirements with my teammate
- tested the program and validated its results
- processed and checked the input and output data, including with pandas

Cursor wrote the code from our requirements, and Claude helped check it and find bugs. I did not write the genetic algorithm from scratch.

## The result

![The schedule in the input order, with penalty 250, and after the search, with penalty 207](docs/gantt_comparison.png)

On the example in this repository, the total penalty went from **250** in the order given to **207** after a 100-second search, 17% lower. Bars are jobs and triangles are due dates. The gaps are deliberate: sometimes waiting is cheaper than finishing early.

## How it works

There are two decisions, and each gets the tool that suits it.

1. **In what order should the jobs run?** Ten jobs have 3,628,800 possible orders, so a genetic algorithm searches for a good one.
2. **For a given order, when should each job start?** A linear program finds the best start times, including idle time.

The penalty from the second step is the score that guides the first.

## What it can't promise

- The search does not guarantee the best possible schedule, and results change between runs. On some inputs it did not improve on the original order within the time limit.
- It was not compared with an exact method or with another heuristic.
- It handles one machine, with no setup times.

## Run it

You need Python 3.11 or newer. File names go without `.xlsx`.

```bash
pip install -r requirements.txt
```

```bash
python scheduling_cli.py --input examples/Input_Data_File_1_Example --output my_result
```

The program reads the jobs from Excel and writes the schedule back to Excel. It runs for the time limit set in the input file, 100 seconds in the example.

## Read more

- [Technical details](docs/TECHNICAL.md): the model, the algorithm, file formats, benchmark and tests
- [Example input and results](examples)

[MIT license](LICENSE). The course assignment, its input files and the problem definition belong to the course.
