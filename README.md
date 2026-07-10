# Jia Tang / 唐嘉 — Academic Homepage

This repository contains the source for [https://jiatang-cs.github.io](https://jiatang-cs.github.io), a bilingual academic homepage built with [al-folio](https://github.com/alshedivat/al-folio) and deployed through GitHub Pages.

本仓库用于维护唐嘉的中英双语个人学术主页，网站基于 al-folio 构建，并通过 GitHub Pages 自动发布。

## Content map / 内容入口

| Content / 内容             | File or directory / 文件或目录        |
| -------------------------- | ------------------------------------- |
| Site metadata / 站点信息   | `_config.yml`                         |
| About / 个人简介           | `_pages/about.md`                     |
| Social links / 社交链接    | `_data/socials.yml`                   |
| Publications / 论文        | `_bibliography/papers.bib`            |
| Projects / 项目            | `_projects/`                          |
| CV / 简历                  | `_data/cv.yml`                        |
| Profile image / 头像       | `assets/img/prof_pic.jpg`             |
| Downloadable CV / PDF 简历 | `assets/pdf/` and `_data/socials.yml` |

Only verified information should be published. Placeholder sections intentionally contain no invented affiliations, publications, projects, or contact details.

仅发布经过确认的信息。当前占位页面不会虚构单位、论文、项目或联系方式。

## Local checks / 本地检查

```bash
npm ci
npm run lint:prettier
npm run lint:style-contract
```

The Jekyll production build runs in GitHub Actions because the current Windows environment does not include Ruby, Bundler, or Docker.

## Publishing / 发布

Pushing to `main` triggers the official al-folio deployment workflow. The workflow builds the site into the `gh-pages` branch, which is configured as the GitHub Pages publishing source.

推送到 `main` 后，al-folio 官方工作流会自动构建网站并更新 `gh-pages` 分支；GitHub Pages 使用该分支发布网站。

## Add content / 添加内容

- Add a verified BibTeX entry to `_bibliography/papers.bib` to publish a paper.
- Add a Markdown file to `_projects/` using an existing al-folio project front-matter format.
- Replace the content in `_data/cv.yml` with verified education and research experience.
- Add `assets/img/prof_pic.jpg` and restore the `profile` block in `_pages/about.md` when a portrait is ready.
- Add an email, Google Scholar ID, ORCID, LinkedIn username, or CV PDF path to `_data/socials.yml` only after confirmation.

## License

The site retains the upstream al-folio MIT license. See `LICENSE`.
