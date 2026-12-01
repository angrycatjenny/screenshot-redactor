# Screenshot Redactor

A planned browser-based tool for redacting sensitive information from screenshots before sharing them in bug reports, documentation, and online discussions.

## Project status

**Planning stage — no working application or public release yet.** This repository documents the scope and roadmap for the first version.

## Goal

Make screenshot redaction simple and accessible, with image processing performed locally in the browser rather than uploading screenshots to a server.

## Planned first release

- Paste or open a screenshot.
- Select rectangular areas and cover them with solid opaque boxes.
- Copy or download the redacted image.
- Replace covered pixels in exported images rather than retaining editable overlays.
- Provide keyboard-accessible controls and clear instructions.

## Roadmap

- [ ] Build image input and preview.
- [ ] Add region selection and opaque redaction.
- [ ] Implement flattened image export and clipboard support.
- [ ] Test that exported images contain replaced pixels in covered regions.
- [ ] Publish a usable version and gather early user feedback.

## Contributing

Feedback on the proposed workflow, accessibility needs, and edge cases is welcome through GitHub Issues. Please use synthetic examples rather than screenshots containing private information. Development setup instructions will be added when implementation begins.
