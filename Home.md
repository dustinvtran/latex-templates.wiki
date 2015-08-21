This is a primer to my LaTeX workflow. It is mostly for myself although I'm glad if others find it useful as well.

## Tools
* Package manager: [Homebrew](http://brew.sh)
* Text editor: [MacVim](https://github.com/macvim-dev/macvim/)
* TeX distribution: [MacTeX](https://tug.org/mactex/)
* Compiler: [latexmk](http://latex-mk.sourceforge.net)
* PDF Viewer: [Skim](http://skim-app.sourceforge.net)

Homebrew makes it easy to manage your commandline packages. For example, you can install MacVim with `brew install macvim`. You can also install [Cask](http://caskroom.io) so you can manage graphical applications too, e.g., `brew cask install skim`.

Vim is the best text editor. Period. It has a ton of excellent features which I'll go into later. MacVim is simply a variant which has a GUI and is natively compatible with the general finickiness of Macs.

MacTeX is the standard distribution for Macs.

latexmk compiles and recompiles your document as many times as necessary. It does other intelligent automatic things which you can google.

Skim refreshes your rendered document live after recompilation, without changing its viewing location. This is in contrast to Preview, which sends you back to the top of the document. There are even better Linux alternatives honestly, although I've found Skim to be the best for Macs.

## Environments
### Figures
### Tables
### Algorithms
### Code

## Bibliographies
On making bib files. The best cite key format is `kingman1993poisson`, following last name of the first author, year of publication, and first word of paper excluding nontrivial things like "The" and hyphens.

On natbib

On Multiple bibliographies

## Text Editor tricks
### Auto-completion
### Snippets
### Compiling in Vim
LaTeX plugins in Vim are bloated. Don't use them.
```
%!TEX root = main.tex
```

## Preamble
```
\RequirePackage[l2tabu, orthodox]{nag}
```
Always place this at the top of your preamble. See [explanation](http://www.howtotex.com/packages/the-nag-package-warns-you-for-incorrect-latex-usage/).
```
\renewcommand*\ttdefault{lmvtt}
```
Replace default Latin Modern typewriter with its [proportional counterpart](http://www.tug.dk/FontCatalogue/lmoderntypewriterprop/).

## General comments
* `\PP` is a colored paragraph symbol, which I place at the beginning of any paragraph to denote that it is incomplete. I've found this to be perfect for drafting documents while retaining its general structure and not ruining it with bleeding red or TODO notes in caps.