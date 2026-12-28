---
title: Engine
kind: class
longname: Engine
description: class Engine
---

# Engine

<SourceLink href="/ae86/doc/jsdoc/source/engine-js/#L20" label="engine.js:20" />

class Engine

---

## Constructor

<Signature code="new Engine(opts:: String): Engine" />

**Parameters**

- `opts:` (String) — optional

---

## Instance Methods

<MemberHeading id="compile" depth="3" name="compile" sig="compile(dir:: String, cb:: function)" />

<MemberMeta sourceHref="/ae86/doc/jsdoc/source/engine-js/#L40" sourceLabel="engine.js:40" />

Compile all template files (identified by file extension) in a directory. This can be done in parallel because compiling a template does not depend on other templates.

**Parameters**

- `dir:` (String) — directory containing the templates
- `cb:` (function) — standard cb(err, result) callback

<MemberHeading
  id="merge"
  depth="3"
  name="merge"
  sig="merge(
	dir:: String,
	templates:: Object,
	params:: Object,
	cb:: function,
)"
/>

<MemberMeta sourceHref="/ae86/doc/jsdoc/source/engine-js/#L74" sourceLabel="engine.js:74" />

Compile all template files (identified by file extension) in a directory. This can be done in parallel because compiling a template does not depend on other templates.

**Parameters**

- `dir:` (String) — output directory where website files will be written to
- `templates:` (Object) — compiled jazz templates
- `params:` (Object) — template parameters and functions
- `cb:` (function) — standard cb(err, result) callback
