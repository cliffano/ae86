---
title: Globals
kind: global
longname: Globals
---

# Globals

---

## Functions

<MemberHeading id="exec" depth="3" name="exec" sig="exec()" />

<MemberMeta sourceHref="/ae86/doc/jsdoc/source/cli-js/#L37" sourceLabel="cli.js:37" />

Execute AE86 CLI.

<MemberHeading id="funcs" depth="3" name="funcs" sig="funcs(page:: String, templates:: Object, params:: Object)" />

<MemberMeta sourceHref="/ae86/doc/jsdoc/source/functions-js/#L12" sourceLabel="functions.js:12" />

Pre-defined functions which can be used as template functions. When these functions are applied to the current page, it uses page + templates + params as its context.

**Parameters**

- `page:` (String) — current page which these functions will be applied to
- `templates:` (Object) — compiled jazz templates
- `params:` (Object) — template parameters (including user-defined parameters and custom functions)
