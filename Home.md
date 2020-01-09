## What is the JTR
The Joint Travel Regulations governs how the uniformed services and civilian employees of the DOD travel.

The work and recommendations documented in this repository are a follow up from the JTR prototype from our [path analysis at the end of FY18](https://github.com/defense-travel-management-office/dtmo-jtr-prototype). The last prototype was a 2-day build using a Jekyll template from previous 18F projects that was designed to test the value of a web-based JTR.

## How the JTR is used

During our research, we found that the JTR had two primary uses:

- As a reference guide for administrators, travelers, and officials trying to understand and follow travel policy.
- An arbiter of policy for auditors and others with oversight powers.

This means that most but not all users are looking for current guidance. Auditors and other oversight officials (including Congress members) will often ask for historical policy, but there are times where travelers are looking for historical policy and guidance.

## How the JTR is currently managed, edited, and published

Currently the JTR is managed and edited as `.docx` files for every chapter. Every month they are combined into a single document and published as a PDF on the DTMO website. This is often a time-consuming task and involves a lot of manual updates and fixes because the JTR includes a lot of anchor links and other navigation elements are hard to maintain in Word.

## Choosing Akoma Ntoso as the canonical format for the JTR

We suggest using a flavor of [Akoma Ntoso](http://www.akomantoso.org/) (AKN), an international XML standard for representing government documents, with a focus on staying consistent with US Legislative Markup—[further discussion](https://github.com/18F/dtmo-jtr-akn-test/wiki/Choosing-AKN-as-a-standard-format).

## Migrating the JTR from `.docx` to AKN
![A flowchart of the recommended process of exporting the JTR from .docx to AKN.](https://github.com/18F/dtmo-jtr-akn-test/blob/master/wiki-docs/word-to-akn.png?raw=true)

We recommend using mammoth.js with a custom style map to export the JTR from .docx to Markdown and then creating our own fork of md2an to export to Akoma Ntoso (AKN). While this is not the most flexible solution, it is the best balance of flexibility and efficiency for the JTR team’s limited development resources.
See [Migrating from Word to AKN](https://github.com/18F/dtmo-jtr-akn-test/wiki/Exporting-Word-to-AKN) for next steps, and more details on the migration process.

## Editing the JTR in AKN and git

While XML can be an intimidating format for non-technical editors, we recommend an MVP of using a text editor such as [Atom](https://atom.io/) (or another text editor that is approved for DOD use) with a git repository to track changes and versions. This allows for distributed editing and collaboration, as well as contextual comments for changes and major versions without having to navigate a complicated ATO process for a database-backed system such as the [OMB Policy Library](https://github.com/18F/omb-eregs).

With more resources, I would recommend using a browser-based editor such as [Code Mirror](https://codemirror.net/) that would also provide What You See is What You Mean functionality.

Since this system would use git to manage track changes and updates to the JTR, we would be able to use git commit messages as a way to record what changes happened and why for future reference.

[Add text about git annotations and tracking changes.]

## Publishing

One of the benefits of using AKN as the canonical format for the JTR is that the structure of the document becomes much easier to publish and update in many different formats. The most common way to transform XML to other formats is through [XSLT (eXtensible Stylesheet Language Transformations)](https://en.wikipedia.org/wiki/XSLT). Once the XSLT is built and tested, 

![Flowchart of the new publishing process for AKN to HTML and print.](https://github.com/18F/dtmo-jtr-akn-test/blob/master/wiki-docs/publishing.png?raw=true)

### Publishing to HTML

During this project we were able to successfully tested a [proof of concept](https://github.com/18F/dtmo-jtr-akn-test/blob/master/src/akn-to-html.xsl) that was able to transform a section of the JTR into HTML. With XSLT we would also be able to automate many features that are currently manually created in the Word document and PDF including:

- Automatically numbering sections, subsections, figures, and lists.
- Automatically generating unique anchors and links for every paragraph in the document—including potentially creating canonical links for different versions of the document.

### PDF and low/no bandwidth usages

It is also necessary that people without internet connections and in low-bandwidth situations have a way to use a copy of the JTR. There are several methods that could be used to publish offline or printable versions of the JTR including:

- Converting to epub.
- Producing XML for InDesign.
- Producing LaTeX to typeset to PDF.
- Using the web version with print stylesheet for PDF.

## Long-term vision

- Visual version tracking and comparison.
- Transparency and auditing tools
- Editorial tools
- Offline and low-bandwidth viewing







