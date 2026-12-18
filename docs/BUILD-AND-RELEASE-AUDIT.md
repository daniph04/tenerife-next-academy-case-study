# Build and release audit

Audit date: **11 August 2026**

> **Historical snapshot.** The checks and checklist below describe the August build. On 18 December 2026 the official website responded successfully over HTTPS (HTTP 200), so the August DNS failure is no longer the observed state. Dependency, contact-delivery and media-rights checks have not been repeated as part of this public-repository review.

## Commands executed

```text
npm install
npm run lint
npm run build
npm audit --json
```

## Results

| Check | Result | Meaning |
|---|---|---|
| Dependency install | Passed | 553 packages installed in the audited environment |
| Lint | Passed | The configured lint workflow completed without an error |
| Next.js production build | Passed | Compilation and TypeScript checks completed; 34 route outputs were reported |
| Desktop rendering | Passed for selected routes | Homepage, facilities, and Tenerife routes captured from the production build |
| Mobile rendering | Passed for selected route | Contact route reviewed at 390 × 844 |
| Public DNS | Failed | `tenerifenextacademy.com` and `www.tenerifenextacademy.com` did not resolve during the audit |
| Dependency advisory gate | Open | `npm audit` reported 1 low and 6 high advisories |

## Dependency findings

The audit reported findings involving:

- `@babel/core`;
- `brace-expansion`;
- `js-yaml`;
- `nanoid`;
- `next`;
- `postcss`;
- `sharp`.

Some are transitive dependencies. Severity alone does not prove exploitability in this application, but a passing build is not a security clearance. The correct next step is to review patched versions, test the dependency updates, and rerun the build and responsive checks.

## Release checklist

- [x] Lint passes
- [x] Production build passes
- [x] Key desktop routes reviewed
- [x] Key mobile route reviewed
- [x] Environment-based contact configuration present
- [x] Privacy and legal routes present
- [ ] Restore and verify public DNS
- [ ] Triage dependency advisories and retest
- [ ] Confirm image rights for experience media before public use
- [ ] Exercise the production contact flow with the live domain and verified sender
- [ ] Confirm analytics and Speed Insights in the production environment

## Screenshot provenance

The four screenshots in this repository were captured from the local production build on the audit date. They are evidence of rendered code at that point in time, not proof that the public domain was available.
