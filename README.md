# Language of Languages: project archive

Language of Languages (LoLs) is a finished research project by Jamie Douglass of Research on Knowing LLC, with collaborator Nicholas Chen. It explored how to define languages with grammars, and how to use those definitions to translate between languages.

This repository keeps the project's papers, slides, grammars and examples in one place. It is saved as past work and is no longer being developed.

## History

1. **Left recursion in packrat parsers.** While taking a class, Jamie found a way for a forward parser to support left recursion. This led to the paper "Packrat Parsers Can Support Left Recursion" by Alessandro Warth, James R. Douglass and Todd Millstein (PEPM 2008, [doi:10.1145/1328408.1328424](https://doi.org/10.1145/1328408.1328424)). Alessandro Warth went on to create OMeta as part of his dissertation work at UCLA.
2. **Shortcut Parser.** Jamie then designed his own parser. See [shortcut-parser](shortcut-parser).
3. **Contextual Attributed Translation (CAT).** A language for describing translations. See [cat](cat).
4. **Language of Languages.** Jamie changed direction and built Language of Languages on a version of OMeta. Nicholas Chen collaborated on the project, co-presented it with Jamie, and made its website. It was presented at SPLASH 2011.
5. **Browser Workbench.** The Language Workbench runs completely in a web browser. People load a language definition and use it to translate.
6. **Client and server version.** The Workbench was later split into a user interface and a Node.js server with an API.
7. **Archive.** Large language models have changed how language translation is done, so work based on grammars and parsers stopped here.

## Code

| Repository | What it is |
|---|---|
| [LanguageWorkbench](https://github.com/jamiedouglass/LanguageWorkbench) | Workbench that runs completely in the browser ([open it](https://jamiedouglass.github.io/LanguageWorkbench/)) |
| [LoLsWorkbench](https://github.com/jamiedouglass/LoLsWorkbench) | User interface for the client and server version |
| [LoLsServer](https://github.com/jamiedouglass/LoLsServer) | Node.js server for the client and server version |
| [LoLsOMetaJS](https://github.com/jamiedouglass/LoLsOMetaJS) | Metalanguage for Language of Languages, based on OMeta/JS |
| [ometa-js-language](https://github.com/jamiedouglass/ometa-js-language) | Fork of OMeta/JS |
| [LanguageOfLanguages](https://github.com/Research-on-Knowing/LanguageOfLanguages) | Project website, with the SPLASH 2011 paper and Pharo Smalltalk download |

## What is in this repository

| Folder | Contents |
|---|---|
| [shortcut-parser](shortcut-parser) | Shortcut Parser paper, notes and slides |
| [cat](cat) | CAT report, slides and grammars |
| [design](design) | Design principles, development plan, OMeta JS manual and an introduction to language workbenches |
| [papers](papers) | Two papers written for SPLASH 2010, with figures |
| [presentations](presentations) | Slides and poster, 2011 to 2015 |
| [languages](languages) | Language definitions: Clite, Extended Backus-Naur Form and Java samples |
| [examples](examples) | Workbench demos, including JSON, XML and CSV translation |

Files ending in .pages and .key open in Apple Pages and Keynote.

## Related work

- Bryan Ford's packrat parsing work, which the left recursion paper builds on
- [OMeta/JS](https://github.com/alexwarth/ometa-js) by Alessandro Warth
- Bret Victor's talk "Inventing on Principle", used in the 2014 Future of Programming presentation

## Copyright

Some presentations and papers were written while Jamie Douglass worked at Boeing, and some carry a Boeing copyright notice. They are shared here by their author, with those notices left in place.

Read more at [Insights on Knowing](https://www.researchonknowing.com/insights/).
