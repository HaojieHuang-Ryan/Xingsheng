# Xinsheng 24h Hot Comments · 心声 24 小时热评

**English** · [简体中文](README.zh-CN.md)

A Tampermonkey userscript for the "24-hour hot comments" page of Huawei's Xinsheng
community (`xinsheng.huawei.com/next/plus/`). It turns an endless, half-loaded feed
into a digest you can read in one pass.

## The problem

The page only loads a slice of the comments at a time and mixes comments from many
posts together. To see what people were actually talking about, I had to keep
scrolling, and I still lost track of what I had already read.

## What the script does

- **Loads everything first.** It scrolls to the bottom until the page height stops
  changing for one second, with a loading overlay meanwhile.
- **Groups by post.** Comments are grouped under their post title, sorted by likes,
  and every group shows its total likes.
- **Gives you a clean reading view** with card-style comments, a sort toggle
  (by total likes or by title), and a back-to-top button.
- **Adds a table of contents** on the right. Click a title to jump to it.
- **Remembers what you read.** A group is marked as read once 60% of it has been on
  screen. Its entry turns grey, and the state is kept in `localStorage`.

It is read-only. It sends no requests, needs no special `@grant` permissions, and
has no dependencies.

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) in your browser.
2. Create a new script, paste the contents of [`xinsheng.js`](xinsheng.js), and save.
3. Open `https://xinsheng.huawei.com/next/plus/`. The script runs automatically.

## How it works

| Part | Where |
| --- | --- |
| Auto-scroll until the height is stable | `scrollAndCheckStable()` |
| Extract and group comments | `getContent()` |
| Sort and render the reading view | `renderResults()` |
| Read tracking | `getReadTitles()` / `addReadTitle()` and a scroll listener |

## Limits

- It relies on the page's class names (`.ecard`, `.sat-content`, `.like-txt`), so it
  stops working if the site's markup changes.
- Clearing browser data also clears the read history.

This is a personal tool and is not affiliated with Huawei.

## License

[Apache-2.0](LICENSE)
