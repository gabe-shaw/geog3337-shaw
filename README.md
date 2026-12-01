# Publish Your Portfolio with GitHub Pages

## 1. Arrange your repository

`index.html` goes at the top level of your repository, next to a folder named `pdfs`.

```
your-repository/
├── index.html
└── pdfs/
    ├── project1.pdf
    ├── project2.pdf
    └── project3.pdf
```

File names are case-sensitive on GitHub Pages: `Project1.PDF` and `project1.pdf` are different files. Avoid spaces in file names.

## 2. Edit the template

Open `index.html` in a text editor, or click the pencil icon on GitHub. Search for `EDIT`. Each numbered comment marks something to change (1 to 13). Replace the text in [square brackets], including the brackets.

- Comments look like `<!-- this -->` and do not appear on your site.
- Keep the tags around your text, such as `<p>` and `</p>`.
- Your reflection (about 300 words) goes in EDIT 6.

## 3. Handle projects that are not documents

Every project should have a PDF in the viewer. For a report, export your document as a PDF. For other formats:

| Your project | What to put in the viewer | What to link |
|---|---|---|
| Map | A PDF export of the map | The interactive version, if you have one |
| Dataset | A short PDF describing variables and sources, with a sample | The CSV file |
| Data analysis | A PDF of your write-up and figures | Your code |
| Web tool | A PDF with screenshots and instructions | The live tool |

To add a link, use the OPTIONAL block under EDIT 8 (you can copy it into Projects 2 and 3). For a file in your repository, use its path, for example `href="data/mydata.csv"`.

## 4. Turn on GitHub Pages

1. In your repository, open **Settings**, then **Pages**.
2. Under **Build and deployment**, set the source to **Deploy from a branch**.
3. Choose the `main` branch and the `/ (root)` folder, then click **Save**.
4. Wait a few minutes, then refresh. Your site address appears at the top of the page, usually `https://USERNAME.github.io/REPOSITORY/`.

On a free GitHub account, Pages works only with **public** repositories.

## 5. Before you publish

Anyone on the internet can see your site, and anyone can see the files in a public repository, including older versions. Remove:

- student ID numbers, phone numbers, home addresses, and instructor comments or grades

## 6. Check your site

Open it in a private browser window.

- [ ] Home page shows your name, introduction, and reflection
- [ ] All three tabs open
- [ ] Each PDF appears, and "Open PDF in new tab" works
- [ ] Every extra link works
- [ ] No [bracketed placeholders] remain

Some phone browsers show only the first page of an embedded PDF, or none of it. The "Open PDF in new tab" button covers this.