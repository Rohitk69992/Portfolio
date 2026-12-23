# Portfolio recovery

Next.js serves the portfolio from src/app/page.tsx with static assets, GitHub integration and contact delivery.

## Source record for 2026-12-23

[Portfolio](https://github.com/Rohitk69992/Portfolio) on `main` at `ea62ca6173b929445aa4bf424af53bab7432502c` is the inspected source before this guide. Source date 2026-10-07T17:17:23+05:30. A commit identifies source, not a last known passing build.

The audit used the remote tree. A corresponding working Git checkout was not verified. Private runtime settings and local-only progress remain unknown.

## Fresh Windows checkout

Install Git for Windows and PowerShell. Authenticate with an authorized account using Git Credential Manager. Install Node.js and npm. Follow the package engine constraints and lockfile. Start in a new parent directory. Review storage and network requirements before fetching a full clone. Stop after any failed command.

```powershell
$source = "ea62ca6173b929445aa4bf424af53bab7432502c"
git clone --branch main https://github.com/Rohitk69992/Portfolio.git Portfolio
if ($LASTEXITCODE) { throw "Clone failed" }
Set-Location Portfolio
git switch -c recovery-$($source.Substring(0,8)) $source
if ($LASTEXITCODE -or (git rev-parse HEAD) -ne $source) { throw "Source check failed" }
git status --short
```

## Dependencies and private inputs

GitHub language inventory includes TypeScript, TeX, CSS, JavaScript. Inspect `package-lock.json`, `package.json` for versions and build requirements. Do not commit recovered settings or data. Use a separate encrypted store for irreplaceable inputs. No external backup ID or validated restore was established.

`package.json` declares `clsx ^2.1.1`, `lucide-react ^0.475.0`, `next 14.2.24`, `react ^18.3.1`, `react-dom ^18.3.1`, `resend ^6.30.0`, `tailwind-merge ^2.6.0`.

Configuration names found in settings or examples include `CONTACT_RECEIVER_EMAIL`, `RESEND_API_KEY`, `RESEND_FROM_EMAIL`. Check defaults and required fields for your selected services.

Review .env.example and put privately restored values in .env.local. Keep GitHub access read-only and limit Resend to a sandbox recipient during testing. Inspect public assets and the contact route before deploying. The production start script requires a completed build.

## Rebuild the environment

Work in a new checkout. Review package scripts before installation. Use the same PowerShell session for the checks below.

```powershell
npm ci
```

## Checks and startup

Run checks first.

```powershell
npm run lint
npm run build
```

Continue with the following commands after resolving the prerequisites above.

```powershell
npm run dev
```

## Next development task

Check the home page, project links and contact validation with external delivery disabled. Run npm run start after the build to rehearse production locally. No standalone test script was identified.

## Verification and troubleshooting

PARTIALLY VERIFIED. The default branch, source object, tracked paths and available implementation were inspected. Runtime behavior and the last fully working state are unverified. All other installation, service, data recovery and test steps are DOCUMENTED BUT NOT EXECUTED. If a file is missing, compare git ls-tree -r --name-only HEAD with the expected path and check the private manifest. On version conflicts, compare the active runtime and dependency pins before changing any lockfile. Preserve the failing copy and diagnostic output privately.
