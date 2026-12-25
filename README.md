# LattesXtractor

**A Java tool that turns Lattes Platform curricula into researcher collaboration networks and structured data for scientometric analysis.**

The [Lattes Platform](https://lattes.cnpq.br/) is the curriculum database of researchers maintained by CNPq, Brazil's National Council for Scientific and Technological Development. It holds a rich record of scientific output, but that information is not ready for network or institution-level analysis. LattesXtractor was built to close this gap.

This project is the technological product of the Professional Master's dissertation *"Solução tecnológica para produção e análise de uma rede de colaboração a partir de dados da Plataforma Lattes"* (A technological solution for building and analyzing a collaboration network from Lattes Platform data), Federal University of São Paulo (UNIFESP), 2019.

## How it works

LattesXtractor is not an all-in-one crawler. It builds on [scriptLattes](http://scriptlattes.sourceforge.net/), which harvests the curricula, and focuses on processing and analyzing the data.

<p align="center">
  <img src="InteroperabilidadeLattesXtractor-ScriptLattes.png" alt="Interoperability between scriptLattes and LattesXtractor">
</p>

1. **Harvest:** scriptLattes downloads the curricula listed in its configuration file and saves them as XML (`database.xml`).
2. **Load:** LattesXtractor parses that XML into Java objects in memory.
3. **Analyze:** researchers are linked according to the joint publications recorded in their curricula.
4. **Export:** the collaboration network is saved as a `.gexf` file, ready to explore in [Gephi](https://gephi.org/).

### Processing flow

```mermaid
flowchart TB
    subgraph SL["scriptLattes"]
        direction LR
        LP["Lattes<br/>Platform"] --> H["Harvest<br/>curricula"] --> X["database.xml"]
    end
    subgraph LX["LattesXtractor (Java)"]
        direction LR
        P["Parse XML<br/>(XStream)"] --> O["Researcher<br/>objects"] --> R["Link<br/>co-authors"] --> G["Export<br/>GEXF"]
        O --> V["Researcher<br/>list"]
    end
    SL --> LX
    LX --> GE["Gephi<br/>network analysis"]
```

Instead of producing a single static report, LattesXtractor exposes the data through a simple programming interface, so developers can create their own analyses, statistics, visualizations and export formats.

## Features

- Graphical interface to load the scriptLattes XML file
- Researcher list and visualization
- Collaboration network export to Gephi (GEXF)
- Option to abbreviate researcher names

<p align="center">
  <img src="LAttesXtractor.png" alt="LattesXtractor">
</p>

## Case study

The tool was applied to the thesis advisors of **10 graduate programs** in the CAPES *Medicina III* evaluation area at UNIFESP (**149 researchers**, after removing duplicates).

- The largest group (38.26%) collaborated with 2 to 5 other researchers.
- 10.74% had no co-authorship with anyone in the selected programs.
- Viewed as a single network, the researchers formed eight communities, showing ties between programs that are not visible when each one is analyzed on its own.

These results can support decision-making in graduate programs, including preparation for CAPES evaluations.

<p align="center">
  <img src="AnaliseDeRede01.png" width="400" alt="Network analysis 1">
</p>

<p align="center">
  <img src="AnaliseDeRede02.png" width="400" alt="Network analysis 2">
</p>

## Built with

Java 1.7, Apache Ant / NetBeans, XStream, Prefuse, Apache Jena, Apache Lucene and Apache Commons Lang.

## Getting started

1. Run [scriptLattes](http://scriptlattes.sourceforge.net/) for your group of researchers, using a version that produces XML output.
2. Open this project in NetBeans and update the library paths to the JAR files in `_framework_compilacao/` (the project settings contain absolute paths from the original development machine).
3. Run the class `br.xtractor.gui.LattesStractorMainGui.LattesXtractorGui`.
4. Load the XML file and export the network to Gephi.

## Limitations

- Lattes curricula are filled in by the researchers themselves, so records may be incomplete or inaccurate, which affects the results.
- The tool depends on the output of scriptLattes, and some data may need further cleaning.

## Future work

- A native data extraction engine for the Lattes Platform
- A relational database to track scientific output over time
- Web-ready dashboards with researcher and program profiles
- Tag clouds and text mining of publications to map areas of expertise

## Project history

In 2013–2014 I worked on adding XML output to scriptLattes and proposed the feature to its author, Prof. Dr. Jesús P. Mena-Chalco, at a bibliometrics and scientometrics conference in Gramado, Brazil. After receiving many requests for different kinds of scientometric analysis, I saw the opportunity to build a dedicated tool on top of that XML, which became my Master's research project.

## Academic information

- **Author:** Richard William Valdivia
- **Program:** Professional Master's in Technology, Management and Eye Health, Escola Paulista de Medicina, UNIFESP
- **Advisor:** Prof. Dr. Maria Elisabete Salvador Graziosi
- **Co-advisor:** Prof. Dr. Fábio Luís Falchi de Magalhães

## Links

- [Record in the UNIFESP Institutional Repository](http://repositorio.unifesp.br/handle/11600/57106)
- [Download the dissertation (PDF, in Portuguese)](https://repositorio.unifesp.br/server/api/core/bitstreams/0b3b291a-d946-407f-9f9d-49e9929b4299/content)

## License

GNU General Public License, version 2 or later, as stated in the source file headers.
