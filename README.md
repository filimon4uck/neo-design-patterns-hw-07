📢 Design Patterns – Homework 07: Composite and Bridge  
This is a homework assignment for the Design Patterns course.

✨ Description  
The goal of this homework is to implement a document generation system that allows creating a document composed of multiple nested blocks. There are three types of blocks: paragraphs, lists, and sections. Documents must be able to be saved and rendered in different formats: Markdown, HTML, and plain text.

The application architecture demonstrates clear separation of concerns:

- The document structure is modeled as a tree of elements, where `Section` is a node containing other elements.  
- Output formatting is delegated to separate renderer objects implementing a common interface.

This assignment illustrates two structural design patterns:

- **Composite** — implemented in the `Section` class, allowing the creation of a hierarchy of `DocNode` elements.  
- **Bridge** — implemented via the `DocRenderer` interface, which can be injected into any element to change the output format.

🛠 Features  
Implement a document generation system that:

- Allows creating paragraphs, lists, and sections.  
- Sections can contain other elements recursively (Composite pattern).  
- Rendering is delegated to `DocRenderer` objects (Bridge pattern).  
- Supports multiple output formats: Markdown, HTML, and plain text.  
- Can print to console or save to a file.

🧩 Design Patterns  

1. **Composite Pattern**  
   - Implemented in the `Section` class.  
   - Allows creating a tree structure of document elements (`Paragraph`, `List`, `Section`).  
   - Each element implements the `DocNode` interface with a `render(): string` method.  

2. **Bridge Pattern**  
   - Implemented via the `DocRenderer` interface.  
   - Different renderers (`MarkdownRenderer`, `HTMLRenderer`, `PlainTextRenderer`) can be injected into document elements.  
   - Decouples document structure from output formatting.

📁 File Structure  

```
src/
├── interfaces/ # Interfaces
│ ├── DocNode.ts # Base interface for document elements
│ └── DocRenderer.ts # Renderer interface
├── renderers/ # Renderer implementations
│ ├── BaseRenderer.ts # Base class for renderers
│ ├── HTMLRenderer.ts # HTML format
│ ├── MarkdownRenderer.ts # Markdown format
│ └── PlainTextRenderer.ts # Plain text
├── nodes/ # Document elements
│ ├── List.ts # List element
│ ├── Paragraph.ts # Paragraph element
│ └── Section.ts # Section element (Composite)
├── factories/ # Factories
│ └── RendererFactory.ts # Renderer factory
└── main.ts # Entry point
```

🚀 How to Run  

1. Install dependencies:  
```bash
npm install
```
2. Run the demo:  
```bash
npx ts-node ./src/main.ts <format> one of "html" "markdown" "plain" [output-file] "example output.txt"
```
