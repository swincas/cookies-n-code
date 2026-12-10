---
math: mathjax
marp: true
header: '2026-12-07'
footer: 'Mermaid, Lukas Steinwender'
---

# Mermaid

- powerful graphing library for quick charts
- renders in markdown, on GitHub, on websites
- #resources https://mermaid.js.org/
    - very good documentation
- #resources [live editor](https://mermaid.ai/live)
	- recommended for export to image
	- recommended for quick drafting

---

## Themes


- https://mermaid.ai/open-source/config/theming.html
- some themes are importable

---

## Math

- $\LaTeX$ supported
- format as `"$$f(x) = ax + b$$"`

---

## Workarounds for issues

### Text cutoff in html rendering

- add a blank space followed by dots (`.`) until the padding is fixed
	- "Some long label" $\mapsto$ "Some long label ....."


---
## Diagram types

#resources https://mermaid.js.org/syntax/flowchart.html

### Flowchart

#### Looks

- options
	- `classic`
	- `handDrawn`
	- `neo`

#### Example

```mermaid                         
---                                
config:
  theme: neutral 
  flowchart:
    look: handDrawn
---
flowchart LR
	Data@{ shape: database, label: Data }

	subgraph TwoStep ["2-Step"]
		subgraph Cc ["CC"]
			direction TD
			Clf1@{ shape: proc, label: "$$f(x) = x^2$$" }
			Clf2@{ shape: proc }
			Clf1 ==o Clf2
			Clf1 <--> Clf2
		end
		
		Ibc@{ shape: proc, label: Ibc}
		Ii@{ shape: proc, label: II}

		Sncc@{ shape: "out-in", label: SN CC }
		Snia@{ shape: "out-in", label: SN Ia }
		
		Cc --> Snia & Sncc
		Sncc --> Ibc & Ii
	end
	Snibc@{ shape: "out-in", label: SN Ib/c }
	Snii@{ shape: "out-in", label: SN II }
	Nsnibc@{ shape: "out-in", label: Not SN Ib/c }
	Nsnii@{ shape: "out-in", label: Not SN II }
	

	%%global arrows
	Data e1@-- Format --> Cc
	Ibc --> Nsnibc & Snibc 
	Ii --> Snii & Nsnii	
	
	%%subgraph settings
	TwoStep@{ view: collapsed }	

	%%class definitions
	classDef Sncc color:#ffffff,fill:#0d004d
	classDef Snia color:#ffffff,fill:#ccbb00
	classDef Snibc color:#ffffff,fill:#800019
	classDef Snii color:#ffffff,fill:#006a80
	classDef Others color:#ffffff,fill:#bbbbbb
  	classDef ArrAnimate stroke-dasharray: 9,5,stroke-dashoffset:900,animation: dash 25s linear infinite
	
	%%class assignment
	class Sncc Sncc
	class Snia Snia
	class Snibc1,Snibc Snibc
	class Snii1,Snii Snii
	class Nsnibc1,Nsnii1,Nsnibc,Nsnii Others
	class e1 ArrAnimate
 
```

### Gantt

```mermaid
---
config:
  gantt:
    displayMode: compact
    useWidth: 1000
    leftPadding: 100
    rightPadding: 20
    topPadding: 50
    barHeight: 25
    barGap: 8
    topAxis: true
  themeVariables:
    taskBkgColor: '#000000'
    taskTextColor: '#ffffff'
    taskBorderColor: '#ffffff'
    sectionBkgColor: '#c80000'
    altSectionBkgColor: '#00c8c8'
---
gantt
    title Product Launch Plan
    dateFormat YYYY-MM-DD
    
    section Planning
        Market research      :done, research, 2026-12-01, 10d
        Define requirements  :done, reqs, 2026-12-03, 7d
        Define requirements  :done, reqs, after research, 7d
    section Build
        Design prototype     :active, proto, after reqs, 14d
        User testing         :testing, after proto, 7d
    section Launch
        Marketing campaign   :marketing, after proto, 14d
        Release day          :milestone, after testing, 0d
```

