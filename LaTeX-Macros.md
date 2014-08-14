# Paragraph Numbering

Unfortunately, I have this bad habit of "chunking" my notes together into self-contained units...usually a couple of paragraphs explaining one main idea. I borrowed Knuth's macros (more or less) from literate programming.

There are two types of paragraphs: those with some "title" (`\N{Example Chunk}`), and those without (`\M{}`).

But it is also useful to have *unnumbered* paragraphs *with* a title. So I introduced (`\N*{Unnumbered Chunk}`).


```latex
\newcounter{chunk@ctr}
\@addtoreset{chunk@ctr}{chapter}

\newcommand\M{\medbreak\noindent%
  \refstepcounter{chunk@ctr}%
  \textbf{\thechunk@ctr\@addpunct{.}}\quad\ignorespaces}
\def\N{\@ifstar
  \NStar%
  \NNoStar%
}
\def\NStar#1{\medbreak\noindent\textbf{#1\@addpunct{.}\quad}\ignorespaces}
\def\NNoStar{\@ifnextchar[\NNoStarBracket\NNoStarNoBracket}
```

I have a bad habit, being a mathematician, writing "**Remark** (Summary of Remark). blah blah blah.". To allow me to do this, I thought it'd be nice if I could write `\N[Summary of Remark]{Remark} blah blah blah.`

```latex
\def\NNoStarBracket[#1]#2{\M\textbf{#2}\enspace(#1)\textbf{\@addpunct{.}\quad}\ignorespaces}
\def\NNoStarNoBracket#1{\M\textbf{#1\@addpunct{.}\quad}\ignorespaces}
```

Following Euler's example, I cite "paragraphs" using parentheses and the number, e.g. (§3.213). This is done, assuming the chunk has a `\label{}`, as `\Mref{...}`. 

```latex
\newcommand\Mref[1]{\@ifundefined{hyperref}{%
    \textup{(\S\ref{#1})}%
  }{%
    \hyperref[#1]{\textup{(\S\ref*{#1})}}
  }}
```

## Old Style Numbers for Paragraph Numbering
I have found old style numbers far more pleasing for paragraph numbering. So perhaps consider using:

```latex
\def\chunkprefix{\ifnum\value{chapter}>0 \oldstylenums{\arabic{chapter}}.\else{}\fi}
\renewcommand\thechunk@ctr{\chunkprefix\oldstylenums{\arabic{chunk@ctr}}}
```

I'll have to think of something similar for theorem numbering and so on, if I want *some* uniformity.

**TO DO:** Make `\chunkprefix` more robust, to use the section numbers if the chapter numbers are undefined (e.g., if I use these macros in an article instead of a book).

# ArXiv and DOI links

I found myself linking to Arxiv articles (and for non-arXiv articles, I wanted to use the DOI)...but didn't want to repeat myself so much. 

```latex
% examples:
%   old arXiv style: \arXiv{gr-qc/9210011}
%   new arXiv style: \arXiv[gr-qc]{1408.3095}
%   DOI reference: \doi{10.1063/1.530544}

\def\arXiv{\@ifnextchar[{\@arXivWith}{\@arXivWithout}}
\def\@arXivWith[#1]#2{\texttt{\href{http://arxiv.org/abs/#2}{arXiv:#2} [#1]}}
\def\@arXivWithout#1{\texttt{\href{http://arxiv.org/abs/#1}{arXiv:#1}}}
\def\doi#1{\texttt{\href{http://dx.doi.org/#1}{doi:#1}}}
```