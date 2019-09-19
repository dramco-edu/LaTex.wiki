
#### Cite author with citation to paper:
```latex
\renewcommand{\citeauthor}[1]{\citeauthor{#1}~\cite{#1}}
```
Ouputs:
```
Callebaut et al. [26]
```

#### Reference tables, figures and sections according to the conventions
```latex
\newcommand{\reffig}[1]{Figure~\ref{#1}}
\newcommand{\reftable}[1]{Table~\ref{#1}}
\newcommand{\refsec}[1]{Section~\ref{#1}}
```