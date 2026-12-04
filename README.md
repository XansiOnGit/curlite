# curlite - Curl for Vivi

A tiny shell wrapper for `curl`, because sometimes you don't have ffi :c

Works with vivi 0.4.6-alpha

Requires the `curl` binary to be installed on your system and available in your `PATH`.

## Installing the lib

Create a `curlite` folder inside Vivi's `lib` folder and put `curlite.vivi` in it, so the path ends up as:

lib/vivi/curlite/curlite.vivi

Then import it with the folder name and file name:

`#import "curlite/curlite"` 

## NixOS

Add the flake input

```nix
curlite-src = {
  url = "github:XansiOnGit/curlite";
  flake = false;
};
```

Add it to your Vivi package

```nix
(inputs.vivi.packages.${pkgs.system}.default.overrideAttrs (old: {
  installPhase = (old.installPhase or "") + ''
    mkdir -p $out/lib/vivi/curlite
    cp ${inputs.curlite-src}/curlite.vivi $out/lib/vivi/curlite/curlite.vivi
  '';
}))
```

Im too lazy to write every function. just use the showcase file xd
