## Recommendation (tl;dr)
We recommend using [mammoth.js](https://github.com/mwilliamson/mammoth.js) with a custom style map to export the JTR from `.docx` to Markdown and then creating our own fork of [md2an](https://github.com/pdis/md2an) to export to Akoma Ntoso (AKN). While this is not the most flexible solution, it is the best balance of flexibility and efficiency for the JTR team’s limited development resources.

## Next steps

Currently, all the lists in the JTR are paragraphs with manual numbering rather than using Word’s list semantics—while it would be possible to change that in the Word document, it would be faster to update the lists in the Word document before exporting. (I recommend doing this regardless of what method we choose.) The next step that the policy team can start without support from a development team is to update all the lists in the JTR `.docx` file to use Word lists. This will add semantics markup that will make it easier to convert to AKN.

## The detailed version

### Background
One of the hardest parts of moving the Joint Travel Regulations to a digital-first format is exporting the content out of `.docx` format into something that is semantic and machine-readable.

### Tools and methods explored
We explored several potential paths for exporting the JTR from Word into AKN, including directly transforming the XML metadata within .docx files.

#### mammoth.js and md2an (recommendation given the JTR team’s current capabilities)
This uses two separate tools for migrating the JTR from Word to AKN.

1. **Using mammoth.js to export from Word to Markdown**. This step simplifies the Word document while retaining much of the semantics of the styles. It will still require some manual processing afterward to remove extraneous Word markup. 
  - Using mammoth with a [custom style map](https://github.com/mwilliamson/mammoth.js#custom-style-map) would allow us to use Word styles to add semantic meaning to the titles and headings.
  - Since Markdown does not allow for lists with multiple paragraphs, 
  - In my experiment, I found that many section headings included a lot of unnecessarily anchors that may need to be removed at this step.
1. **Customize [md2an](https://github.com/pdis/md2an) to export the Markdown file to AKN**. md2an is specifically use to convert markdown to Akoma Ntoso. However, while the structure is similar, PDIS uses it to mark up public statements rather than policy documents, which means we would need to customize it to generate markup for policy documents.

(Note: this is similar to the method used in Taiwan for marking up their transcripts and documents in Akoma Ntoso.  Markdown as their canonical format, which would not work for the JTR.)

#### Pandoc (second place candidate)
A second option is building a custom writer to export for [Pandoc](http://pandoc.org/), which is a universal document converter (a tool that lets you convert documents from one format to another).

#### Transforming `docx` XML with XSLT (not recommended)
`.docx` files are actually `.zip` archives with a specific folder structure and XML metadata, this means that it is possible to uncompress and directly modify and export the XML data. However, because of the extra markup that Word adds the the documents, editing and exporting the content of the document would be an extremely tedious, time consuming, and manual process.

#### Comparison of methods

Tool|Benefit|Disadvantage
----|-------|------------
mammoth.js and md2an|Less custom code, less human intervention on the .docx document, |Requires multiple steps.
Pandoc|Single step process, a custom writer for exporting from Word could potentially allow |Requires knowledge of [lua](http://www.lua.org/)
XSLT transformations|Directly transforms `.docx` XML to AKN, potential to make this a repeatable process|Writing workable XSLT requires specialized knowledge of XSLT and `.docx`-flavored XML and would be extremely tedious. Everything would have be custom-written and would not be able to reused for other projects. 

Regardless of method, tables will likely require some manual effort to make sure they are migrated properly.

## Further considerations

While AKN provides a standard document architecture and set of schema, it is flexible in how strict document mark up needs to be. This means that the development and policy team will need to decide how granular and strictly the document should be marked up.

While discussing the markup format with the policy team, they mentioned that there was flexibility to simplify parts of how the JTR flows—such as the use of notes and asides—to simplify how the markup is maintained in the future.

### Styles
The following are a compilation of styles found in the JTR (this may not capture every minor custom case, but does include every major style)

- Heading 1 – Document Title
  - Centered, All Caps, Bold
- Heading 2 – Chapter Title, Child of Document Title - Size
  - Centered, All Caps, Bold
  - Additional use cases 
    - Page Titles – TOC/Cover letter/Appendix
    - Document Subtitle
- Heading 3 – Part Title, Child of Chapter - Size
  - Centered, , All Caps, Bold
- Heading 4 - Section Title, Child of Part - Size
  - Left-Justified, All Caps, Bold
- Heading 5 – Paragraph Title, Child of Part - Indent/Size
  - Left-Justified, Tile Case, Bold
- Body 1 – Normal Text, Child of Paragraph
  - Sentence Case
- Body 2 – Sub-Paragraph Title
  - All Caps, Bold
- Body 3 – List Item Title / Paragraph Emphasis
  - Title Case, Underlined
- Body 4 – Hyperlinked Text
  - Sentence Case, Blue, Underlined

- Unique Use Cases:
  - Note (separate paragraph separated by lines above and below)
  - Ordered Lists [A.B.C. > 1.2.3. > a.b.c. > (1)(2)(3)] 
    - List items can have multiple paragraphs in them
    - List item title
    - List item
- Table Components:
  - Table Heading Row
    - Table Subheading Row
  - Grouped Column Titles
    - Individual Column Titles
  - Individual Row Titles – Typically 1-N
  - Cell

