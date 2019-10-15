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

### Abbreviations/Acronyms
Use the _glossaries_ package to output the abbreviation in full when it is its first occurrence.

```latex
\usepackage[acronym]{glossaries}

\makeglossaries

\newacronym{iot}{IoT}{Internet-of-Things} % default expression for defining a new acronym
\newacronym[plural=LPWANs,firstplural=Low-Power Wide-Area Networks (LPWANs)]{lpwan}{LPWAN}{Low-Power Wide-Area Network}

\begin{document}
\gls{iot}      % outputs (if first occurance): Internet-of-Things (IoT)
               % outputs (else): IoT
\glspl{lpwan}  % outputs (if first occurance): Low-Power Wide-Area Networks (LPWANs)
               % outputs (else): LPWANs
\acrlong{iot}  % outputs: Internet-of-Things
\acrshort{iot} % outputs: IoT
\acrfull{iot}  % outputs: Internet-of-Things (IoT)
\end{document}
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