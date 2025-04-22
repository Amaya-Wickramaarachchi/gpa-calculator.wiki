# CI/CD Pipeline
- **Trigger**: Push/PR to main.
- **Steps**: Lint (`npm run lint`), Test (`npm run test`).
- **Quality Gates**: Build fails if linting or tests fail.
- **Security**: Dependabot for dependencies, ESLint for SAST.