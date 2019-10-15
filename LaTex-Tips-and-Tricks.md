### Using SI units, numbers, angles, etc

It formats numbers and expressions with SI units the right way
```latex
\usepackage{siunitx}

\num{1000}
\num{3.45d-4}
\ang{10}
\si{kg.m/s^2}
\SI{10}{\percent}
\SI{68}{kg}
```

### Using Chemical Formulas
```latex
\usepackage{mhchem}

\ce{CO2}
```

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