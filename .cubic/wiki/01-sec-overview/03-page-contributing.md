---
title: "Contribution Guidelines"
wiki_page_id: "page-contributing"
---

<details>
<summary>Relevant source files </summary>

The following files were used as context for generating this wiki page:

- [assets/packages/ckeditor/lang/th.js](assets/packages/ckeditor/lang/th.js)
- [assets/packages/ckeditor/lang/ja.js](assets/packages/ckeditor/lang/ja.js)
- [assets/packages/ckeditor/lang/fa.js](assets/packages/ckeditor/lang/fa.js)
- [assets/packages/ckeditor/lang/ka.js](assets/packages/ckeditor/lang/ka.js)
- [assets/packages/ckeditor/lang/is.js](assets/packages/ckeditor/lang/is.js)
</details>

# Contribution Guidelines

The A11yFirst Project modifies the CKEditor WYSIWYG editor to ensure that the content authoring process proactively results in accessible web documents. Contributors focus on preventing accessibility problems by prompting users for critical information during the creation of links, images, and structural blocks.

Sources: [assets/packages/ckeditor/lang/th.js:1](assets/packages/ckeditor/lang/th.js#L1), [assets/packages/ckeditor/lang/ja.js:1](assets/packages/ckeditor/lang/ja.js#L1)

## Accessibility Authoring Standards

Contributors must adhere to the A11yFirst philosophy, which prioritizes document structure over visual styling to ensure content is perceivable by all users, including those with disabilities.

### Structural Requirements
Authoring modifications must support the following structural components:
*  **Headings**: Use H1 for document titles and H2 through H6 for nested subsections to enable assistive technology navigation.
*  **Lists**: Implement numbered lists for ordered sequences and bulleted lists for unordered groupings to convey hierarchical semantics.
*  **Tables**: Provide row and column headers to allow users of assistive technologies to understand structural relationships within tabular data.

Sources: [assets/packages/ckeditor/lang/th.js:1](assets/packages/ckeditor/lang/th.js#L1), [assets/packages/ckeditor/lang/fa.js:1](assets/packages/ckeditor/lang/fa.js#L1)

### Media and Navigation Guidelines
When contributing features for images and links, ensure the following logic is enforced:
*  **Alternative Text**: Succinctly describe image function and content in under 100 characters.
*  **Long Descriptions**: Place detailed descriptions for complex images (charts, diagrams) adjacent to the image in the document.
*  **Link Display Text**: Use descriptive, unique text that starts with keywords and describes the target; avoid ambiguous phrases like "Click Here".

Sources: [assets/packages/ckeditor/lang/ka.js:1](assets/packages/ckeditor/lang/ka.js#L1), [assets/packages/ckeditor/lang/is.js:1](assets/packages/ckeditor/lang/is.js#L1)

## Contribution Workflow and Roles

The project follows a specific workflow to integrate UX design, usability testing, and technical development.

### Authoring Flow
The following diagram represents the logic required when adding content to ensure accessibility compliance:

```mermaid
flowchart TD
    Start[User Adds Content] --> Element{Select Element Type}
    Element -->|Image| AltText[Prompt for Alt Text]
    Element -->|Link| DescText[Prompt for Descriptive Text]
    Element -->|Heading| Nesting[Enforce Correct Heading Level]
    AltText --> Validation{Validate Input}
    DescText --> Validation
    Nesting --> Validation
    Validation -->|Pass| Output[Generate Accessible HTML]
    Validation -->|Fail| Correction[Prompt for Correction]
    Correction --> Validation
```

This diagram illustrates how the system prompts authors to provide mandatory accessibility metadata.

Sources: [assets/packages/ckeditor/lang/th.js:1](assets/packages/ckeditor/lang/th.js#L1), [assets/packages/ckeditor/lang/ja.js:1](assets/packages/ckeditor/lang/ja.js#L1)

### Project Contributor Matrix
Contributors are categorized by their primary responsibilities within the A11yFirst ecosystem.

| Contributor | Roles |
| :--- | :--- |
| Lucy Chang | UX, Usability Testing |
| Jon Gunderson | Requirements, Development, Usability Testing, Project Management |
| Nicholas Hoyt | UX, UI Design, Development, Usability Testing, Project Management |
| JaEun Jemma Ku | Requirements, Usability Testing, UI Design, Project Management |
| Mark McCarthy | UX, Usability Testing |
| Robert Slater | Requirements |

Sources: [assets/packages/ckeditor/lang/th.js:1](assets/packages/ckeditor/lang/th.js#L1), [assets/packages/ckeditor/lang/fa.js:1](assets/packages/ckeditor/lang/fa.js#L1)

## Technical Implementation and Source Code

The project modifications are implemented as plugins and configuration changes within CKEditor 4. Contributions to the codebase are managed through GitHub.

### Key Components
*  **A11yFirst Editor**: A collection of modifications to the base CKEditor.
*  **Plugin Infrastructure**: Uses plugins like `a11yfirsthelp` to provide authoring guidance.
*  **Localization**: Language files (e.g., `th.js`, `ja.js`, `fa.js`) map accessibility labels and help text across different locales.

Sources: [assets/packages/ckeditor/lang/th.js:1](assets/packages/ckeditor/lang/th.js#L1), [assets/packages/ckeditor/lang/ka.js:1](assets/packages/ckeditor/lang/ka.js#L1)

### Code Standards
Developers must ensure that:
*  Visual styling for paragraph formats is predetermined to free authors to focus on document structure.
*  Inline visual styling (e.g., font size changes) does not replace semantic heading levels.
*  Keyboard shortcuts (e.g., ALT 0 for help) are maintained and documented for accessibility.

Sources: [assets/packages/ckeditor/lang/th.js:1](assets/packages/ckeditor/lang/th.js#L1), [assets/packages/ckeditor/lang/is.js:1](assets/packages/ckeditor/lang/is.js#L1)

## Summary

The Contribution Guidelines for the A11yFirst components within this project emphasize a proactive approach to accessibility. By focusing on semantic structure, descriptive metadata for media, and collaborative UX/Development roles, contributors ensure that the editor produces content that is legally compliant and universally usable. Significant project information and source repositories are maintained at the A11yFirst GitHub organization.

Sources: [assets/packages/ckeditor/lang/th.js:1](assets/packages/ckeditor/lang/th.js#L1), [assets/packages/ckeditor/lang/fa.js:1](assets/packages/ckeditor/lang/fa.js#L1)
