# veyxon-registry

Official package registry for the [VEYXON programming language](https://github.com/piyushverma70/VEYXON_Language).

## Layout

- `index/<name>.json` — one index entry per package (versions, download path, SHA-256 checksum, source repository).
- `packages/` — official package tarballs published by the VEYXON project.

Community packages stay in their authors' own git repositories; their index
entry here points back to that repository via the `repository` field.

## Install

```sh
veyxon pkg install hello_lib
```

The VEYXON CLI reads this registry by default
(`https://raw.githubusercontent.com/piyushverma70/veyxon-registry/main`)
and verifies the SHA-256 checksum before installing. Override with
`VEYXON_REGISTRY_URL` for a mirror or local test registry.

## Publish

```sh
cd my_package
veyxon pkg publish --registry-dir <registry-clone> --repository <your-git-url>
```

Then commit the registry directory. Duplicate versions are rejected.

## Limits (honest)

- No hosted server or accounts yet — this git repository is the registry.
- Index entries are unsigned; trust comes from the checksum in the index and
  the source repository it points to. Review packages before using them.
- Registry Terms of Service / Privacy Policy will be published before the
  public launch for third-party submissions.

VEYXON — Created by Piyush Verma.
