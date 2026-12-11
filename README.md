## user-chroot

Start a user space chroot with nix and disassemble it when the main program
terminates; It's similar to
[containers/bubblewrap on Github](https://github.com/containers/bubblewrap)

## Usage

```nushell
user-chroot {flags} <directory>
```

## Flags

- `-h`, `--help`: Display the help message for this command
- `-m`, `--mount_point <string>`: Mount point for the data directory; if mount
  point is set to /, bind mount directories for dev, proc and nix will be
  created inside the data directory (default: `/data`; or via env
  `UCHROOT_MOUNT_POINT`)
- `-p`, `--packages <string>`: Comma-separated list of additional nix packages
  to be made available via nix, alongside nushell and busybox (default:
  `nixos-26.05`; or via env `UCHROOT_PACKAGES`)
- `-c`, `--channel <string>`: Nix channel to install packages from, e.g.
  `nixos-unstable` (default: `''`)
- `-f`, `--flakes <string>`: Comma-separated list of additional flakes to be
  made available via nix (or via env UCHROOT_FLAKES) (default: `''`)
- `-v`, `--verbose`: Verbose log output (or via env `UCHROOT_VERBOSE`)
- `-P`, `--preserve-env <string>`: Comma-separated list of variables to preserve
  in the new environment (or via env `UCHROOT_PRESERVE_ENV`) (default: `''`)

## Parameters

- `directory <string>`: Data directory that is mounted into the chroot

## Example

- Start a user environment with the latest pi agent in /tmp/test and pass in the
  GEMINI_API_KEY environment variable

```nushell
user-chroot -p nodejs -f github:earendil-works/pi/stable -P GEMINI_API_KEY /tmp/test
```

- Like the above command but use the latest pi agent in nixos-unstable instead

```nushell
user-chroot -c nixpkgs-unstable -p nodejs,pi-coding-agent -P GEMINI_API_KEY /tmp/test
```
