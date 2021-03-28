# Dependencies and Installation

## Dependencies

#### Required
- `ueberzug` 

   Überzug is a command line utility which allows to draw images on terminals by using child windows.

- `bash >= 4.2`
- `file`
- `xxhash`

#### Optional
For image rotation:
- `imagemagick`

For video thumbnails:
- `ffmpeg`

## Installation

### Arch Linux
```
# pacman -S ueberzug file xxhash imagemagick ffmpeg
```
`ucollage` is in the `AUR`. Use your preferred `AUR` helper to install it.
```
$ yay -S ucollage
```

### Other
`ueberzug` can be installed via pip.
```
$ pip3 install --user ueberzug
```
The rest of the dependencies should be available in the official repositories of your
distribution. For example in `Ubuntu Linux` you can do
```
# apt install file xxhash imagemagick ffmpeg
```

`ucollage` can be installed using the Makefile.
```
$ git clone https://github.com/ckardaris/ucollage.git
$ cd ucollage
# make install
```

By default the `Makefile` installs the relevant files in the `/usr` directory tree, so it will
probably need elevated privileges. In order to install `ucollage` in a different directory you may
simply change the `PREFIX` variable.
```
$ make PREFIX=(your-directory-here) install
```
