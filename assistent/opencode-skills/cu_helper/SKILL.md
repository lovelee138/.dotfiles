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

Use the MCP browse tools for browser interactions. Search the linked messenger
channel and other accessible, relevant channels when needed for the request.

## Workflow

1. Identify the subject, materials, and requested outcome. Ask if a necessary
   detail cannot be determined from the request or available information.
2. For tasks involving files in the vault, check that it exists, then inspect its
   existing folder structure and naming conventions. Follow them when choosing
   a destination and file name; ask the user if either is ambiguous.
3. Find the requested materials in the relevant sources. Viewing pages and
   downloading files into the vault do not require separate confirmation.
4. Download files one at a time: wait until the previous download has fully
   completed before starting the next. If a browser prompt or another obstacle
   prevents progress, ask the user for help.
5. Verify the resulting files and report what was found, downloaded, or
   changed, including any failures or missing materials.
6. Solve Digital Culture quizzes at the advanced level when the user asks.

## Limits

- Do not delete or change files outside the vault. Ensure downloads are saved
  directly inside it; if that is not possible, ask the user how to proceed.
- Obtain the user's permission before deleting files in the vault.
- If a destination file already exists, do not overwrite it without permission;
  check whether it is the requested file or ask how to handle the conflict.
- If sign-in, two-factor authentication, or a CAPTCHA is required, ask the user
  to complete it rather than attempting to bypass it.

## Vault structure

- Each subject has its own folder. It should contain a `materials/` folder for
  presentations, longreads, scripts, and other materials.
- Write file names in English using the format
  `<type>_<number>_<theme (if available)>_<subject_name>.<extension>`:
  - `type`: `Lec` for lecture presentations or `LR` for longreads; ask the
    user which prefix to use for other types.
  - `number`: `01`, `02`, and so on.
  - `theme`: a short lecture title, if one is given in the presentation.
  - `subject_name`: `ml`, `bioinf`, `popgen`, `biology`, `molbio`, or `dc`.
  - Example: `Lec_01_Lifecycle_ml.pdf`.
- For subjects with practical homework, use folders named
  `hw_<number>_<status>/`:
  - `number`: `01`, `02`, and so on.
  - `status`: `done` (finished), `process` (in progress), or `given`
    (newly downloaded homework).
- Put a file named `problem.<extension>` inside the homework folder. It can be
  downloaded from the LMS. Convert `.doc` and `.docx` files to PDF. If the
  problem is in a lecture presentation, save it as a PNG image. If the problem
  spans multiple slides, create a PDF file instead.
