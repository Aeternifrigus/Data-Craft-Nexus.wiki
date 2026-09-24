<html><head></head><body><h1>Data Craft Nexus</h1>
<p><strong>Give it a spreadsheet. It tells you what a computer could learn from it, which method to try first, and how to notice when that method stops working.</strong></p>
<p><a href="https://aeternifrigus.github.io/Data-Craft-Nexus/">Open the site</a> · <a href="https://aeternifrigus.github.io/Data-Craft-Nexus/dcn-tour.mp4">Watch the 75-second tour</a> · <a href="https://github.com/Aeternifrigus/Data-Craft-Nexus">Code</a></p>
<hr>
<h2>What problem does it solve?</h2>
<p>You have a table: sales, shipments, house prices, customers. You want a computer to learn from the past rows and predict something about new ones. Will this shipment arrive late? What will this house sell for? That is machine learning.</p>
<p>Every time, three questions come up:</p>
<ol>
<li><strong>What kind of problem is this, and can my data even support it?</strong></li>
<li><strong>Which method should I use?</strong></li>
<li><strong>Once it's running, how will I know when it starts getting things wrong?</strong></li>
</ol>
<p>Most experts answer the second question with one line: <em>use gradient boosting</em>, a method that builds many small sets of yes/no questions, each one fixing the mistakes of the ones before. That's usually right. Data Craft Nexus answers all three questions, and shows the evidence behind every answer.</p>
<h2>How to use it</h2>
<ol>
<li>Open the site.</li>
<li>Drop in a CSV file (any spreadsheet can be saved as one). <strong>It never leaves your computer.</strong> Nothing is uploaded.</li>
<li>Answer three questions: which column to predict, what kind of answer you want (a number, a category, and so on), and whether the order of the rows matters (it does if the rows are dates). Three more questions are optional.</li>
<li>Read the results.</li>
</ol>
<h2>What you get back</h2>

  | In plain words
-- | --
A profile of your data | Six checks, like an intake form at a doctor's: does it contain the answers to learn from, does row order matter, is it numbers, categories or text, how big is it, does it change over time, how clean is it.
What won't work, and why | For example: a method built to read text has nothing to read in a table of numbers.
A shortlist of methods | Best first, each with its track record: how it actually did on 195 real datasets.
A script to check it yourself | Download it, or run it right in the page. It tries the whole shortlist on your full file and shows which one really wins on your data.
Drift alarms | Alarms that go off when new data stops looking like the data the model learned from. Think of smoke detectors: each kind notices a different kind of smoke, so it picks the ones that fit how your data arrives.


<h2>What it doesn't do (yet)</h2>
<ul>
<li>It reads tables only, not images, audio or free text documents.</li>
<li>Its advice is tested on predicting a number or a category. Forecasting and other tasks get advice too, but that part hasn't been tested yet.</li>
<li>The page reads up to 5,000 rows. The downloadable script uses your whole file.</li>
</ul>
<hr>
<p><em>Made by <a href="https://aeternifrigus.netlify.app/">Aeternifrigus</a>. Every number on this page comes from the benchmark in the repo, and the site's <strong>The evidence</strong> tab shows all of them.</em></p></body></html># Data Craft Nexus

**Give it a spreadsheet. It tells you what a computer could learn from it, which method to try first, and how to notice when that method stops working.**

[[Open the site](https://aeternifrigus.github.io/Data-Craft-Nexus/)](https://aeternifrigus.github.io/Data-Craft-Nexus/) · [[Watch the 75-second tour](https://aeternifrigus.github.io/Data-Craft-Nexus/dcn-tour.mp4)](https://aeternifrigus.github.io/Data-Craft-Nexus/dcn-tour.mp4) · [[Code](https://github.com/Aeternifrigus/Data-Craft-Nexus)](https://github.com/Aeternifrigus/Data-Craft-Nexus)

---

## What problem does it solve?

You have a table: sales, shipments, house prices, customers. You want a computer to learn from the past rows and predict something about new ones. Will this shipment arrive late? What will this house sell for? That is machine learning.

Every time, three questions come up:

1. **What kind of problem is this, and can my data even support it?**
2. **Which method should I use?**
3. **Once it's running, how will I know when it starts getting things wrong?**

Most experts answer the second question with one line: *use gradient boosting*, a method that builds many small sets of yes/no questions, each one fixing the mistakes of the ones before. That's usually right. Data Craft Nexus answers all three questions, and shows the evidence behind every answer.

## How to use it

1. Open the site.
2. Drop in a CSV file (any spreadsheet can be saved as one). **It never leaves your computer.** Nothing is uploaded.
3. Answer three questions: which column to predict, what kind of answer you want (a number, a category, and so on), and whether the order of the rows matters (it does if the rows are dates). Three more questions are optional.
4. Read the results.

## What you get back

| | In plain words |
|---|---|
| **A profile of your data** | Six checks, like an intake form at a doctor's: does it contain the answers to learn from, does row order matter, is it numbers, categories or text, how big is it, does it change over time, how clean is it. |
| **What won't work, and why** | For example: a method built to read text has nothing to read in a table of numbers. |
| **A shortlist of methods** | Best first, each with its track record: how it actually did on 195 real datasets. |
| **A script to check it yourself** | Download it, or run it right in the page. It tries the whole shortlist on your full file and shows which one really wins on your data. |
| **Drift alarms** | Alarms that go off when new data stops looking like the data the model learned from. Think of smoke detectors: each kind notices a different kind of smoke, so it picks the ones that fit how your data arrives. |

## Why trust it?

- **It was tested on 195 real datasets**, 5,446 runs in total.
- **The test is fair.** Each dataset was kept out of the ranking before being scored on it, like grading a student only on questions they haven't seen.
- **Near-duplicates count once.** Many public datasets are copies or siblings of each other. Counting them separately would make results look better than they are.
- **It publishes where it loses.** Its first idea, matching methods to the data's profile, lost to simply using gradient boosting: it typically landed 4.79 accuracy points below the best method, where tuned gradient boosting landed 1.12 below. So the site changed its own advice, and says so.

## Words you'll see

| Word | Meaning |
|---|---|
| **CSV** | A spreadsheet saved as plain text. Excel and Google Sheets can both export one. |
| **Model** | The method the computer uses to learn from your data and make predictions. |
| **Target** | The column you want to predict. |
| **Classification / regression** | Predicting a category (late or on time) / predicting a number (a price). |
| **Tuning** | Trying a few settings of a method and keeping the best, like adjusting a recipe. |
| **Cross-validation** | Testing on rows the model didn't learn from, several times over, so the score isn't luck. |
| **Drift** | When new data slowly stops looking like the old data, and the model quietly gets worse. |
| **Regret** | How far your choice landed below the best possible choice. Lower is better. |

## What it doesn't do (yet)

- It reads tables only, not images, audio or free text documents.
- Its advice is tested on predicting a number or a category. Forecasting and other tasks get advice too, but that part hasn't been tested yet.
- The page reads up to 5,000 rows. The downloadable script uses your whole file.

---

*Made by [[Aeternifrigus](https://aeternifrigus.netlify.app/)](https://aeternifrigus.netlify.app). Every number on this page comes from the benchmark in the repo, and the site's **The evidence** tab shows all of them.*