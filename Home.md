Windows users — open `powershell.exe`:-

```pwsh
mkdir $HOME\sqlite
cd $HOME\sqlite
curl -O sqlite.zip https://sqlite.org/snapshot/sqlite-tools-win32-x64-202310241106.zip
Expand-Archive .\sqlite.zip
```

Mac users — open `Terminal.app`:-

```zsh
mkdir $HOME/sqlite
cd !:1
```

- Download sample data from [https://is.gd/sampledata_zip](https://is.gd/sampledata_zip)
- save this into your sqlite directory
