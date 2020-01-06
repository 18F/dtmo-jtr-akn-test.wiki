# Project background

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

We suggest using a flavor of [Akoma Ntoso](http://www.akomantoso.org/) (AKN), an international XML standard for representing government documents.

### Benefits of AKN
By using AKN as the canonical format, we can create a single-stream a Create Once Publish Everywhere strategy to publish and distribute to many different media and formats with minimal extra effort. This means that once a policy document is in AKN, publishing to the the web using HTML, generating PDFs for print, or even producing special offline versions (as a an offline HTML app) becomes relatively simple with minimal upkeep and updates to each version can be automated.

Further, in consultation with the JTR team, many of the features that are cumbersome when maintaining and using the Word document and PDFs can be automated (such as numbering and providing anchor links for every chapter and section), providing searchable versions, providing links within a document while providing guidance, as well as providing timely updates without overburdening limited IT resources.

### Drawbacks of using AKN

There are two main drawbacks to using AKN.

1. **XML is a technical format with a bit of a learning curve**, especially for users who are used to stylistic editors and formats (such as `.docx`) rather than semantic formats.
1. **Most editorial tools for AKN and XML can be cumbersome for non-technical users**. Most XML editors are text editors with semantic highlighting, and while there are What You See is What You Mean editors, they do not have many of the features people expect from word processors.

## Migrating the JTR from `.docx` to AKN
We recommend using mammoth.js with a custom style map to export the JTR from .docx to Markdown and then creating our own fork of md2an to export to Akoma Ntoso (AKN). While this is not the most flexible solution, it is the best balance of flexibility and efficiency for the JTR team’s limited development resources.
See [Migrating from Word to AKN](https://github.com/18F/dtmo-jtr-akn-test/wiki/Exporting-Word-to-AKN) for next steps, and more details on the migration process.

## Editing the JTR in AKN and git

While XML can be an intimidating format for non-technical editors, we recommend an MVP of using a text editor such as [Atom](https://atom.io/) (or another text editor that is approved for DOD use) with a git repository to track changes and versions. This allows for distributed editing and collaboration, as well as contextual comments for changes and major versions without having to navigate a complicated ATO process for a database-backed system such as the [OMB Policy Library](https://github.com/18F/omb-eregs).

With more resources, I would recommend using a browser-based editor such as [Code Mirror](https://codemirror.net/) that would also provide What You See is What You Mean functionality.


## Publishing
Once the 

### Publishing to HTML


- …to HTML
- …PDF and print.

## Long-term vision

- Visual version tracking and comparison.
- Transparency and auditing tools
- Editorial tools
- Offline and low-bandwidth viewing







