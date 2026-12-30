# Scoop bucket for Banderole

[Banderole](https://github.com/zhom/banderole) makes one executable from a Node.js project. The executable contains the app, its dependencies and Node.js, so the people who run it do not need Node.js.

```powershell
scoop bucket add banderole https://github.com/zhom/scoop-bucket
scoop install banderole
banderole bundle .
```

It installs the prebuilt executable of the release, on Windows x64 and arm64. Each release of Banderole updates the manifest.
