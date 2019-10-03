# Installing Persepolis on [Nixos](https://nixos.org/)

You can install persepolis on nixos in two different ways:

#### imperative way:
`nix-env install nixpkgs.persepolis`

#### declarative way:
Add persepolis to __configuration.nix__:

```
environment.systemPackages = with pkgs; [
  persepolis
  ...
 ]

```

Then:
`sudo nixos-rebuild switch --upgrade`

Tip: Remember that you have to be on unstable channel.

[Maintainer's Github page](https://github.com/LinArcX)
