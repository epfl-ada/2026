# ADA Final Exam

This folder contains the final exam for Applied Data Analysis (CS-401).

The exam takes place on **Tuesday, January 12th, 2027, from 15:15 to 18:15**, and accounts for 60% of the final grade. It has two parts:

| Part | Points | Time | Format |
|---|---|---|---|
| Written part (MCQ) | 30 | 15:15 to 16:15 | On paper, one A4 cheat sheet allowed |
| Coding part | 30 | 16:15 to 18:15 (submission open until 18:30) | Jupyter notebook on your own laptop |

The questions and the data for the coding part will be made available here at 16:15 on the day of the exam.

All the logistical details, rules, and guidelines for the exam are stated below. To iron out the critical logistics (setting up the environment, the rules, and submitting your notebook), we ask each of you to complete a dry run before the exam. See the [dry-run instructions](#dry-run-instructions) at the bottom of this document.

## Environment

We have prepared a Python environment in [requirements.txt](requirements.txt) with all the packages you might need for the exam. Set it up, then check that it works by running all the cells of [exam_dryrun.ipynb](exam_dryrun.ipynb).

There is no fixed Python version: any version works as long as this environment installs and the dry-run notebook runs without errors. We tested Python 3.10 to 3.14.

With `uv`:

```bash
uv venv --python 3.13        # or any other Python version that works for you
source .venv/bin/activate    # on Windows: .venv\Scripts\activate
uv pip install -r requirements.txt
jupyter lab
```

With `conda`:

```bash
conda create -n ada-exam python=3.13
conda activate ada-exam
pip install -r requirements.txt
jupyter lab
```

*Note 1: Not all packages will be needed for the exam, but we have included them for your convenience.*

*Note 2: No additional packages are needed to solve the exam.*

We strongly recommend that you set up this environment and use it for the exam. We will not be able to help with installation or package issues during the exam.

## Timeline

**Exam date:** Tuesday, January 12th, 2027

**Written part (MCQ):** 15:15 to 16:15 (CET)
- 20 questions worth 5 marks each (100 marks in total, scaled to 30 points). Each question states whether it has a single correct answer or one or more correct answers. A question with one or more correct answers gives full marks only if you mark exactly the correct options, and 0 otherwise.
- You may bring one handwritten, double-sided A4 cheat sheet. No other material is allowed.
- Your laptop stays closed and in your bag during the written part.

**Coding part:** 16:15 to 18:15 (CET)
- You may open your laptop only once all MCQ sheets have been collected and the coding part has started.
- After 18:15 you have 15 more minutes, until 18:30, **only** to submit your notebook.

## Seats

The rooms and the seating plan will be published on Ed by Tuesday, January 5th, 2027, and put up on the doors of the exam rooms on the day of the exam.

## Submission

* Submit your solution as a single Jupyter notebook (`.ipynb` file) to [this Google form](TODO-exam-submission-form-link) (it will be activated on the day of the exam) before **18:30**. **Late submissions will not be accepted.**
* After submitting, you can correct typos in your name using the "Edit response" option, but the uploaded `.ipynb` file cannot be modified. To change the file, create a new submission using the "Submit another response" option.
* You can submit several times (using "Submit another response") before the deadline. We recommend that you submit a partial solution during the exam and then a final one before the deadline. We will only consider your **latest** submission before the deadline.
* For students **with** an EPFL SCIPER number:
   * Name your file "YourSCIPERNumber.ipynb". For example, if your SCIPER number is 123456, name your file `123456.ipynb`.
* For students **without** an EPFL SCIPER number:
   * Name your file (in *title case*) "YourFirstName_YourLastName.ipynb". For example, if your first name is Abc and your last name is Xyz, name your file `Abc_Xyz.ipynb`.
* Test the submission process with [the dry-run submission form](TODO-dry-run-form-link) to make sure that you can submit successfully.
* If you face an urgent issue with the submission process, send your notebook to `TODO-contact-email@epfl.ch`. This is a last resort only, and we will penalize students who use it without a valid reason.

**A few additional notes:**

- We won't grade your exam if the file is not named properly, so be extra careful about this.
- The Google form may automatically add the name on your EPFL account to your file name. Don't be alarmed if this happens; it's fine. For instance, if your name on your EPFL account is Abc Xyz and you upload `123456.ipynb`, it might be renamed to `123456 - Abc Xyz.ipynb`.
- Two-factor authentication might be required for Google accounts with EPFL email addresses. Make sure that you are logged in to your account in your browser before the exam starts, to avoid last-minute issues.
- We recommend that you submit the form with your EPFL account, but you can also use a personal Google account. In that case, make sure that your EPFL email address is filled in correctly in the form.
- You can choose the "Send me a copy of my responses" option in the form to receive an email confirmation of your submission. This is optional, but it is a useful backup confirmation.

## Dry-run Instructions

Complete the following steps before the exam for a smooth experience on the day:

1. Carefully read all the rules and instructions in this document.
2. Set up the [environment](#environment).
3. Run all the cells of `exam_dryrun.ipynb` in Jupyter with your environment activated. If everything works, the last code cell prints **"Dry run successful!"** without any errors.
4. Turn off all AI autocomplete in your editor (see [rule 5](#high-level-guidelines-and-rules)).
5. Make sure you can open the [Google document](TODO-announcements-doc-link) with the *"Announcements"* section. We will use it to share announcements during the exam.
6. Test the [submission](#submission) process by submitting your run `exam_dryrun.ipynb`, named as described above, with [the dry-run submission form](TODO-dry-run-form-link). Choose the "Send me a copy of my responses" option to receive an email confirmation.

## Questions During the Exam

During the exam, we will use this [Google document](TODO-announcements-doc-link) to post clarifications or corrections to the questions (live updates). Check it regularly for the latest updates.
To be efficient and fair, we will not reply to individual questions directly. Instead, we will address common questions in this document if they are relevant to a larger audience.

*Note: For sharing documents with more than 100 viewers, Google recommends publishing them to the Web (details [here](https://support.google.com/a/users/answer/9308870?hl=en)). As a consequence, your browser may not update the document in real time, so refresh the page each time you check it for updates.*

## High-level Guidelines and Rules

1. You cannot leave the room in the first and last 15 minutes.
2. Once seated, turn off your mobile phone and put it in your bag or on the front desk. Place your Camipro card on the desk.
3. You must be connected to the EPFL network for the whole exam. VPNs and hotspots are not allowed.
4. AI tools are not allowed: no ChatGPT, Copilot or other LLMs, and no other AI-powered tools that could give you a solution. We will monitor the network for unusual activity between 16:15 and 18:30.
5. Turn off all AI autocomplete in your editor before the exam, for example GitHub Copilot, Cursor Tab, and JupyterLab or VS Code AI completions.
6. The only search engine allowed is [DuckDuckGo No-AI](https://noai.duckduckgo.com/). You can open the pages you find with it, such as the official documentation and Stack Overflow. You can read Stack Overflow, but you cannot post questions on it.
7. You can use the course materials (lecture slides and lab notebooks) during the coding part.
8. This is not a homework assignment: no teamwork is allowed. Any communication with others (email, chat, forums, phone, etc.) is strictly forbidden.
9. You can use the Python standard library and the packages in [requirements.txt](requirements.txt).
10. Work on your own laptop. You can use [EPFL Noto](https://noto.epfl.ch), but it is your responsibility to make sure that the required packages (see [Environment](#environment)) are available there and that no AI features are turned on. Google Colab is not allowed because of its built-in AI features.
11. Don't forget to add a written description of your thought process, the assumptions you made, and your results!
12. Write all your comments in English, and use meaningful variable names in your code.
13. Read the instructions for each question fully before starting to solve it, to avoid misunderstandings, and save your notebook regularly.
14. We will **not run your notebook for you**! We will grade it as is, so only the results in your evaluated code cells will count, and we will not see results in cells that were not run. Make sure to hand in a **fully run notebook**.
15. Following on from the previous point, **do not** use interactive plots, such as those made with `plotly`.
