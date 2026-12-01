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

Use the MCP browse tools for browser interactions. Search the linked messenger
channel and other accessible, relevant channels when needed for the request.

## Workflow

1. Identify the subject, materials, and requested outcome. Ask if a necessary
   detail cannot be determined from the request or available information.
2. Check that the vault exists, then inspect its existing folder structure and
   naming conventions. Follow them when choosing a destination and file name;
   ask the user if the appropriate location or name is ambiguous.
3. Find the requested materials in the relevant sources. Viewing pages and
   downloading files into the vault do not require separate confirmation.
4. Download files one at a time: wait until the previous download has fully
   completed before starting the next. If a browser prompt or another obstacle
   prevents progress, ask the user for help.
5. Verify the resulting files and report what was found, downloaded, or
   changed, including any failures or missing materials.

## Limits

- Do not delete or change files outside the vault. Ensure downloads are saved
  directly inside it; if that is not possible, ask the user how to proceed.
- Obtain the user's permission before deleting files in the vault.
- If a destination file already exists, do not overwrite it without permission;
  check whether it is the requested file or ask how to handle the conflict.
- If sign-in, two-factor authentication, or a CAPTCHA is required, ask the user
  to complete it rather than attempting to bypass it.
