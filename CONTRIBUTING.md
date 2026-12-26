# Contributing

Comments, corrections and proposals are welcome.

- **A question, or a draft that does not match what a running node does**: open an issue.
- **A security problem**: write to <security@fips.network> first, not in a public issue.
- **A mistake in a published FRC**: open an issue that names the FRC and section, and says what is wrong.
- **A change to a draft**: open an issue, or a pull request with the new text.
- **A new FRC**: open a pull request that adds `drafts/draft-<short-title>.md`. For anything large, open
  an issue first, so that nobody writes a long document in vain.
- **An assigned value**: see the [registry page](registries.md).

The editor decides what is accepted ([FRC-0001](frc-0001-the-frc-process.md)).

## Writing a draft

- Say what things are, how they behave and what is required, in that order. Explain each thing, and what it
  is for, before giving its rules.
- Write for someone who has never seen the reference implementation, and never refer to its code.
- Specify the wire format and the behavior another node can observe. Leave everything else to the
  implementer.
- For a standard, include test vectors for the wire format
  ([FRC-0002](frc-0002-how-to-read-an-frc.md), Section 6). For behavior, ask how a test could see each
  rule from outside. If none could, it is often a rule about the inside of a node.
- Include an abstract, the body, security considerations and references.
- Use plain Markdown, no HTML, and numbered sections. The editor will fix the formatting.
- Start from the front matter of an existing FRC, with `draft` as the number.

## License of contributions

By submitting a contribution, you agree that it is licensed under the same terms as the repository:
CC BY 4.0 for document text, and the MIT License for code components, as defined in [LICENSE](LICENSE).
If you know of a patent that covers what you propose, say so.
