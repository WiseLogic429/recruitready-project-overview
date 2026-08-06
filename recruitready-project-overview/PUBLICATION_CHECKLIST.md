# Public Repository Publication Checklist

Complete every item before creating or pushing the public GitHub repository.

## Content review

- [ ] The project owner has approved the public case-study wording.
- [ ] Responsibilities and attribution accurately reflect all contributors.
- [ ] Contract, employer, client, and branding restrictions have been reviewed.
- [ ] No confidential or proprietary implementation details are described.
- [ ] No private prompts, scoring weights, business rules, or provider routing are included.

## Data and screenshot review

- [ ] All examples and screenshots use fictional demonstration data.
- [ ] No real resume, job application, user, client, or employer data is present.
- [ ] Images contain no URLs, browser tabs, logs, identifiers, tokens, billing details, or account information.
- [ ] Image metadata has been removed before publication.
- [ ] Every screenshot has explicit project-owner approval.

## Repository safety review

- [ ] The repository was created separately from the private production repository.
- [ ] No production Git history, submodules, archives, build artifacts, or copied source files are present.
- [ ] No `.env` file, credential, OAuth secret, service token, API key, or private URL is present.
- [ ] Git history was inspected before the first public push.
- [ ] GitHub secret scanning and push protection are enabled where available.
- [ ] Repository visibility is confirmed as public only after every prior check passes.

## Final verification commands

Run equivalent checks appropriate for your environment before publishing:

```text
Review every tracked file.
Search tracked content for secrets, credentials, private URLs, and personal data.
Inspect the complete Git history.
Confirm that only documentation and approved fictional assets are tracked.
```

Do not publish if any item remains uncertain. Resolve the uncertainty with the project owner or applicable agreement first.
