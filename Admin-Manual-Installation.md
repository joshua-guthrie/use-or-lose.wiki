# Installation

Desktop installers contain the complete PyInstaller application bundles,
including their Python runtime. End users do not need Python, Git, compilers, or
the source repository.

For the unpublished Android app, see [Install a local build on a phone](Admin-Manual-Android-Development#install-a-local-build-on-a-phone).

### Windows installation

Download the current stable release,
[UseOrLose-Setup-1.1.1-Windows-x64.exe](https://github.com/joshua-guthrie/use-or-lose/releases/download/v1.1.1/UseOrLose-Setup-1.1.1-Windows-x64.exe),
and run the installation wizard. It installs Use or Lose in
`C:\Program Files\UseOrLose`, registers it in Windows Installed Apps, creates a
Use or Lose Start menu folder, and offers an optional desktop shortcut.

For an unattended installation:

```bat
UseOrLose-Setup-1.1.1-Windows-x64.exe /S
```

Uninstall from Windows Installed Apps, the Start menu shortcut, or run:

```bat
"C:\Program Files\UseOrLose\Uninstall.exe" /S
```

Upgrades and uninstall remove application files only. Leave records, reports,
settings, and other user data remain in the user's application-data directory.
The installer is not code-signed, so Microsoft SmartScreen may warn about an
unrecognized publisher.

### Linux installation

Prebuilt Linux installers target x86-64 Ubuntu 22.04+ and Debian 12+ (GLIBC
2.35 or newer). They are built on pinned Ubuntu 22.04, audited for imported
GLIBC symbol versions, and launch-tested as released archives in independent
Ubuntu 22.04 and Debian 12 containers before publication. Both Calendar and
Analytics must render using the bundled runtime and preserve datastore hashes.
Newer build hosts must not silently raise this compatibility baseline; see
[PyInstaller's Linux portability guidance](https://pyinstaller.org/en/stable/usage.html#gnu-linux).
Install the current stable release with:

```bash
curl -fsSL https://raw.githubusercontent.com/joshua-guthrie/use-or-lose/master/installer/linux/install.sh | bash
```

For unattended installation:

```bash
curl -fsSL https://raw.githubusercontent.com/joshua-guthrie/use-or-lose/master/installer/linux/install.sh | bash -s -- --unattended
```

The bootstrap downloads the prebuilt archive and SHA-256 checksum from the
current stable GitHub release, verifies it, reads the exact build version
embedded in the archive, and then installs into
`/opt/use-or-lose/releases/<version>`. `/opt/use-or-lose/current` is switched only
after validation, and commands are linked beneath `/usr/local/bin`. The archive
contains its own Python runtime; the destination does not need Python, `pip`, a
virtual environment, Git, or build tools. When attached to a terminal, the
bootstrap shows download progress for the large archive; unattended and
redirected runs stay quiet. Use `--help` to see custom `--install-root` and
`--bin-dir` options.

Desktop installers are built and published on demand. The Linux archive and
its SHA-256 checksum are attached to the tagged GitHub release. The repository
hosts the bootstrap script and the build pointer. See the
[installer documentation](https://github.com/joshua-guthrie/use-or-lose/blob/master/installers/README.md).

### Related administrator pages

- [Architecture](Admin-Manual-Architecture) — how the installed apps share the accounting engine.
- [Class reference](Admin-Manual-Class-Reference) — the accounting core's classes, documented individually.
