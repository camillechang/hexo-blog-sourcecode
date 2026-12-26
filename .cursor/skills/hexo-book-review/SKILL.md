---
name: hexo-book-review
description: Writes Camille's Hexo book notes in the fixed bilingual format. Use when she finishes a book, asks for a 书评, 读书笔记, or book review, or wants a new post under source/_posts/books/.
---

# Hexo book review

Use this format for every book note on this blog. Do not add sections she has removed.

## Before writing

1. Confirm the book: English title, Chinese title, author.
2. Ask for her notes, rating (`worth` / `ok` / `reread`), and finish date if missing. Keep her wording. Do not invent opinions.
3. Create the file only for local preview. Commit and push to `main` only after she says to publish.

## File

- Path: `source/_posts/books/YYYY-MM-english-slug.md`
- Template: `source/_drafts/book-note-template.md`
- Add a row to `source/_posts/books/2026-reading.md` when publishing.

## Format

```markdown
---
title: "English Title — by Author | 《中文书名》读书笔记"
date: YYYY-MM-DD HH:MM:SS
tags: [books, notes, reading-YYYY]
categories: books
book_author: "Author"
book_finished: YYYY-MM-DD
rating: worth
---

**English Title** · *Author*  
《中文书名》· 作者中文名

<!-- more -->

## 我为什么读这本书

- 

## 观点清单

### 章节或主题

- 

## 对我最重要的几点 ⭐

1. 
2. 
3. 

## English summary

- 
- 
- 
```

## Rules

- Keep her sentences. Clean punctuation and obvious typos only.
- Group notes under the book's chapters or themes. Skip empty chapters.
- 「对我最重要的几点」: 3 to 7 points taken from her notes, things that would change what she does.
- 「English summary」: 3 to 5 short English bullets of the same notes.
- Do not add: 一句话读完感受, 我准备怎么用, 关联, 书中要点浓缩, or any intro line explaining the notes.
- Preview locally at `http://localhost:4000/` before telling her it is ready.
- After she approves, update the reading-list table, then commit and push `main`.
