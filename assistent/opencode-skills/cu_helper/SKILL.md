---
name: CU Helper
description: >-
  Use this skill to manage Central University (CU, ЦУ) study materials:
  download course files and lecture recordings, find course information in
  the university messenger, and organize the study vault. Subjects include
  Machine Learning (машинное обучение, мл, машинка), Digital Culture
  (цифровая культура, цк), Population Genetics (популяционная генетика,
  попген, popgen), General Biology (основы общей биологии, био), Molecular
  Biology (молекулярная биология, молбио), and Bioinformatics (основы
  биоинформатики, биоинф).
---

## Sources and vault

- LMS: https://my.centraluniversity.ru/learn/courses/view/actual/all
- University messenger: https://time.cu.ru/tsentralnyy-universitet/channels/ii-v-biotekhe_2026
- Lecture recordings: https://centraluniversity.ktalk.ru/content/artifacts/recordings
- Vault on macOS: `~/Yandex.Disk.localized/Study/CU/`
- Vault on Arch Linux: `~/Yandex.Disk/Study/CU/`

Additional sources:

- Bioinformatics materials: https://drive.google.com/drive/folders/1Q5pfkqdtBBVyUqJRVw4wOCrbZoWE-mzJ
- Digital Culture quiz site: https://quiz.168-113-135-197.nip.io/

Use Browse MCP for browser interactions. Before checking online sources, verify
that its tools are available and that Browse is connected to the user's browser.
If it is unavailable or disconnected, report the blocker and distinguish local
findings from anything that could not be verified online. Search the linked
messenger channel and other accessible, relevant channels when needed.

## Workflow

1. Identify the subject, materials, and requested outcome. Ask if a necessary
   detail cannot be determined from the request or available information.
2. For tasks involving files in the vault, check that it exists, then inspect its
   existing folder structure and naming conventions. Follow them when choosing
   a destination and file name; ask the user if either is ambiguous.
3. If the user asks only to check, compare local files with the relevant sources
   and report what is missing, differs from the source, or cannot be accessed.
   Do not download files, change the vault, or change LMS assignment status
   during a check-only request.
4. Download files one at a time: wait until the previous download has fully
   completed before starting the next. Save directly to the vault when possible.
   If the browser saves to `Downloads`, copy the completed file from there into
   the vault under the correct name. Leave the download in place and do not
   change the browser's download settings. If a browser prompt or another
   obstacle still prevents progress, ask the user for help.
5. Verify the resulting files and report what was found, downloaded, or
   changed, including any failures or missing materials. Count seminar sessions
   separately from their file variants (for example, 13 seminars, 25 notebooks).
6. Solve Digital Culture quizzes at the advanced level when the user asks.

## Limits

- Do not delete or modify files outside the vault. Saving a new file to
  `Downloads` as described above is allowed.
- Obtain the user's permission before deleting files in the vault.
- If a destination file already exists, do not overwrite it without permission;
  check whether it is the requested file or ask how to handle the conflict.
- If sign-in, two-factor authentication, or a CAPTCHA is required, ask the user
  to complete it rather than attempting to bypass it.

## Vault structure

- Each subject has its own folder. Put lectures, longreads, seminars, scripts,
  and transcripts in its `materials/` folder.
- Write file names in English using the format
  `<type>_<number>_<theme>_<subject_name>[_<variant>].<extension>`:
  - `type`: `Lec` for lecture presentations, `LR` for longreads, and `Sem` for
    seminars; ask the user which prefix to use for other types.
  - `number`: `01`, `02`, and so on.
  - `theme`: a short title, if available; otherwise omit this segment.
  - `subject_name`: `ml`, `bioinf`, `popgen`, `biology`, `molbio`, or `dc`.
  - `variant`: omit for the standard version. Use `Instructor` for an instructor
    or worked seminar version. Put the suffix after the subject name, immediately
    before the extension. When asked for all seminar materials, download both
    versions if available.
  - Examples: `Lec_01_Lifecycle_ml.pdf`, `Sem_01_Lifecycle_ml.ipynb`,
    `Sem_01_Lifecycle_ml_Instructor.ipynb`.

## Homework

- Download only assignments that have not been submitted in the LMS. This
  includes assignments in progress but excludes submissions awaiting grading
  or already graded. Use the LMS, not local files, to determine whether an
  assignment was submitted.
- When downloading a homework statement, you may click **Start assignment**
  (`Начать задание`) in the LMS without asking again if that is needed to reveal
  the statement or link. Do not save or submit a solution as part of a download.
- For subjects with practical homework, use folders named
  `hw_<number>_<status>/`:
  - `number`: `01`, `02`, and so on.
  - `status`: `done` (submitted), `process` (started but not submitted,
    including homework started to reveal the statement), or `given` (not
    started).
- Save the original statement as `problem.<extension>` inside that folder,
  for example `hw_09_process/problem.ipynb`. Do not replace existing solution
  files with the statement. Convert `.doc` and `.docx` statements to PDF.
  If the statement is on a single lecture slide, save it as a PNG image; if
  it spans multiple slides, create a PDF instead.
