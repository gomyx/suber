# suber design notes

These design notes explain why suber keeps its copy chown report sorted, small and free of runtime dependencies.

Covers copy chown for Dockerfiles. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Build arguments declared before FROM are only visible to FROM lines, so this case is handled explicitly.
