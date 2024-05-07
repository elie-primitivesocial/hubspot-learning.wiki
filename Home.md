## intro/tinkering

Hubspot user guide: https://app.hubspot.com/user-guide/43722211/?via=home

Hubspot academy: https://app.hubspot.com/academy/43722211/lessons/1054824/3271

cms features: https://developers.hubspot.com/beta-docs/guides/cms/overview

Market place: 
https://app.hubspot.com/ecosystem/43722211/marketplace/website

A theme is a collection of: 
- templates: files that control layout and functionality of pages
- modules: the building blocks of pages (text, images, forms...)

types of hubspot templates: 
- Page templates: to make blogs
- Block templates: to make pages
- System templates: error pages, search results page etc..

types of hubspot modules:
- Default modules: standard elements included by default in the CMS like rich text, heading, CTA, Hero
- Theme modules: modules designed specifically for a theme, built by developers
- Custom modules 

## Local development with hubspot cli and primitive starter theme
- Go to primitive hubspot starterkit
   - Click on `use this template`=> `create new repository`
   - `git clone https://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@github.com/PrimitiveSocial/{repos}.git`
   - `hs init` (get personal access key from hs account)
   - Upload the website theme to hubspot `hs upload website-theme website-theme`
   - run the watch command `hs watch  website-theme website-theme`
   - in a new terminal, run the tailwind command `npx tailwindcss -i ./website-theme/css/main.css -o ./website-theme/css/output.css --watch`

- Go to hubpot `content/website page` and `create new page`
  - select theme: primitive start theme


