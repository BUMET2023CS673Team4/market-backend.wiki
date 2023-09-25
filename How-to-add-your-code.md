# How to add your code

---

This page briefly introduce how to add your own code to this repository.

## Prerequisite

This project aims to run on `Ubuntu-20.04`, using `Python 3.9` and `Django 4.1.11`. All tests run against this version, so it is recommended to have the exact version on your development environment.

## Setup

1. Have a proper `git` installation, and clone the repository.
1. [Recommended] Create a virtual environment for the repository using `python -m venv env/`. Activate it by `source ./env/bin/activate`.
1. Run `pip install -r requirements.txt` to install required packages.

## Adding code

1. Since the main branch is protected, please create your own branch for your new fashion code. It is also recommended to name your branch as `your_name/feature_name`, as it has better visibility.
1. Please add your code under `fleaapi/` folder. The API function signature is usually `def function_name(request: HttpRequest) -> HttpResponse:`. Please refer to the `fleaapi/helloworld` API code for more details. Be sure to add the URL path to `fleaapi/urls.py`.
1. Please include some tests alongside with your code. The plan is to use `pytest` as test runner, so please name your test files as `filename_test.py`. If you want to manually test your API, please use `./rund.sh runserver` to start a debug server, and use your favorite HTTP client to test the API.
1. [Will integrate with git hook later] Before pushing the code, please lint the code by running `black fleaapi`. This will format the code to a consistent style, which help other members to read your code.
1. Please open a pull request when you are ready to merge your code into main branch, and get someone to review your code.
1. The tests, styles and reviews are not required at the moment, as our top priority is to have a working web app, but they do really help us maintain the code quality.
1. If a additional package is needed, please remember to add the package name and the version to `requirements.txt` after installing it in your local development environment, otherwise the cloud server will fail.

## Merging code

Most of time we will merge code from main branch, but please remember your local main branch may not be updated with the online one. Here are a few steps on how to do a merge without breaking things.

1. Run `git fetch` in your own feature branch.
1. Run `git merge origin/main` to merge all code
1. [Sometimes] Resolve all merge conflicts, and run `git commit` to finish the merge.
1. [Alternative&Advanced] Run `git rebase -i origin/main` to pick some of your commits, and try adding these commits to the git log as if the branch is newly forked from main branch.

Please let the team know if you have trouble with the merge, or have any questions!
