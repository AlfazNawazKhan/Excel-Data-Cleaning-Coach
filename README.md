# Excel Data Cleaning Coach

A Claude skill that teaches you to clean messy data in Excel. Each session explains one fix step by step, gives you a small sample sheet to practise on, and checks your result.

It is written for a beginner who knows basic cell entry only.

## What it covers

1. **Duplicate rows**: finding and removing repeated records.
2. **Blank and missing cells**: finding gaps and deciding how to handle them.
3. **Messy text**: extra spaces, mixed case, and splitting names.
4. **Dates and numbers stored as text**: converting them so Excel can sort and calculate.
5. **Lookups across sheets**: using XLOOKUP, or VLOOKUP if your Excel does not have XLOOKUP.

Power Query is not covered.

## Requirements

- Claude with skills enabled.
- Microsoft Excel (XLOOKUP needs Excel 2021, Excel 365, or a newer version; older versions can use VLOOKUP).

## Installing the skill

1. Download `SKILL.md` and keep it in a folder named `excel-cleaning-coach`.
2. Add the folder as a skill in your Claude settings, or upload it where your team manages skills.
3. Start a new chat, so the skill is loaded.

## Using the skill

- To start on one problem: "Teach me to remove duplicate rows."
- For a full run through the topics: "Start the Excel cleaning course from the beginning."
- For your own file: "My sheet has names in all capitals. How do I fix it?"

## How a session works

1. The coach explains the fix and lists the steps.
2. It gives you a sample sheet with about 20 rows.
3. You try the task in Excel and reply with what you did.
4. The coach checks your result and points out any mistakes.

## Tips

- Always make a copy of your sheet before removing rows or replacing values.
- Work through the sample sheet first, then try the same steps on your own file.

## Limits

- The sample data is fictional, so it is for practice only.
- The coach focuses on the five topics above, so it will not cover charts, macros, or Power Query.
- Check the results on your real data yourself before you rely on them.

## Feedback

If a step does not match what you see in Excel, or a result is wrong, say so in the chat and ask for a corrected explanation.
