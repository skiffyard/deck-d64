# Errors

Every failure is an `Error` with `kind` `"d64"` (`ERROR_KIND`).

```jennifer
try {
    $img = d64.writeFile($img, "toobig", d64.FileType.Prg, $huge);
} catch (e) {
    io.printf("%s\n", $e.message);
}
```

Thrown for, among others: a name that is empty, over 16 PETSCII characters,
not writable in PETSCII or already on the disk, a full disk, a full directory, a track or sector outside
the image, scratching a locked file, a block chain that loops, and a buffer
whose length is not a D64 size.
