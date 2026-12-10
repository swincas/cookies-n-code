---
mathjax:
  macros:
   R: "\\mathbb{R}" 
math: mathjax
marp: true
paginate: true
header: '2026-09-21'
footer: 'Marp in Obsidian, Lukas Steinwender'
---

<!-- latex macros -->
$$
\newcommand{\minbetweenv}[2][orange]{%
    \hspace{0.5em}\left|\begin{array}{ll}
        \textcolor{#1}{#2}
    \end{array}
    \right.
}
$$
<!-- style overrides -->
<style>
section.small {
	font-size: 1.5em;
}
section.local h3 {
	color: orange;
}
</style>

<!-- _class: small -->
# Marp

- homepage: https://github.com/marp-team/marp
- ecosystem to write presentations in plain [Markdown](Markdown.md)
- lightweight, simplistic

| Name|Description|Type|
|:-|:-|:-|
|[Marpit](#Marpit)|framework for creating slide decks|core|
|[Marp core](#Marp%20core)|core of [Marp](Marp.md) converter|core|
|[Marp CLI](#Marp%20CLI)|CLI interface to convert into [HTML](HTML.md), PDF, PPTX, image(s)|app|
|[Marp for VSCode](#Marp%20for%20VSCode)|[Marp](Marp.md) add-on for [VSCode](VSCode.md)|integration|
|[Marp slides for Obsidian](#Marp%20slides%20for%20Obsidian)|add-on for [Obsidian](Obsidian.md)|integration|

---

## Marp ecosystem

---

### Marpit

- homepage: https://github.com/marp-team/marpit
- framework to create slide decks
- #resources docs: [marpit](https://marpit.marp.app/)
	- useful when working with [Marp CLI](#Marp%20CLI)

> no need to learn if you have [Marp CLI](#Marp%20CLI)

---

### Marp core

- homepage: https://github.com/marp-team/marp-core
- core for [Marp](Marp.md) converter
- extends [Marpit](#Marpit) with
	- practical [Markdown](Markdown.md) syntax
	- advanced features
	- official themes
	- optional core plugins

> no need to learn if you have [Marp CLI](#Marp%20CLI)

---

### Marp CLI

- homepage: https://github.com/marp-team/marp-cli
- install (via [MiseEnPlace](MiseEnPlace.md))

```bash
mise use --global marp-cli@latest
```

---

### Marp for VSCode

- homepage: [Marp for VSCode](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)
- [VSCode](VSCode.md) extension
- see [Using custom themes in VSCode](#Using%20custom%20themes%20in%20VSCode)

### Marp slides for Obsidian

- homepage: https://community.obsidian.md/plugins/marp-slides
	- not from official [Marp](Marp.md) team
	
---
## Creating slides

---
### A basic slide

![bg fit](../../gfx/GalaxyWavelengths.png)


- non-fragmented lists use `-`
	-  item 1
	-  item 2
	-  item 3
- fragmented lists use `*`
	*  item 1
	*  item 2
	*  item 3

<!-- presenter notes are [HTML](HTML.md) comments -->

---

<!-- _paginate: true -->
<!-- header: 'new header for all following slides' -->
### Local overrides

- defined as [HTML](HTML.md) comments
```html
apply to current slide: <!-- _paginate: true -->
apply to following slides: <!-- header: new header for all following slides -->
```

- see [docs](https://marpit.marp.app/directives) for details
	- test

---
<!-- _class: local -->
### Style overrides
- defined via [HTML](HTML.md) `<style></style>`

```html
<style>
section.small {
	font-size: 1.5em;
}
section.local {
	font-size: 2em;
}
</style>
```

---
### Pretty code

```julia
c = 0
for _ in 1:100
	c += 1	#increment counter
end
prinln(c)
```

---
### Pretty equations

- use can use [LaTeX](LaTeX.md) on slides
	- through [Mathjax](Mathjax.md)
- custom macros can be added using
```latex
$$
\newcommand{\<command>}[<opts>]{<code>}
$$
```

$$
\begin{align}
    \begin{split}
    	\sin(x) 
            &= x
            	- \frac{x^3}{3!}
            	+ \frac{x^5}{5!}
            	+ \mathcal{O}(x^7) \\
			&\minbetweenv{\text{linear approximation}}\\
            &\approx x
    \end{split}
	.
\end{align}
$$

---
### You can use HTML 

<div style="
	display: grid;
	grid-auto-flow: column;
	grid-template-columns: 1fr 2fr;
	background: gray;
	">
	<div style="justify-self: start">
		<h4>Column 1</h4>
			Some content
	</div>
	<div style="justify-self: end">
		<h4 style="justify-self: end;">Column 2</h4>
		More content
	</div>
</div>

---
### Mermaid charts
- generally not rendered (only as code-block)
- there is a [Mermaid](Mermaid.md) plugin

```mermaid
graph LR
	A --> B
```

- in [VSCode](VSCode.md) you can use html directly

```markdown
<div class="mermaid">
	flowcahrt TD
		...
</div>
```

> [Marp core](#Marp%20core) v5 ships with `beautiful-mermaid`!

---
## Presenting

```bash
marp <path/to/directory> --server [options]		#entire directory
marp <path/to/file>.md -w [options]				#watch a single file
```

- for [Obsidian](Obsidian.md) `<path/to/directory>` is the path to your vault root
- see [Compiling](#Compiling) for `[options]`

> [!NOTE]
> links work as if they were local

---
## Compiling

```bash
marp <path/to/file.md> [--pdf] [-o <path/to/file.html/pdf>] \
	--allow-local-files \
	--html \
	[--pdf-notes] [--pdf-outlines] \
	--theme <path/to/theme.css>
```

- also multiple files can be converted at once using `glob` patterns
```bash
  marp <glob pattern> ...
```

- one-shot compile (requires [NodeJs](NodeJs.md) to be installed)
```bash
npx @marp-team/marp-cli@latest ...
```

---

## Some resources
#resources 

- docs: https://marpit.marp.app/markdown
---

### Using custom themes in VSCode

1. open project in [VSCode](VSCode.md)
2. add [Marp for VSCode](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode) add-on
3. open workspace settings
4. search for `marp theme`
5. under `Markdown › Marp: Themes` add the following path `<path/to/your/themes>/<name_of_the_theme>.css`
6. add the following line to your markdown header

```markdown
theme: <name_of_the_theme>
```
