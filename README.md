# AI prompts for small scripts

Six free prompts to ask an AI assistant for everyday scripts. Use them to automate boring tasks, even if you're a beginner. Clear orders make a better crew.

**Unofficial, by The Drunk Kraken.** These prompts write scripts in [Blood](https://github.com/anomalyco/blood), a new programming language.

> **Heads up: Blood is pre-alpha.** These materials use Blood 0.0.30. Blood changes often, and a newer version may break these scripts. Check your version with `blood --version`.

**[Start on Blood Harbor](https://drunk-kraken.github.io/blood-harbor/start/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=ai-prompts-for-small-scripts-intro)** if you've never installed Blood or run a script.

## How to use these prompts

1. Create a Blood project by following the [first script guide](https://drunk-kraken.github.io/blood-harbor/guides/your-first-blood-script/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=ai-prompts-for-small-scripts-first-script), or use one of the [free everyday script templates](https://github.com/drunk-kraken/everyday-scripts-for-beginners).
2. Copy one prompt into your AI assistant. Also give it [AGENTS.md](AGENTS.md), because most AI models have seen little Blood.
3. Read the answer before running it. Run it first on a copy of your files or on sample data.
4. Check it with `blood test` and `blood run`.

The first five prompts come from the free Blood Harbor guides. The guide scripts were tested with Blood 0.0.30; an AI may write a different script each time, so test whatever it gives you. Don't paste private information into an AI assistant.

## 1. Batch rename photos

```text
Write a small script in the Blood programming language, version 0.0.30.
Task: rename every file in a folder called "photos" to numbered names like trip-01.jpg, trip-02.png.
Rules:
- Sort the files by their current name before numbering.
- Keep each file's extension, in lowercase.
- Use two digits for numbers under 10.
- By default, only print what would change. Rename only when I run: blood run -- go
- Use mv -n so no existing file is overwritten.
- If the photos folder is missing, print a short friendly message instead of a crash.
Follow the Blood 0.0.30 syntax in AGENTS.md. Do not use syntax from Rust or Go.
```

[See the free guide and a working example](https://drunk-kraken.github.io/blood-harbor/guides/batch-rename-photos/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=ai-prompts-for-small-scripts-batch-rename-photos).

## 2. Count words in a text file

```text
Write a small script in the Blood programming language, version 0.0.30.
Task: count the words and lines in a text file.
Rules:
- If I run: blood run -- myfile.txt, count myfile.txt.
- If I give no file name, count notes.txt.
- Print one line like: notes.txt: 18 words, 3 lines
- If the file cannot be read, print a short friendly message and stop.
Follow the Blood 0.0.30 syntax in AGENTS.md. Do not use syntax from Rust or Go.
```

[See the free guide and a working example](https://drunk-kraken.github.io/blood-harbor/guides/count-words-in-a-text-file/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=ai-prompts-for-small-scripts-count-words-in-a-text-file).

## 3. Random dinner generator

```text
Write a small script in the Blood programming language, version 0.0.30.
Task: pick tonight's dinner at random from a list in a file called ideas.txt, one idea per line.
Rules:
- blood run picks one idea and prints: Tonight's dinner: Tacos
- blood run -- 3 shows 3 different ideas, never the same one twice.
- Skip empty lines.
- If ideas.txt is empty, print a short friendly message.
- If ideas.txt is missing, print a short friendly message instead of a crash.
Follow the Blood 0.0.30 syntax in AGENTS.md. Do not use syntax from Rust or Go.
```

[See the free guide and a working example](https://drunk-kraken.github.io/blood-harbor/guides/random-dinner-generator/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=ai-prompts-for-small-scripts-random-dinner-generator).

## 4. Sum a CSV by category

```text
Write a small script in the Blood programming language, version 0.0.30.
Task: read a CSV with two columns, category and value, and print the total for each category.
Example input:
category,value
Food,120
Transport,45
Food,80
Rules:
- Read data.csv, or another file if I run: blood run -- sales.csv
- The header category,value is optional.
- Accept whole numbers only.
- Treat uppercase and lowercase English category names as the same.
- Sort the categories alphabetically.
- Ignore invalid rows and print the line number of each one.
- If the file is missing, print a short friendly message.
Follow the Blood 0.0.30 syntax in AGENTS.md. Do not use syntax from Rust or Go.
```

[See the free guide and a working example](https://drunk-kraken.github.io/blood-harbor/guides/sum-by-category-csv/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=ai-prompts-for-small-scripts-sum-by-category-csv).

## 5. Shopping list in the terminal

```text
Write a small script in the Blood programming language, version 0.0.30.
Task: keep a shopping list in a text file called shopping.txt.
Rules:
- blood run shows a numbered list and says which items I still need and which I bought.
- blood run -- add brown rice adds an item, even if it has several words.
- blood run -- bought 1 marks item 1 as bought. If the number doesn't exist, show a message and leave the list unchanged.
- blood run -- clear asks for confirmation.
- blood run -- clear yes empties the whole list.
- Save the list after every change.
Follow the Blood 0.0.30 syntax in AGENTS.md. Do not use syntax from Rust or Go.
```

[See the free guide and a working example](https://drunk-kraken.github.io/blood-harbor/guides/simple-shopping-list-terminal/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=ai-prompts-for-small-scripts-simple-shopping-list-terminal).

## 6. Get help when the AI's script doesn't work

```text
I'm a beginner. This small Blood 0.0.30 script shows an error.
Explain the error in plain English, suggest the smallest fix, and show me the corrected script.
Don't remove any preview or confirmation step that protects my files.
Follow the Blood 0.0.30 syntax in AGENTS.md.

My script:
[paste your script here]

The error:
[paste the error here]
```

You can also try the free [Blood error decoder](https://drunk-kraken.github.io/blood-harbor/tools/blood-error-decoder/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=ai-prompts-for-small-scripts-errors).

## Want more? Get the full pack

These six prompts are free. If you want more, **AI Prompts for Everyday Blood Scripts** is the full pack for **USD 9**, as a single payment: [get the full pack on Whop](https://whop.com/blueprint-kits/ai-prompts-for-everyday-blood-scripts-unofficial-by-the-drunk-kraken/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=ai-prompts-for-small-scripts-full-pack).

You can also keep learning for free with the [Blood Harbor guides](https://drunk-kraken.github.io/blood-harbor/guides/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=ai-prompts-for-small-scripts-guides) and [free downloads](https://drunk-kraken.github.io/blood-harbor/free/?utm_source=github&utm_medium=repo&utm_campaign=blood-ene&utm_content=ai-prompts-for-small-scripts-free).

## License

The free material in this repository is available under the [MIT License](LICENSE). The paid full pack is not included and is not covered by this license.

Unofficial, by The Drunk Kraken. Not affiliated with Anomaly or the Blood team.
