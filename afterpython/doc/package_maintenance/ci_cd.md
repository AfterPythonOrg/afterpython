[PyPI]: https://pypi.org/
[CodeQL]: https://codeql.github.com/

# CI/CD Pipelines
Currently, `afterpython` only supports GitHub Actions for CI/CD pipelines.

## GitHub Actions
Inside `.github/workflows/`, you'll find the following workflows:

### `ci.yml`
Runs linting and formatting with ruff, type checking with ty (`ap check`), runs tests with pytest and builds the package and verifies it can be installed with `uv build`.
The ruff and ty checks only run if you set up `afterpython/ruff.toml` and `afterpython/ty.toml` respectively.

### `release.yml` (optional)
Releases your package to [PyPI] and GitHub.

`release.yml` is only created if you agree to it during `ap init`.

See [PyPI and GitHub Releases](./package_releases.md#pypi-and-github-releases) for more details.

### `deploy.yml`
Deploys your project website to GitHub Pages.

### `codeql.yml` (optional)
Scans your code and your workflow files for security problems with [CodeQL], see [Security Scanning](#security-scanning).

### `audit.yml` (optional)
Checks the versions in `uv.lock` for known vulnerabilities, see [Security Scanning](#security-scanning).

### `test-latest-deps.yml` (optional)
Runs your tests every Monday with the latest versions of your dependencies.

`ci.yml` tests the versions in your lock file, but someone who installs your package gets the latest versions it allows. If a new release of a dependency breaks your package, this workflow fails, even though nothing changed in your project.

The updated versions are not committed, and a failure doesn't block pull requests or releases. You can also run it by hand in **GitHub → Actions → Test Latest Dependencies → Run workflow**.

```{note}
GitHub disables scheduled workflows in public repos after 60 days without any repo activity. You can enable them again in the **Actions** tab.
```

### `dependabot.yml` (optional)
Automatically updates GitHub Actions versions.


---
## Branch Protection Rules
To create default branch protection rules:
1. install GitHub CLI
    - on macOS: `brew install gh`
    - on Linux: https://github.com/cli/cli/releases
    - on Windows: https://cli.github.com/
2. authenticate with GitHub CLI by running `gh auth login`
3. run `ap init-branch-rules`, this will create **3 branch protection rules** (a ruleset named `afterpython-default`) for your `main` branch.
    - No Force Pushes
        - Prevents overwriting history on the main branch.
	- No Branch Deletion
        - Protects the main branch from being deleted.
	- CI Status Checks (before the branch can be updated)
        - Requires the CI jobs `lint`, `test`, `build` and `typecheck` to pass before any update (push or PR merge) is allowed.

You can view them in **GitHub → Settings → Rules → Rulesets**


---
## Security Scanning
Both workflows also run every Monday, because new problems are found in code that didn't change. To add them to an existing project, run:
```bash
ap update workflows --codeql --audit
```

### Your Code
`codeql.yml` scans your code and your workflow files with [CodeQL] on pushes and pull requests to `main`. The results are in **GitHub → Security → Code scanning**.

- Code scanning is only free for public repos, so `codeql.yml` skips private ones.
- If you turned on CodeQL's **default setup** in the repo settings, turn it off before using `codeql.yml`, GitHub doesn't accept results from both.

### Your Dependencies
`audit.yml` runs `uv audit` when `uv.lock` changes. It fails if a locked version has a known vulnerability, and shows the version that fixes it. To update that package, run:
```bash
uv lock --upgrade-package <package>
```

- A failure doesn't block pull requests or releases: it's not one of the required checks in the [branch protection rules](#branch-protection-rules), since there may be no fixed version yet.
- It only reads `uv.lock`, projects without one are skipped.
- GitHub's **Dependabot alerts** are a good addition, they can also open a pull request with the fix. Turn them on in the security section of your repo settings.

---
## Code Coverage 🚧
