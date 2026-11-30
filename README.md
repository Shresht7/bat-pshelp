# `bat-pshelp`

Syntax Highlighting for PowerShell Help in [`bat`][bat]

```pwsh
Get-Help Get-Process -Full | bat -l pshelp
```

![Showcase Example](./showcase.png)

---

## Why?

Because `Get-Help ... | bat -l man` wasn't cutting it.

## Development

Copy or Symlink the `pshelp.sublime-syntax` file to bat's config `syntaxes` directory (`$(bat --config-dir)/syntaxes`)

Run:

```pwsh
bat cache --build
```

To see if `bat` recognizes the custom syntax:

```pwsh
bat --list-languages | rg pshelp
```

Test it with:

```pwsh
Get-Help Get-Process -Full | bat -l pshelp
```

```pwsh
Get-Command -ListImported | Get-Random | Get-Help | bat -l pshelp
```

---

## License

[MIT](./LICENSE)

[bat]: https://github.com/sharkdp/bat 
